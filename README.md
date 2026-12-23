# TRACERA — PCB / PCBA Website

- **Live site:** https://qinioo913.github.io/tracera-website/
- Routes: `/`, `/products/`, `/about/`, `/contact/`; plus `/resources/` (four buyer guides), `/privacy/`, `/terms/`.
- `?lang=es` / `?lang=zh` are client-side UI translations only. The canonical and sitemap use the four base URLs (audit Option A); no hreflang alternates are published for query-string duplicates.
- Static multi-page site, no build step required at runtime.
- Source template: `src/app.js`; build with `python build_site.py` from the workspace root.
- Inquiry form (sxd25 integration): submissions are POSTed to FormSubmit AJAX for the site owner's QQ mailbox and to the class unified inquiry system (source `sxd25-黄沁怡`). FormSubmit has been activated. In mainland China the CORS relay `cors.syrins.tech` is used first (preconnect on contact page, text/plain to avoid CORS preflight); the document endpoint remains the fallback. Measured submit feedback is about 3.6 seconds.
