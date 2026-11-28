# Carousel V3 — approved PDF reference, 2026-11-28

Supersedes conflicting visual rules only. Reference: user-supplied six-page Meu Carro PDF, 1080×1350 points, 4:5. Do not reproduce its brand, icon, copy or metrics. English technical content only.

## Design tokens (visually estimated)
- Background #0D111B; card #151B2B; white #FFFFFF; secondary #C5CAD5; orange #FF9E28; magenta #DC3997; cyan #13B8C9.
- Inter embedded (existing pipeline requirement); left alignment; 8.3% horizontal margins (~90 CSS px on 1080); generous negative space; page counter top right; two short rounded orange/magenta bars near top left.
- Cover: large bold multiline headline, muted explanatory paragraph, orange swipe CTA. Interior: bold heading, short paragraphs, thin rounded outlined cards. Alternate cyan/orange for semantic groups. Use colored numbered circles and arrows for flow diagrams (reference p3), stacked metric cards (p4), highlighted takeaway card (p5), colored bullet points and closing CTA (p6). No invented metrics. Use author's branding only if supplied; otherwise omit logo.
- Six pages in reference; retain nine when technical narrative warrants, not mandatory. Use 1080×1350 CSS px HTML/CSS with Playwright, real selectable vector text, embedded fonts. Render every page and inspect margins, contrast, spelling, overflow, readability. Verify PDF and Markdown remotely before scheduling. Preserve all nonvisual pipeline rules.
