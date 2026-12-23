# TRACERA — PCB / PCBA Website

- **Live site:** https://qinioo913.github.io/tracera-website/
- Routes: `/`, `/products/`, `/about/`, `/contact/` (plus `?lang=es` / `?lang=zh`)
- Static multi-page site, no build step required at runtime.
- Source template: `src/app.js`; build with `python build_site.py` from the workspace root.
- Inquiry details are prepared in the browser; the visitor sends them through their own email app to the address shown on the contact page. No inquiry data is sent automatically.
