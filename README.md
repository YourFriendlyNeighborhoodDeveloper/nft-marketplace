# NFT Marketplace (Ultraverse)

**Live demo:** [yourfriendlyneighborhooddeveloper.github.io/nft-marketplace](https://yourfriendlyneighborhooddeveloper.github.io/nft-marketplace/) · Built for the Simplified.org virtual internship, September to October 2026.

A React front end for an NFT marketplace. It loads live collection, item and seller data from a REST API and
presents it as hot collections, new items with auction countdowns, top sellers, an explore page with sorting, and
item and author pages reached by ID.

> **Where the finished code is.** The completed internship build is on the
> [`ryan-hotcollections`](https://github.com/YourFriendlyNeighborhoodDeveloper/nft-marketplace/tree/ryan-hotcollections)
> branch, open as [pull request #2](https://github.com/YourFriendlyNeighborhoodDeveloper/nft-marketplace/pull/2), and the
> live demo is built from it. `main` holds the instructor's starter code and the onboarding exercise.

## Screenshots

| Home | Hot Collections and New Items |
| --- | --- |
| ![Home page: "Create, sell or collect digital items" with an Explore button](docs/screenshots/home.png) | ![Hot Collections carousel with previous and next arrows above New Items cards showing auction countdowns](docs/screenshots/collections-and-new-items.jpg) |

![Explore page: a sort menu above item cards, two of them with auction countdowns](docs/screenshots/explore.jpg)

## What I built

- **Hot Collections:** a carousel with previous and next controls, loading skeletons and an error state
  (`src/components/home/HotCollections.jsx`).
- **New Items:** cards with a live countdown to each auction's expiry (`src/components/UI/Countdown.jsx`).
- **Top Sellers**, and an **Explore** page that sorts by price (low to high, high to low) or by likes and loads more
  items.
- **Item details** (`/item-details/:nftId`) and **author** (`/author/:authorId`) pages. Each fetches the feeds in
  parallel with `Promise.allSettled` and finds the record by ID, so one failing feed doesn't blank the page.
- AOS scroll animations, responsive layout fixes, and `HashRouter` so deep links work on GitHub Pages.

## Tech stack

| | Version |
| --- | --- |
| React | 17.0.2 |
| React Router | 6 (`HashRouter`) |
| Axios | 1.x |
| AOS | 3.0.0-beta.6 |
| Create React App (`react-scripts`) | 5.0.0 |
| Hosting | GitHub Pages, from the `gh-pages` branch |

Data comes from `https://us-central1-nft-cloud-functions.cloudfunctions.net`: `hotCollections`, `newItems`,
`topSellers` and `explore`.

## Prerequisites

| Requirement | Version |
| --- | --- |
| Node.js | 14 or newer (the `react-scripts` 5 minimum); the live build was made with Node 24 |
| npm | Bundled with Node.js |

No API keys or environment variables are needed.

## Run locally

```sh
git clone https://github.com/YourFriendlyNeighborhoodDeveloper/nft-marketplace.git
cd nft-marketplace
git checkout ryan-hotcollections
npm ci
npm start            # http://localhost:3000
```

## Build and deploy

```sh
npm run build                 # production build in build/, served from /nft-marketplace/
npx gh-pages -d build         # publish build/ to the gh-pages branch
```

The base path comes from `homepage` in `package.json`.

## Tests

The project has no automated test suite; `npm run build` (a production build with Create React App's lint checks)
is the verification step.

## Credits

Starter code, design and API: Simplified.org internship materials (starter commits by hannamitri). Internship work:
Ryan Keeling.
