# LaunchKit UI — Zero-Dependency Website Template Bundle

Three responsive, production-ready HTML5/CSS3/vanilla-JS landing page templates built to deploy for free on **GitHub Pages**, **Cloudflare Pages**, or **Netlify**, plus a live interactive showcase site (`index.html`).

## Included Templates

1. `templates/saas-startup/index.html` — **PulseFlow** (Dark AI/SaaS landing page with dashboard preview, bento grid, monthly/yearly pricing toggle, and FAQ accordion).
2. `templates/agency-portfolio/index.html` — **Studio North** (Light editorial agency/freelancer portfolio with case studies, productized services, and client inquiry form).
3. `templates/waitlist-product/index.html` — **Kinetix** (Focused single-page product launch & waitlist funnel built for Gumroad sellers).

## Quick Customization

- **Colors & Fonts:** Edit the CSS variables inside the `:root { ... }` block at the top of each template.
- **Forms:** In `agency-portfolio` and `waitlist-product`, connect the `<form>` to a free form endpoint such as Formspree, Tally, or Web3Forms.
- **Checkout Links:** Replace `#` and `mailto:hello@example.com` in `index.html` and `waitlist-product/index.html` with your live Gumroad product URL and email address.

## Free Hosting (Cost: $0)

### Option A: GitHub Pages
1. Push this folder to a public GitHub repository.
2. Open **Settings → Pages** and select your `main` branch (`/` root).
3. Your live showcase will deploy to `https://<username>.github.io/<repo>/`.

### Option B: Cloudflare Pages
1. Create a free Cloudflare account and open **Workers & Pages → Create → Pages**.
2. Connect your repository (leave build command empty, output directory `/`).
3. Deploy live to `https://<project>.pages.dev`.
