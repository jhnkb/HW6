# HW6 - Portfolio Website

My personal portfolio website built using Eleventy (11ty). The website includes information about me, my research projects, my resume, and a page dedicated to my dog, June.

## Website Links

- Homepage: https://hw-6-ruby.vercel.app/
- Project Collection: https://hw-6-ruby.vercel.app/projects/
- Meet June: https://hw-6-ruby.vercel.app/meetjune.html

## Build Instructions

### Environment

- Node.js: v24.15.0
- Eleventy: v3.1.8

### Install Dependencies

From the root of the repository, run:

    npm ci

### Build the Website

    npm run build

Eleventy generates the static website in the `_site/` directory.

### Preview Locally

    npm run serve

Open http://localhost:8080/ in a browser.

## Rebuild Verification

I performed a clean installation using `npm ci`, deleted the generated `_site/` directory, and rebuilt the website using `npm run build`. The build successfully generated 10 HTML pages and copied 27 assets.

### Shared Navigation

The navigation links are stored in `src/_data/navigation.json`. To test that the navigation was shared, I temporarily changed the "about" label to "about me" and rebuilt the website. The change appeared across the navigation menus without having to manually edit each page.

Pages affected by this change:

- [Homepage](https://hw-6-ruby.vercel.app/)
- [About](https://hw-6-ruby.vercel.app/about.html)
- [Meet June](https://hw-6-ruby.vercel.app/meetjune.html)

### Project Collection

I initially created two project entries, Hif3a and Socs1. I then added WatchTower by creating another Markdown file in `src/projects/`. After rebuilding, the third project appeared on the project index and had its own detail page without modifying the collection index or shared project template.

Pages affected by adding the third project:

- [Project Index](https://hw-6-ruby.vercel.app/projects/)
- [WatchTower](https://hw-6-ruby.vercel.app/projects/watchtower/)

## Portfolio Walkthrough

### 1. Visitor Task and Design Decisions

I mainly wanted my portfolio to be a place where potential employers can learn more about me and the projects I've worked on. I also wanted to show a bit of my personality outside of school and research.

For example, a visitor interested in dogs can go from the homepage to `/meetjune.html`, read about June, and click "Surprise me with a dog" to discover different dog breeds. They can also switch between compact and expanded views.

I placed the Dog Spotlight on this page because June is a rescue dog, and I wanted to encourage visitors to explore different breeds and consider adoption. I also included links to local animal shelters.

The main files are:

- `src/_includes/layout.njk` — shared layout
- `src/_includes/nav.njk` — shared navigation
- `src/_data/navigation.json` — navigation links
- `src/meetjune.njk` — page content
- `src/dog-spotlight.js` — Web Component
- `src/style/meetjune.css` — component styling

At build time, Eleventy basically puts the templates and content together to generate the HTML pages. At runtime, the Web Component fetches data from the Dog CEO API, updates the dog image and breed, and uses localStorage to remember the visitor's preferred view.

### 2. Testing and Failure Recovery

I tested the Dog Spotlight on my deployed Meet June page (`/meetjune.html`). When the request was successful, a new dog image and its breed appeared along with a success message.

I then simulated a failed request using Chrome DevTools. The previous dog image remained, but an error message appeared and the button changed to "Retry." After restoring the connection, I was able to generate another dog without refreshing the page.

This is handled in `src/dog-spotlight.js`. I use `response.ok` to check for HTTP errors, `catch` to handle failures, and `finally` to re-enable the button regardless of whether the request succeeds or fails.

With JavaScript disabled, visitors can still read about June, view his pictures, access the adoption links, and navigate through the website. I included a `<noscript>` element in `src/meetjune.njk` to let visitors know that the Dog Spotlight is unavailable.

### 3. Technical Explanation — Static Rendering

I'll use my Hif3a project page (`/projects/hif3a/`) as an example. Its HTML is generated at build time when I run `npm run build`. Eleventy takes the content from `src/projects/hif3a.md` and combines it with the shared project and layout templates.

Since the HTML is already generated, visitors can read the project description, methods, results, and acknowledgements before JavaScript even runs. I verified this by disabling JavaScript in Chrome DevTools and refreshing the page. All the project content and navigation were still available.

### 4. Response to a Changed Requirement — API Availability

If the Dog CEO API was frequently unavailable, I would use the local dog images I already have in `src/images/` as a fallback.

In `src/dog-spotlight.js`, I would modify the `catch` block to randomly select a dog from my existing `dogs` array whenever a request fails. I would also display a message letting visitors know that they're viewing a locally stored image instead of one fetched from the API.

This way, visitors can still discover different breeds even when the API is down. The downside is that the number of breeds they can discover would be limited.

To test this, I would block the API request using Chrome DevTools, check that the local images appear with the correct breed names and fallback message, and then restore the connection to make sure live data still works.

### 5. AI Code Review

The AI pointed out that my navigation is already easy to maintain because both the desktop and mobile menus get their links from `src/_data/navigation.json`. However, it suggested moving the repeated loops in `src/_includes/nav.njk` into another reusable template.

I agree with the suggestion since the same loop appears twice in my code. However, I would only move the loop itself into a separate Nunjucks file instead of moving the entire `<ul>` element. My desktop and mobile menus have different structures, and changing them could affect my existing CSS.

The benefit is that I would only need to update the navigation link markup in one place. The downside is that it adds another template file for a pretty small amount of code.

Before making the change permanent, I would rebuild the site, check both navigation menus, test all the links, and verify that the mobile menu still works with keyboard controls.

#### AI Response

![AI Review Part 1](screenshots/Screenshot%202026-12-11%20at%2013.25.27.png)

![AI Review Part 2](screenshots/Screenshot%202026-12-11%20at%2013.25.43.png)

![AI Review Part 3](screenshots/Screenshot%202026-12-11%20at%2013.25.50.png)