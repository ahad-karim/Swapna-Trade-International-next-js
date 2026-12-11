# Swapna Trade International

Swapna Trade International (STI) is a Next.js business website and machinery catalogue for a Bangladesh-based industrial machinery supplier established in 2007. The site introduces the company and presents machinery from different categories so visitors can browse products, view specifications, and contact the company for a quotation.

The catalogue covers food and packing machinery, food production lines and accessories, cosmetic-products manufacturing plants, and block-making machinery. STI also serves as a Bangladesh sales representative for BLOCKTECH MACHINERY.

## Purpose

- Showcase STI's industrial machinery and equipment catalogue.
- Organize products into clear category-based browsing pages.
- Provide each product with descriptions, model numbers, specifications, and images.
- Give prospective buyers direct email, phone, WhatsApp, and WeChat contact options.
- Allow visitors to save products in a browser-based bookmarks list.
- Communicate the company's history, expertise, client base, and sourcing capabilities.

## Features

- **Responsive catalogue navigation:** A desktop header/sidebar and mobile hamburger menu provide access to all machine categories.
- **Machine categories:** All machines, food machines, block machines, and cosmetic machines have dedicated pages.
- **Dynamic product pages:** Packing machines and the major machine categories use Next.js dynamic routes for individual product details.
- **Search:** Product names can be searched from the header on larger screens and from the in-page search field on smaller screens.
- **Product specifications:** Detail pages display a main image, secondary image, description, model number, and a Firestore-backed specification table.
- **Local bookmarks:** Visitors can save products with no account or database login. Bookmarks are stored in `localStorage` on the current browser.
- **Company information:** The About Us page documents STI's introduction, sourcing expertise, client list, and contact details.
- **Firebase data integration:** Catalogue content is read from Cloud Firestore collections and rendered at build time.
- **SEO metadata:** Key pages define titles, descriptions, and keywords with `next/head`.

## Tech Stack

| Area | Technology |
| --- | --- |
| Framework | Next.js 12.2.2 |
| UI | React 18.2.0 and React DOM 18.2.0 |
| Styling | CSS Modules, global CSS, Tailwind CSS 3.1.6, and PostCSS |
| Backend/data | Firebase 9.9.0 Cloud Firestore |
| Authentication SDK | Firebase Authentication package (initialized, but no sign-in flow is currently used) |
| Storage SDK | Firebase Storage package (initialized for possible future use) |
| Rendering | Static generation with `getStaticProps` and dynamic routes with `getStaticPaths` |
| Package manager | npm |

## Catalogue Data

The application reads the following Firestore collections:

- `Packing Machine`
- `Production Line`
- `Food Equipments`
- `Cosmetic Machines`
- `Block Machine`

The product helper functions in `lib/getData.js` retrieve documents and expose the Firestore document ID together with document data. Product records are expected to provide values such as `name`, `model`, `description`, `image1`, `image2`, and `table`.

Firebase is initialized in `firebase.js`. The project currently contains the application configuration directly in that file, so no environment variables are required for the existing setup.

## Project Structure

```text
pages/
  index.js                  Main catalogue and company landing page
  aboutus.js                Company profile and contact information
  bookmarks.js              Browser-local saved products
  foodmachines.js           Food packing, production line, and accessory catalogue
  blockmachines.js          Block machine catalogue
  cosmeticmachines.js       Cosmetic manufacturing machinery catalogue
  packingmachines/[id].js   Dynamic packing machine detail page
  foodproductionlines/[id].js
  cosmeticmachine/[id].js
  blockmachine/[id].js

components/                 Shared header, navigation, slides, catalogue cards, and layouts
lib/
  getData.js                Firestore collection readers
  headerSearch.js           Mobile and responsive search behavior
styles/                     Global, module, and component styles
public/images/              Logos and locally served slideshow/product assets
firebase.js                 Firebase application and Firestore initialization
next.config.js              Next.js image domains and compiler configuration
tailwind.config.js          Tailwind content paths and theme configuration
postcss.config.js           PostCSS plugins
```

## Getting Started

### Prerequisites

- Node.js 14 or newer is recommended for this Next.js 12 project.
- npm
- Network access to the configured Firebase project

### Installation

```bash
git clone https://github.com/ahad-karim/Swapna-Trade-International-next-js.git
cd Swapna-Trade-International-next-js
npm install
```

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in a browser.

Because the home and category pages use `getStaticProps`, catalogue content is fetched from Firestore when Next.js builds or renders the static routes. Firestore documents must be readable by the configured Firebase web application for products to appear.

## Available Scripts

```bash
npm run dev      # Start the Next.js development server
npm run build    # Create an optimized production build
npm run start    # Start the production server after a build
npm run lint     # Run Next.js ESLint checks
```

## Production Build

```bash
npm run build
npm run start
```

The production server defaults to [http://localhost:3000](http://localhost:3000).

## Deployment

This application can be deployed to any platform that supports a Node.js Next.js server, including Vercel. When deploying, ensure outbound network access to Firebase/Google APIs and that Firebase security rules allow the public read operations used by `getDocs` and `getDoc`.

Next.js image optimization is configured to allow remote images from `firebasestorage.googleapis.com`.

## Routes

| Route | Description |
| --- | --- |
| `/` | Main landing page and all-machine catalogue |
| `/foodmachines` | Food packing machines, production lines, and accessories |
| `/cosmeticmachines` | Cosmetic-products manufacturing machinery |
| `/blockmachines` | Automatic, semi-automatic, manual, and mobile block-making machines |
| `/aboutus` | Company profile and contact information |
| `/bookmarks` | Products saved in the current browser |
| `/packingmachines/[id]` | Packing machine detail page |
| `/foodproductionlines/[id]` | Food production line detail page |
| `/cosmeticmachine/[id]` | Cosmetic machine detail page |
| `/blockmachine/[id]` | Block machine detail page |
| `/api/hello` | Example API route generated by the Next.js starter |

## Browser Bookmarks

Saved products are identified by category and document ID in the following `localStorage` keys:

- `packingMachine`
- `lineMachine`
- `cosmeticMachine`
- `blockMachine`

Bookmarks are local to a browser profile and are not synchronized across devices or browsers. Clearing browser storage removes them.

## Notes for Contributors

- Use the existing `getStaticProps` and Firestore helper patterns when adding catalogue sections.
- Add dynamic routes for new content types and include corresponding `getStaticPaths` and `getStaticProps` implementations.
- Store reusable UI in `components/` and route-specific styles in `styles/`.
- Use Next.js image optimization for catalog images when the image origin is approved in `next.config.js`.
- Verify responsive behavior in the desktop and mobile navigation states.
- Keep product records consistent across the Firestore collections and detail page components.
