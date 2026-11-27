# Changelog

Notable changes to lyana.dev, newest first. Grouped by release date.

## [2026-11-27] Site and resume match the client CV; hero video on iPhone; resume QR code

### Content
- Dourr: "co-built from day one" now also says I led the first release (Feb to May 2026, about three in four commits), checked against the repo history.
- Workshop Management System dates corrected to Sep 2025 – Aug 2026.
- New experience entry: Sole Developer, Alpha Engineer Pro (Mar 2026 – Jul 2026).
- "Autorentic tenant app" renamed "Autorentic mobile app" (iOS and Android) everywhere: hero, metadata, experience, projects, skills and resume.
- Tech Strongbox start corrected to Jun 2023 (was Apr 2025) on the site, About card and resume. New Experience tile and resume line for 2023 to 2025 e-commerce work: Shopify storefronts for an international luxury beauty brand in Malaysia and Singapore, kept unnamed under NDA. Hero says "since 2023"; self-directed study dated 2023.
- One opener everywhere: "Full-stack engineer since 2023: started on e-commerce for international beauty brands" in the hero, About, page metadata and resume.
- Resume: QR code to the site in the header (also a clickable link), with the URL under it for printed copies.

### Fixes
- Hero video stayed on its first frame on iPhones in Low Power Mode, which blocks autoplay. It now starts on the visitor's first tap or key press, and resumes when the tab comes back into view.

## [2026-11-16] Portfolio revamp: trust-first content and a calmer UI

### Content
- Every claim on the site and resume now matches the git history of the projects it names: "co-built" for Dourr, named features for Autorentic, nothing unmeasured (removed "99% uptime", "high traffic"), pre-launch work labelled as such.
- New project cards: Autorentic tenant app (Flutter), the AI UX-audit multi-agent pipeline, and Loupe (findings ledger). Removed the two stock-photo cards.
- Hero: "I ship products, and prove they work." with a concrete summary of current work.
- About rewritten to lead with the current role; chemical engineering framed through two concrete habits (mass balance, control loops). "What you can hand me" list.
- New one-page resume (`public/lyana-resume.pdf`, source `scripts/resume.html`) consistent with the site's dates and titles; personal phone number removed from the public PDF.
- Removed school grades, filler stats ("100% self-taught", "Always learning") and an unused file of sample case studies.

### Design
- Full visual revamp: deep-space backdrop per section (starfield, nebula, planets, skyline), Sora / Inter / Caveat type, hero video.
- Experience rebuilt as a CV layout: date column, highlight tiles with status (Live, In store review, Internal tool, Pre-launch), education always visible.
- Skills: the orbit now shows a real product's stack; product chips switch it and filter the skill grid.
- Icons are bare glyphs everywhere (no tiles, borders or glows); social links are named links.
- Skyline fades into the background, with no horizon line or water band between sections.
- Hero video is silent with no on-screen controls; reduced-motion visitors get the still poster.

### Fixes
- Project descriptions no longer cut off on phones.
- Orbit labels stay upright when switching products.
- Mobile menu no longer closes itself when reopened quickly.
