# Derara Frontend

Derara Frontend is the public website for Derara Business, an Ethiopian coffee export company. The application presents coffee origins and products, company services, brand history, certifications, gallery content, and business insights in a polished, responsive experience.

The site is built with React and Vite and supports light and dark themes, animated interfaces, route-level code splitting, and integration-ready Clerk authentication and REST API services.

**Website:** https://www.derarabusiness.com/

## Key Features

- **Coffee product catalog** - Browse Yirgacheffe, Sidama, Guji, Harar, and Limu green coffee with processing details, flavor profiles, origin information, and sample inquiry flows.
- **Company and origin storytelling** - Present the Derara business story, values, founder profile, regional origins, history, logistics, and certifications.
- **Services** - Explore sourcing, processing, export logistics, and partnership services through dedicated routes and detail views.
- **Gallery** - Filter coffee heritage and production imagery by category and view images in a full-screen lightbox.
- **Blog** - Read locally maintained articles with reading-progress effects, article metadata, social sharing, and individual detail routes.
- **Contact and inquiries** - Pre-fill a Gmail composition window with customer, company, subject, and message details.
- **Theme experience** - Persist a light or dark theme preference and adapt the entire interface accordingly.
- **Performance-aware delivery** - Lazy-load page routes, split common vendor bundles, inline small assets, and optimize Cloudinary media URLs.
- **SEO foundations** - Include canonical metadata, Open Graph and Twitter cards, structured data, robots directives, and a sitemap.

## Technology Stack

| Area | Technology |
| --- | --- |
| Framework | React 19 |
| Build tool | Vite 7 |
| Routing | React Router 7 |
| Styling | Tailwind CSS 4 |
| Animation | Framer Motion |
| Authentication | Clerk React |
| HTTP/API | Fetch API and Axios |
| State/UI utilities | Redux Toolkit, React Redux |
| Icons | Lucide React, React Icons |
| Media | Cloudinary image uploads and URL transformations |

## Routes

| Route | Description |
| --- | --- |
| `/` | Home page and primary brand experience |
| `/about` | Company story, mission, history, and founder information |
| `/products` | Ethiopian coffee product catalog |
| `/services` | Coffee sourcing, processing, logistics, and partnership services |
| `/services/:serviceSlug` | Service detail view |
| `/blog` | Blog overview and latest articles |
| `/blog/:id` | Individual article |
| `/gallery` | Filterable image gallery and lightbox |
| `/contact` | Contact details and inquiry form |

Unknown routes fall back to the home page.

## Getting Started

### Prerequisites

- Node.js 20.19+ or 22.12+
- npm
- A Clerk publishable key for authentication features
- The Derara backend API when using dynamic backend endpoints

### Installation

```bash
git clone https://github.com/Meles-Tesfay/derara-frontend.git
cd derara-frontend
npm install
```

### Environment Variables

Create a local environment file:

```bash
cp .env.example .env
```

Configure:

```dotenv
VITE_API_URL=http://localhost:5055/api
VITE_CLERK_PUBLISHABLE_KEY=pk_test_your_publishable_key
```

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | Base URL for the backend REST API |
| `VITE_CLERK_PUBLISHABLE_KEY` | Clerk publishable key used to initialize Clerk |

The application logs an error when the Clerk publishable key is missing.

## Development

Start the Vite development server:

```bash
npm run dev
```

Create a production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

Run ESLint:

```bash
npm run lint
```

## Project Structure

```text
derara-frontend/
├── public/
│   ├── gallery/          # Gallery image assets
│   ├── news/             # Blog and news image assets
│   ├── robots.txt
│   └── sitemap.xml
├── src/
│   ├── assets/           # Images and custom fonts
│   ├── components/
│   │   ├── Home/         # Landing page sections
│   │   ├── blog/         # Blog cards and listings
│   │   ├── common/       # Header, footer, navigation, loaders
│   │   ├── dashboard/    # Role-oriented dashboard layout components
│   │   └── service/      # Service presentation components
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   └── ThemeContext.jsx
│   ├── data/
│   │   └── constants.js  # Products, posts, gallery, history, and contact data
│   ├── pages/
│   │   ├── About/
│   │   ├── Auth/
│   │   ├── Blogs/
│   │   ├── Dashboard/
│   │   ├── Services/
│   │   └── products/
│   ├── styles/
│   ├── utils/
│   │   ├── cloudinary.js
│   │   └── imageOptimizer.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .env.example
├── index.html
├── vite.config.js
└── package.json
```

## Content and Integration Notes

- Core catalog, blog, gallery, history, certificate, testimonial, and contact content is maintained in `src/data/constants.js`.
- The About and Services experiences contain API-backed sections using `VITE_API_URL`.
- Dashboard components include authenticated backend operations for users, operational requests, and tasks. These components require corresponding routes and backend authorization to be active in a deployment.
- The contact form opens a pre-filled Gmail compose URL instead of sending data to a backend.
- Cloudinary upload helpers use `dhdkyidvp` and the `Derara` unsigned upload preset in `src/utils/cloudinary.js`. Replace these values for a separate Cloudinary account.
- External imagery and fonts require network access. Google Fonts, Unsplash, Random User, and other remote assets are used in some sections.

## Deployment

Run `npm run build` and deploy the generated `dist/` directory to a static host.

Because the application uses browser routes, configure the host to rewrite all non-file paths to `index.html`. This prevents 404 responses for routes such as `/products`, `/blog/:id`, and `/gallery`.

Set `VITE_API_URL` and `VITE_CLERK_PUBLISHABLE_KEY` in the hosting environment before building. Vite environment variables are embedded at build time and are not read dynamically after deployment.

Example output:

```text
dist/
├── assets/
├── index.html
├── logo.png
├── robots.txt
└── sitemap.xml
```

## Contributing

1. Create a focused feature branch.
2. Keep changes aligned with the existing React and Tailwind patterns.
3. Run `npm run lint` and `npm run build` before opening a pull request.
4. Use concise commit messages describing the change.

## Repository

- **GitHub:** https://github.com/Meles-Tesfay/derara-frontend
- **Production website:** https://www.derarabusiness.com/
