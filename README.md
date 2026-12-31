# Propel Group website

This is the source for [propelgroup.ai](https://propelgroup.ai), the website of Propel Group, LLC. It explains what we do and gives growing companies an easy way to start a conversation with us.

## Our mission

**We help growing companies run better, with smarter workflows and results they can measure.**

- **Start with the problem.** We learn how a business runs, then agree on the specific challenge, how we'll solve it, and a result you can measure.
- **Automate where it helps.** We build automations that remove bottlenecks and repetitive work, and check their output so people can trust the results.
- **Stay for the long run.** Clients work with one team that knows their business, from the first conversation through regular check-ins.

Propel Group is based in the San Francisco Bay Area and works with clients remotely worldwide. Our tagline is *Forward Together*.

## What's on the site

| Page | Purpose |
| --- | --- |
| [Home](https://propelgroup.ai/) (`index.html`) | Who we help, our approach, how we start, FAQ, and the contact form |
| [Business Consulting](https://propelgroup.ai/ai/) (`ai/index.html`) | Consulting services, engagement roadmap, savings calculator, and FAQ |
| [Privacy](https://propelgroup.ai/privacy/) (`privacy/index.html`) | What we collect from visitors and who handles it |

`bookkeeping/index.html` only redirects old links to the home page.

## Working on the site

The site is plain HTML, CSS, and JavaScript with no build step. To preview it, run this from the repository root and open <http://localhost:8000>:

```sh
python3 -m http.server 8000
```

GitHub Pages publishes the `main` branch, so merging a change to `main` puts it live.

- Styles are in `css/style.css`, scripts in `js/main.js`, and the logo and brand images in `images/`.
- Each FAQ appears twice in its page: once as visible text and once as structured data in the `<head>`. Update both together.
- `llms.txt` summarizes the business for AI assistants. Update it when services change.
- Contact form messages are delivered by Web3Forms, and visits are counted by Cloudflare Web Analytics. If either changes, update the privacy page too.

## Contact

Email [info@propelgroup.ai](mailto:info@propelgroup.ai) or use the form on the [home page](https://propelgroup.ai/).
