# BusHire Zagreb – bushire-zagreb.com

Static English website for bus hire in Zagreb (plain HTML/CSS, no build step).

- Deploy: Vercel (framework preset "Other", no build command, output directory = repository root).
- Quote form sends e-mail via FormSubmit (formsubmit.co); WhatsApp is the fallback.
- SEO: LocalBusiness / Service / FAQ / Breadcrumb JSON-LD, sitemap.xml, robots.txt, llms.txt, hreflang.
- Landing pages (city, airport and route pages + bus-hire-croatia.html hub) are plain HTML in the repo root. They were generated once from a script; edit the HTML directly.
