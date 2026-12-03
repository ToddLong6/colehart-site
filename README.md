# ColeHart Enterprises — Main Site

The public marketing website for **ColeHart Enterprises LLC**, an SBA-certified
SDVOSB specializing in government and commercial product sourcing and distribution.

## What it is

A static, multi-page website built with:

- HTML: `index.html`, `products.html`, `government.html`, `quote.html`,
  `about.html`, `contact.html`, `privacy.html`, `terms.html`, plus the printable
  capability statement in `government/capability-print.html`
- Shared CSS (`css/style.css`)
- Static assets (`images/`, `robots.txt`, `sitemap.xml`, `CNAME`, capability statement PDF)

No build step, framework, or bundler.

`services.html`, `commercial.html`, `insights.html`, and
`case-study-staffing-dashboard.html` are redirect stubs left over from the
earlier services-focused site, so old links keep working.

## What it does

Positions ColeHart as an SDVOSB product supplier for federal, state, and local
government, schools, utilities, prime contractors, and commercial buyers across
six product lines: power and backup, network and IT hardware, cabling and
connectivity, electrical equipment, HVAC and filtration, and MRO, tools and safety.
The primary call to action is the **Request a Quote** form (`quote.html`).

Business data: UEI `QMEXHNTJYJR3`, CAGE `1CQK6`, primary NAICS 423610.

Quote and contact forms submit to Formspree (`formspree.io/f/mgorykdv`) with an
EmailJS auto-reply.

## Internal tools

OptiCheck and OpticBid are internal tools ColeHart maintains for its own
operations and business development. They are referenced only in a small
"Internal Technology / Tools" note on the Services page and are not part of the
company's primary positioning.

## Deployment

Served by **GitHub Pages** from the repository root. `CNAME` points the site at
`colehartenterprises.com`. Pushing to `main` publishes.

## Local preview

Open `index.html` directly in a browser, or serve the folder statically:

```bash
npx serve .
```

Then open the local URL shown in your terminal.
