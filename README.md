# Sun Astrix - Software Development Agency

A modern, professional marketing website built with Next.js 13, TypeScript, and shadcn/ui components.

## Business Details

- **Company**: Sun Astrix
- **Category**: Technology / Software Development
- **Services**: Custom app development for SMBs and startups
- **Location**: Thailand
- **Contact**: saad@sun.com

## Features

### ✨ Sections Included

1. **Hero Section** - Bold value proposition with stunning visuals
2. **Features** - 6 feature cards showcasing core services
3. **How It Works** - 4-step process diagram
4. **Integrations/Tech Stack** - Technology logos
5. **Pricing** - 3-tier pricing table (Starter, Growth, Enterprise)
6. **Demo/Contact CTA** - Multiple call-to-action sections
7. **Contact Form** - Working mailto: form
8. **Footer** - Complete footer with navigation links

### 🎨 Design Features

- **Dark Mode** - Fully styled with dark theme
- **Gradient Accents** - Purple to blue gradient branding
- **Monospace Font** - JetBrains Mono for brand elements
- **Responsive Design** - Mobile-first with Tailwind breakpoints
- **Smooth Animations** - Hover effects and transitions
- **Professional Icons** - Lucide React icons throughout

### 🛠️ Technical Stack

- **Next.js 13** - App Router with React Server Components
- **TypeScript** - Strict type checking enabled
- **Tailwind CSS** - Utility-first styling
- **shadcn/ui** - High-quality component library
- **Lucide Icons** - Beautiful icon set
- **Next.js Image** - Optimized images with Unsplash placeholders

## Project Structure

```
├── app/
│   ├── layout.tsx      # Root layout with metadata
│   ├── page.tsx        # Main landing page
│   └── globals.css     # Global styles and theme
├── components/
│   └── ui/            # shadcn/ui components
├── lib/
│   ├── siteContent.ts # All website content (typed)
│   └── utils.ts       # Utility functions
└── next.config.js     # Next.js configuration
```

## Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## Content Management

All website content is centralized in `lib/siteContent.ts` as a typed constant. To update:

1. Edit the content in `lib/siteContent.ts`
2. Content is strongly typed - TypeScript will catch any errors
3. No need to touch the JSX in `page.tsx`

## Customization

### Colors

The gradient accent colors (purple to blue) are defined throughout the site. To change:

- Update gradient classes: `from-purple-500 to-blue-600`
- Modify in `app/page.tsx` and `app/globals.css`

### Fonts

- **Primary**: Inter (sans-serif)
- **Accent**: JetBrains Mono (monospace)
- Configure in `app/layout.tsx`

### Images

Replace Unsplash placeholder URLs in `lib/siteContent.ts` with your own images:

- Hero image
- Integration/tech logos

## Contact Form

The contact form uses a `mailto:` link. When submitted, it opens the user's email client with pre-filled information sent to `saad@sun.com`.

To integrate a backend form service:
1. Add form handling logic in `app/page.tsx`
2. Connect to your preferred service (e.g., SendGrid, Resend, Formspree)

## Deployment

This site is ready to deploy to:
- **Vercel** (recommended for Next.js)
- **Netlify**
- **AWS Amplify**
- Any Node.js hosting platform

## License

© 2024 Sun Astrix. All rights reserved.
