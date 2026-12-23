# TRACERA — PCB / PCBA Website

- **Live site:** https://qinioo913.github.io/tracera-website/
- Routes: `/`, `/products/`, `/about/`, `/contact/` (plus `?lang=es` / `?lang=zh`)
- Static multi-page site, no build step required at runtime.
- Source template: `src/app.js`; build with `python build_site.py` from the workspace root.
- Inquiry form (sxd25 integration): submissions are POSTed to FormSubmit AJAX for the site owner's QQ mailbox and to the class unified inquiry system (source `sxd25-黄沁怡`). The first FormSubmit submission requires the mailbox owner to click the activation link sent by FormSubmit. The class endpoint is tried directly first; where workers.dev is blocked (e.g. mainland China networks), the same payload falls back to the CORS relay `cors.syrins.tech`.
