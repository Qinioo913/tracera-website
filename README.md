# TRACERA — PCB / PCBA Website

- **Live site:** https://qinioo913.github.io/tracera-website/
- Routes: `/`, `/products/`, `/about/`, `/contact/`; plus `/resources/` (four buyer guides), `/privacy/`, `/terms/`.
- `?lang=es` / `?lang=zh` are client-side UI translations only. The canonical and sitemap use the four base URLs (audit Option A); no hreflang alternates are published for query-string duplicates.
- Static multi-page site, no build step required at runtime.
- Source template: `src/app.js`; build with `python build_site.py` from the workspace root.
- Inquiry form (sxd25 integration): each submission goes to the class unified inquiry system (source `sxd25-黄沁怡`) and to the site owner's QQ mailbox through FormSubmit AJAX only. FormSubmit has a 4.5s client timeout so an outage never leaves the visitor stuck on 'Sending...'; if it is slow the page adds a plain-text note pointing to the owner's own QQ address. In mainland China the CORS relay `cors.syrins.tech` is used first for the class system (preconnect on contact page, text/plain to avoid CORS preflight); the document endpoint remains the fallback. Measured submit feedback was about 3.6 seconds when FormSubmit was responsive.
