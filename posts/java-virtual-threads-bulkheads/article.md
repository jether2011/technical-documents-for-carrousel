# Virtual threads do not create more capacity

Java 21 virtual threads make blocking I/O easier to scale without dedicating an operating-system thread to each waiting task. But removing a worker-thread bottleneck does not increase the capacity of a database, payment provider or CPU. The architectural question becomes: where should requests wait, and when should the system refuse additional work?

## Separate execution from admission

Use a virtual thread per task for blocking I/O. Avoid recreating a fixed-size virtual-thread pool merely to limit downstream access. Put a shared concurrency gate at the dependency boundary, where the resource constraint is known. A semaphore limits simultaneous operations, not requests per second. For a provider with a rate quota, add an appropriate rate limiter as well.

## A bounded admission gate

The following Java 21 example uses a shared semaphore, a short admission deadline, and releases permits even when the dependency throws. The timeout is illustrative, not a universal default.

```java
import java.util.concurrent.*;
import static java.util.concurrent.TimeUnit.MILLISECONDS;

public class DependencyGate {
    private final Semaphore gate = new Semaphore(20);

    public <T> T call(Callable<T> downstream) throws Exception {
        if (!gate.tryAcquire(50, MILLISECONDS)) {
            throw new RejectedExecutionException("Dependency saturated");
        }
        try {
            return downstream.call();
        } finally {
            gate.release();
        }
    }
}
```

Create one gate per dependency, not one per request. In a Spring application the gate can be a singleton bean. The exception should be translated at the boundary into a controlled overload response, such as HTTP 503 with an appropriate retry policy. An interruption while waiting propagates without releasing a permit that was never acquired. If an upper layer catches interruption, preserve the interrupt status when appropriate.

A permit timeout is not a network timeout. Configure connection and response deadlines separately, ideally within the overall request budget. Do not release a permit before a downstream operation actually finishes. A semaphore alone also does not bound the total number of waiting requests; apply admission limits at ingress where necessary.

## A deployment-wide capacity budget

Suppose four replicas each permit twenty simultaneous downstream calls. The combined upper bound is eighty. If rolling deployment or autoscaling adds a fifth replica, the bound becomes one hundred. This is illustrative arithmetic, not a benchmark. A local semaphore is not a distributed quota. Reserve headroom for other clients and determine whether a global limit is necessary. A database connection pool may already enforce the relevant resource limit; avoid redundant gates unless you have a specific isolation or admission requirement.

Use separate limits for independent dependencies or workload classes when one slow provider should not consume another provider's budget. Too many nested gates can introduce contention or deadlock if acquired in inconsistent order. A fairness policy can help waiting order but may have throughput trade-offs. Measure rather than assume.

## Reproducible concurrency check

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;
import static java.util.concurrent.TimeUnit.MILLISECONDS;

public class BulkheadDemo {
    private static final Semaphore gate = new Semaphore(20);
    static <T> T call(Callable<T> downstream) throws Exception {
        if (!gate.tryAcquire(50, MILLISECONDS)) {
            throw new RejectedExecutionException("Dependency saturated");
        }
        try {
            return downstream.call();
        } finally {
            gate.release();
        }
    }
    public static void main(String[] args) throws Exception {
        var active = new AtomicInteger();
        var peak = new AtomicInteger();
        var rejected = new AtomicInteger();
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            var tasks = new java.util.ArrayList<Future<?>>();
            for (int i = 0; i < 200; i++) {
                tasks.add(executor.submit(() -> {
                    try {
                        call(() -> {
                            int n = active.incrementAndGet();
                            peak.accumulateAndGet(n, Math::max);
                            try { Thread.sleep(100); return n; }
                            finally { active.decrementAndGet(); }
                        });
                    } catch (RejectedExecutionException e) {
                        rejected.incrementAndGet();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } catch (Exception e) {
                        throw new RuntimeException(e);
                    }
                }));
            }
            for (var task : tasks) task.get();
        }
        if (peak.get() > 20 || gate.availablePermits() != 20)
            throw new AssertionError("Gate invariant violated");
        System.out.printf("Peak=%d, rejected=%d, permits=%d%n",
            peak.get(), rejected.get(), gate.availablePermits());
    }
}
```

Save as BulkheadDemo.java and run with Java 21: `java BulkheadDemo.java`. The invariant was verified locally on OpenJDK 21.0.12.1. One synthetic run observed peak=20, rejected=180 and permits=20. Timing and rejection counts vary by environment. This is a correctness exercise, not a throughput benchmark or production sizing recommendation.

## Observe the waiting

Track permit acquisition latency, rejections, in-flight operations, connection-pool waiting, downstream latency percentiles, error rates, CPU and memory. Investigate virtual-thread pinning on JDK 21, for example using Java Flight Recorder. Newer JDK releases change some pinning behavior, so interpret diagnostics against the deployed version. Virtual threads are not a way to make CPU-intensive work execute faster.

## Production checklist

- Size admission budgets against measured dependency capacity.
- Include replica count, rollout surge and competing clients.
- Separate admission, network and overall request deadlines.
- Test saturation, interruption, failures and permit recovery.
- Bound ingress waiting and retries.
- Monitor rejection rate and latency alongside resource utilization.

Virtual threads simplify the execution model. Overload control remains a system design responsibility.

## Official references

- [Oracle Java 21 virtual threads](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [Java 21 Semaphore API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html)
- [Java 21 Executors API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
