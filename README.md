# Saransh Gupta — Portfolio

A responsive, single-page developer portfolio built with plain HTML, CSS, and JavaScript. It introduces Saransh Gupta, highlights a small set of technologies, and provides contact and social links.

## Features

- Responsive layout with About, Skills, and Contact sections
- Dark and light themes, with the selected theme saved in the browser
- Live local time and date
- Copy-to-clipboard contact interaction
- Keyboard focus styles and accessible labels for interactive elements
- No build step, framework, or third-party runtime dependency

## Run locally

The site is a static page. You can open `index.html` directly in a browser. To serve it locally instead, run this from the repository directory:

```powershell
py -m http.server 8000
```

Then open <http://localhost:8000>.

## Personalize the page

Update the page content and styles in [`index.html`](./index.html). In particular, replace the sample contact details before publishing:

- Set `emailAddress` in the inline script to the correct email address.
- Replace the sample GitHub, LinkedIn, and X URLs in the Contact section with the intended profile links.
- Adjust the page title and description in the document head if the portfolio is used for someone else.

## Deploy

This project can be hosted on any static-site host. Publish the repository's `index.html` as the site entry point; no build or install command is required.
