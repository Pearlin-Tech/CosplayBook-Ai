# CosplayBook AI

### Design a custom piece. See it take shape. Follow the journey from storefront to fulfilment.

CosplayBook AI is a custom apparel shopping and operations concept. It brings product discovery, garment customization, and dedicated customer, vendor, and admin experiences into one web application.

The idea is simple: make custom apparel easier to picture and personalize, while giving the people behind the order a clearer workflow to manage.

<p align="center">
  <a href="https://cosplaybook-ai.netlify.app/"><strong>View the live demo</strong></a>
  ·
  <a href="https://github.com/Pearlin-Tech/CosplayBook-Ai">Explore the repository</a>
</p>

<!-- Add 2–4 screenshots or a short demo GIF here. Suggested: storefront, 3D studio, saved designs, and dashboard. -->

---

## Contents

- [The idea](#the-idea)
- [The problem](#the-problem)
- [Product goals](#product-goals)
- [Who it is for](#who-it-is-for)
- [Storyboarding the experience](#storyboarding-the-experience)
- [Features and current scope](#features-and-current-scope)
- [How the app is organized](#how-the-app-is-organized)
- [Technology](#technology)
- [Data, authentication, and demo behavior](#data-authentication-and-demo-behavior)
- [Project structure](#project-structure)
- [Run it locally](#run-it-locally)
- [Available commands](#available-commands)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## The idea

A custom apparel purchase starts with imagination: *What if this garment came in another color? Where would the artwork sit? How would the design look from the back?*

CosplayBook puts that exploration at the centre of the shopping experience. Customers can browse collections, personalize a garment in the Studio, preview the design, and continue into the shopping flow. The project also explores what happens after a customer places an order: vendors need a focused workspace for fulfilment, while administrators need a platform-level view.

That gives the product two connected sides:

1. **A creative storefront** where a customer can explore and configure apparel.
2. **An operations experience** that gives vendors and administrators role-specific views.

CosplayBook is currently a product prototype. The interface demonstrates the intended experience, while some data and workflows still depend on demo behavior or sample content.

## The problem

Custom apparel can be difficult to buy online. Product images may not show enough detail, design choices can feel disconnected from the garment, and the steps after purchase may be unclear.

On the operations side, a storefront alone does not help a vendor understand what needs attention or give an administrator a clear overview of the platform.

CosplayBook explores a more connected flow:

> **Discover → Customize → Review → Order → Fulfil**

The product studio helps make the design tangible. Role-specific routes explore how the customer-facing experience could connect to vendor and admin workflows.

## Product goals

- Help customers understand how their design choices affect a garment.
- Make customization feel visual and approachable.
- Give customers a place to revisit saved designs.
- Give vendors and administrators distinct workspaces.
- Keep the interface modular enough to evolve as the product grows.
- Be clear about which parts are interactive prototype behavior and which depend on backend setup.

## Who it is for

| User | Need | CosplayBook experience |
|---|---|---|
| Customer | Find and personalize apparel before deciding what to buy. | Storefront, collections, sizing guidance, Studio, cart and checkout routes. |
| Vendor | Review and act on fulfilment work. | Vendor workspace and dashboard routes. |
| Administrator | Review platform activity and manage administrative workflows. | Admin dashboard with a session and profile-role check in the route. |

## Storyboarding the experience

### 1. A customer imagines a design

**Moment:** The customer lands on the storefront looking for a garment that feels personal.

**They can:** Browse the site, look through collections, read product information, and use sizing and care pages as references.

**Product opportunity:** Make product details, available options, and customization entry points easy to find.

### 2. The customer makes it their own

**Moment:** The customer opens the Studio and wants to see whether their idea works on a garment.

**They can:** Choose garment options such as color, size, material, and print method; upload artwork or add text; choose a placement; and preview the garment in the 3D viewer. The Studio also includes front/back views and viewer controls.

**Product opportunity:** Keep each choice visible in the preview and make it easy to adjust or compare a design.

### 3. The customer wants to come back later

**Moment:** The customer has a design they are not ready to order.

**They can:** Save a design and revisit it in the Vault. Saved design records are stored in browser local storage in the current implementation.

**Product opportunity:** Connect saved designs to a customer account so they can follow the customer across devices.

### 4. The customer continues to checkout

**Moment:** The customer is ready to proceed with a configured item.

**They can:** Add the design to the shopping flow and continue through the cart, checkout, and success routes.

**Prototype boundary:** A checkout page in the application does not by itself mean that payment processing, order storage, or fulfilment integration is configured. Those services should be documented once they are implemented and verified.

### 5. The vendor reviews operations

**Moment:** The vendor needs a dedicated place to review fulfilment activity.

**They can:** Open vendor-facing pages and dashboard views.

**Prototype boundary:** Vendor portal content includes sample/mock data. Treat dashboard metrics and orders as demo content unless connected to verified live data.

### 6. The administrator oversees the platform

**Moment:** The administrator needs a platform-level view rather than the customer shopping interface.

**They can:** Open the admin route, which checks the Supabase session and profile role when demo mode is off.

**Prototype boundary:** The route bypasses that check when `VITE_DEMO_MODE=true`. Demo mode is for local exploration; it is not a production security control. Production authorization must also be enforced by the backend and database policies.

## Features and current scope

| Area | What the project includes | Current status |
|---|---|---|
| Storefront | Home, collections, product discovery, journal, contact, reviews, sizing, and care routes. | Interface routes present |
| Customization Studio | Garment options, artwork upload, text overlays, placement choices, a 3D viewer, and front/back views. | Interactive prototype |
| Saved designs | Save and revisit configured designs in the Vault. | Stored in the browser |
| Shopping flow | Cart, checkout, and success routes. | UI flow present; payment and order persistence need verification |
| Vendor experience | Vendor route and dashboard pages. | Includes sample/mock data |
| Admin experience | Admin route and dashboard. | Route checks Supabase session/profile role outside demo mode |
| Authentication | Supabase client integration and login route. | Requires project configuration |
| AI functionality | The repository name includes “AI.” | No AI generation capability is described here; add this claim after an AI feature is implemented and verified |

## How the app is organized

```mermaid
flowchart LR
    Customer[Customer] --> Storefront[Storefront and collections]
    Storefront --> Studio[Customization Studio]
    Studio --> Preview[3D garment preview]
    Preview --> Saved[Saved designs / Vault]
    Preview --> Shopping[Cart and checkout UI]

    Vendor[Vendor] --> VendorUI[Vendor routes and dashboard]
    Admin[Administrator] --> AdminUI[Admin routes and dashboard]

    Auth[Supabase Auth and profile role check] -. configured routes .-> AdminUI
    Browser[(Browser local storage)] -. saved design data .-> Saved
    Sample[(Sample vendor data)] -. prototype content .-> VendorUI
```

This diagram shows the application’s current experience and integrations. It does not imply that payment processing, order fulfilment, or every dashboard view is connected to a production backend.

## Technology

| Layer | Technologies | Use in the project |
|---|---|---|
| Application | React, TypeScript | Component-based interface and typed application code. |
| Routing and app framework | TanStack Router, TanStack Start | File-based routes and application structure. |
| Development and build | Vite | Local development and production build tooling. |
| Styling and components | Tailwind CSS, Radix UI, shadcn-style components | Styling and reusable interface primitives. |
| 3D and motion | Three.js, React Three Fiber, Drei, Framer Motion | Garment preview and interface transitions. |
| Forms and feedback | React Hook Form, Sonner | Form handling and action feedback. |
| Charts | Recharts | Dashboard data visualization. |
| Authentication/data client | Supabase JavaScript client | Supabase session and profile-role access checks. |

The repository also includes supporting libraries for icons, carousels, date selection, dialogs, menus, and other interface patterns. See `package.json` for the complete dependency list.

## Data, authentication, and demo behavior

CosplayBook combines browser-side prototype behavior with Supabase integration:

- **Saved designs:** Stored in local storage, so they remain in the same browser but are not automatically shared across devices.
- **Admin access check:** With demo mode off, the admin route checks for a Supabase session and reads the user’s role from the `profiles` table.
- **Demo mode:** Setting `VITE_DEMO_MODE=true` bypasses that route-level admin check. Use this only for local/demo exploration.
- **Vendor data:** The repository includes mock vendor portal data. Do not treat it as live order or sales data.
- **Orders and payments:** The presence of cart, checkout, and success routes does not confirm that orders are saved to a backend or that payments are processed.

For production use, enforce permissions in Supabase policies and database rules as well as in the UI. Never expose a Supabase service-role key in client code.

## Project structure

```text
CosplayBook-Ai/
├── public/                  # Static assets
├── src/
│   ├── assets/              # App assets
│   ├── components/          # Shared interface components
│   ├── hooks/               # Reusable React hooks
│   ├── lib/                 # Shared utilities and integrations
│   ├── mocks/               # Sample data for prototype views
│   ├── pages/               # Dashboard and portal page components
│   └── routes/              # File-based application routes
├── package.json             # Dependencies and project scripts
├── vite.config.ts           # Vite configuration
├── netlify.toml             # Netlify configuration
└── vercel.json              # Vercel configuration
```

### Main routes

| Route | Purpose |
|---|---|
| `/` | Storefront landing page |
| `/collections` | Product collections |
| `/studio` | Product customization Studio |
| `/vault` | Saved designs |
| `/sizing` | Sizing information |
| `/care` | Garment care information |
| `/journal` | Editorial content |
| `/reviews` | Reviews experience |
| `/contact` | Contact page |
| `/login` | Login experience |
| `/checkout` | Checkout interface |
| `/success` | Post-checkout success route |
| `/vendor` | Vendor workspace |
| `/admin` | Admin workspace |

## Run it locally

### Prerequisites

- Node.js compatible with the project’s Vite version
- npm

### 1. Clone the repository

```bash
git clone https://github.com/Pearlin-Tech/CosplayBook-Ai.git
cd CosplayBook-Ai
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Supabase

If you want to use the Supabase-backed authentication flow, create a local `.env` file with the variables expected by the project:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_DEMO_MODE=false
```

Use only the public anon key in browser code. Never put a service-role key or real user password in this file or in the README. If your local app supports a no-backend demo mode, document that behavior separately and keep it limited to local/demo use.

### 4. Start the development server

```bash
npm run dev
```

Vite will print the local development URL in the terminal.

## Available commands

| Command | Purpose |
|---|---|
| `npm run dev` | Start the development server. |
| `npm run build` | Create a production build. |
| `npm run preview` | Preview the production build locally. |
| `npm run lint` | Run ESLint. |
| `npm run typecheck` | Run TypeScript checks. |

## Roadmap

Potential next steps for the product:

- Align the in-app brand and copy with the CosplayBook name.
- Connect saved designs to signed-in customer accounts.
- Persist carts and orders through a verified backend workflow.
- Integrate a payment provider and document the end-to-end order lifecycle.
- Replace mock vendor records with role-protected live data.
- Add inventory, fulfilment status, and customer order tracking.
- Add automated tests for customization, access rules, and checkout states.
- Implement and document a concrete AI feature before describing the product as AI-powered.

## Contributing

Contributions and thoughtful feedback are welcome.

1. Open an issue describing the improvement or bug.
2. Keep changes focused and follow the existing project structure.
3. Run the relevant project checks before submitting a pull request.
4. Include screenshots for visible interface changes.

## License

No license is currently specified in this repository. Add a `LICENSE` file to define how others may use, modify, and distribute the project.
