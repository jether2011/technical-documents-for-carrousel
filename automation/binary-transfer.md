# Binary transfer recovery

Use GitHub MCP create_blob (base64), create_tree, create_commit, update_ref with expected head. Read back carousel.pdf with fetch_file encoding base64; compare normalized base64 exactly before Zernio. Direct git script is optional only in authenticated network-enabled environments. Preserve the approved HTML/CSS design. Never publish a placeholder or text-only post. Keep Gmail and catalog checkpoints pending until verified publication or scheduling.

Smoke test: create_blob accepted base64 JVBERi0xLjQK and returned 9ab49ee007aac88cccb5f9db0f558014d6d20b19. This is only a byte transport probe, not a valid carousel. Full renderer-to-MCP transfer remains unverified.

## Verified recovery — 2026-11-28
The isolated renderer cannot resolve api.github.com. A private Gmail attachment round-trip, explicitly authorized for this account's reporting, successfully bridged the exact PDF to GitHub MCP. Send the generated PDF to the configured private report recipient only; read the sent message with include_raw_mime=true; isolate the application/pdf attachment by filename and MIME boundary; normalize its base64 by removing whitespace. Never log MIME or store mailbox identifiers publicly. Compare decoded length and local Git blob hash, create_blob(base64), create_tree with current head, create_commit, update_ref with expected head, then fetch_file(base64) and compare byte-for-byte normalized base64. Do not schedule on mismatch. If Gmail rejects attachments, record exact error and retry safely.

Verified artifact: posts/spring-boot-kubernetes/carousel.pdf; 143351 bytes, SHA-256 177c516a277108cd7f5757d2eaed6fa47c76e084c744e0df03b87aed8d0e4946; Git blob 2405e74299eb9aca41da2549938cba364d17b15b; commit aefb299ac9c6c81c3a99a27bca1b0814da9005c5. Remote base64 equals MIME attachment base64; local Git hash matches remote blob. Zernio published 6b0b1d78678df063683ce085, 2026-11-28T18:29:20.190Z. No provider quota error.
