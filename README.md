# Freddy Vincent — Portfolio

Personal portfolio of **Freddy Vincent**, Software Engineer & Mobile Developer (React Native, React, TypeScript).

**Live site:** https://portfolio-freddy-vincent.vercel.app

It's a 3D portfolio built with React and Three.js. A 3D workspace types out code and turns it into a live website and mobile app. An interactive skill constellation, scroll-driven motion and illustrated project mockups make up the rest.

---

## Featured work

| Project | What it is | Stack | Live |
| --- | --- | --- | --- |
| **Wadud's Fusion Thai & Indian Restaurant** | Restaurant website for a Thai, Korean & Indian restaurant in Cressing, Braintree. It has a categorised menu with allergen info, a basket and checkout for collection or delivery, and table booking with date/time slots. Confirmation emails go to the restaurant and the customer. | React, Vite, React Router, EmailJS | [Visit](https://waduds-fusion-thai-indian-restauran.vercel.app/) |
| **ClearLedger UK** | UK accounting practice platform with a public site, a client portal and an admin panel. The portal covers Self Assessment, 9-box VAT returns, HMRC deadlines, document upload and billing. The admin panel adds KPIs, a filings pipeline, invoicing and a review queue. | React, TypeScript, Vite, Recharts | [Visit](https://clearledger-uk.vercel.app/) |
| **Chess Academy** | Chess school website with a CMS and role-based portals for admins, coaches and students. It handles attendance, assessments, matches, FIDE ratings and branded PDF reports, and there's a companion React Native app. | React, TypeScript, Node.js, Express, SQLite, JWT, jsPDF | [Visit](https://chessclass-web.vercel.app/) |
| **Vape Store** | UK e-commerce storefront with an 18+ age gate, 3D product models, promo codes, reviews and checkout. Pricing is validated on the server and stock changes are transactional. The admin dashboard covers revenue, margin, orders, stock, customers and coupons. | React, TypeScript, Tailwind, Three.js, Zustand, Zod, Express, SQLite | [Visit](https://vape-stock-market.vercel.app/) |
| **Lanka Voice Tamil** | Tamil-language news portal for news, sports, education and culture. Readers get categories, search, video (YouTube & Facebook Reels) and a live section. A built-in admin lets editors manage posts, image uploads, messages and site settings. | React, Vite, React Router, REST API | [Visit](https://lankavoicetamil.vercel.app/) |

### Other projects

- **Secure Real-Time Chat App:** WhatsApp-style messenger with end-to-end encryption (React Native, WebSocket, SQLite, Zustand)
- **Gym, E-Learning, Food Order & Music Streaming apps:** React Native mobile apps
- **Nova:** Python AI voice assistant with a wake word and NLP command processing
- **HRMS, Hotel Booking, Task Management & E-Commerce:** web applications
- **Social Media Dashboard & Auralyx Music App UI:** UI/UX designs published on Figma Community

Each project has full details, its tech stack and links on the site.

---

## Tech stack

- **React 19** + **TypeScript**, built with **Vite**
- **Three.js** via **React Three Fiber**, **drei** and **postprocessing** for the 3D scenes
- **Tailwind CSS** (+ typography plugin) for styling
- **Framer Motion** and **Lenis** for animation and smooth scrolling
- **React Hook Form** + **Zod** for contact-form validation, sent with **EmailJS**
- **lucide-react** icons
- Deployed on **Vercel**

## Getting started

Requires Node.js 20+.

```bash
npm install
npm run dev       # http://localhost:5173
```

| Script | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

## Project structure

```
src/
  data/portfolio.ts      all content: profile, skills, experience, projects, certificates
  components/            page sections (Hero, About, Services, Projects, Journey, Contact…)
  components/ProjectArt  illustrated browser/phone mockups for each project card
  components/three/      3D workspace scene and skill constellation
  hooks/                 active-section tracking and theme
  utils/                 smooth scrolling
public/                  profile photo, CV (PDF), favicon
```

## Updating content

All content lives in [`src/data/portfolio.ts`](src/data/portfolio.ts).

**To add a project:**

1. Add an entry to the `projects` array with an `id`, title, descriptions, technologies, a `lucide-react` icon, `category` (`web`, `mobile`, `design` or `other`) and optional `demoUrl` / `githubUrl`.
2. The first project in the array is shown as the large featured card.
3. Optionally give it a brand colour and mockup in [`src/components/ProjectArt.tsx`](src/components/ProjectArt.tsx) (the `brand` map and the `ProjectArt` switch), or set `screenshot` to an image in `public/`.

The "Projects done" counters update automatically.

**Contact form:** the EmailJS service ID, template ID and public key are set at the top of [`src/components/Contact.tsx`](src/components/Contact.tsx).

## Contact

- Email: Freddyvfreddy@gmail.com
- LinkedIn: [linkedin.com/in/freddyvincent](https://www.linkedin.com/in/freddyvincent)
- GitHub: [github.com/Freddy252000](https://github.com/Freddy252000)
