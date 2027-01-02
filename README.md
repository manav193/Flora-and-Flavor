# Flora & Flavor

Flora & Flavor is an immersive editorial website concept for a fictional luxury vegetarian restaurant. Botanical visual design, scroll-driven storytelling, a philosophy and editorial showcase, a filterable seasonal menu with ordering controls, and a reservation form are combined into a single static experience.

## Highlights

- GSAP and ScrollTrigger-powered pinned hero sequence with graceful fallback when scripts are unavailable
- Scroll-synchronised bowl rotation, scaling, and staggered typography
- Responsive navigation with a mobile menu drawer
- Filterable seasonal menu with interactive order tracking and running totals
- Reservation form with client-side validation and confirmation toast feedback
- Philosophy, statistics, and editorial showcase sections
- Reduced-motion support
- Dependency-light static architecture

## Technology

- Semantic HTML5
- Modern CSS3
- Vanilla JavaScript
- GSAP and ScrollTrigger
- Google Fonts

## Run locally

```bash
git clone https://github.com/manav193/Flora-and-Flavor.git
cd Flora-and-Flavor
npx serve .
```

Or using Python (no Node.js required):

```bash
python3 -m http.server 8000
```

No build step is required. Opening `index.html` directly also works for most functionality.

## Project structure

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
├── index.html
├── README.md
└── LICENSE
```

## Deployment

The project can be deployed on GitHub Pages, Vercel, Netlify, or any static host. For GitHub Pages, publish the `main` branch from the repository root.

## Concept notice

Flora & Flavor is a fictional restaurant and portfolio project. Reservation and ordering interactions are demonstrations only; they do not submit real bookings or payments.

## Author

Designed and developed by [Manav Agarwal](https://github.com/manav193).

## License

Released under the [MIT License](LICENSE).
