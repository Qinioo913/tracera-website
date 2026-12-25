# TRACERA — PCB / PCBA Website

- **Live site:** https://qinioo913.github.io/tracera-website/
- Routes: `/`, `/products/`, `/about/`, `/contact/`, `/faq/`, `/how-it-works/`; plus `/resources/` (four buyer guides), `/privacy/`, `/terms/`.
- `?lang=es` / `?lang=zh` are client-side UI translations only. The canonical and sitemap use the four base URLs (audit Option A); no hreflang alternates are published for query-string duplicates.
- Static multi-page site, no build step required at runtime.
- Source template: `src/app.js`; build with `python build_site.py` from the workspace root.
- Inquiry form (sxd25 integration): each submission goes to the class unified inquiry system (source `sxd25-黄沁怡`) and to the site owner's QQ mailbox. Primary mailbox path: our own HTTPS email endpoint (synchronous QQ SMTP, currently on a temporary trycloudflare.com quick tunnel; update EMAIL_SERVER_ENDPOINT in src/app.js if the tunnel restarts). Because that hostname is blocked on some mainland networks, the request is sent via the `cors.syrins.tech` relay first, then direct, then legacy FormSubmit AJAX as a final fallback. Each route has a client timeout; a plain-text note appears only if every mailbox route fails. In mainland China the same CORS relay is used first for the class system (preconnect on contact page, text/plain to avoid CORS preflight); the document endpoint remains the fallback. Measured submit feedback was about 3.6 seconds when FormSubmit was responsive.
