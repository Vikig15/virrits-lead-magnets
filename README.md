# VIRRITS Lead Magnets

Interactive tools and calculators for agency owners.

## Tools

### ROI Calculator (`/roi-calculator`)
Calculate the hidden cost of manual operations in your agency. Shows monthly and annual cost of inefficiency with a CTA to book a free workflow audit.

**Live:** [Deployed via Netlify]

## Deployment

Connected to Netlify for automatic deployment on push.

- **Push to `main`** = auto-deploy to production
- **Branch pushes** = preview deployments

## Adding New Tools

Create a new folder at the root level:
```
virrits-lead-magnets/
├── roi-calculator/
├── new-tool-name/
│   └── index.html
└── README.md
```
