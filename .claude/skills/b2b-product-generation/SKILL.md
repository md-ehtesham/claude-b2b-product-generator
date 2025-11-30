# B2B Product Lead-Generation Website Skill

This skill provides comprehensive guidance for generating B2B product catalog websites focused on lead generation.

## Core Principles

### 1. Lead Generation Focus (NOT E-Commerce)

**What to Include:**
- ✅ "Request a Quote" (RFQ) buttons on every product
- ✅ "Request a Sample" buttons on every product
- ✅ Contact forms with product pre-filled
- ✅ Bulk inquiry forms
- ✅ WhatsApp/Email quick contact buttons
- ✅ Lead capture modals
- ✅ Catalog download (with email capture)

**What to NEVER Include:**
- ❌ "Add to Cart" buttons
- ❌ Shopping cart functionality
- ❌ Checkout process
- ❌ Payment gateways
- ❌ E-commerce pricing (show "Request Quote" instead)

### 2. Professional B2B Design

**Visual Language:**
- Clean, modern, trustworthy aesthetic
- Information-dense layouts (show specs, certs)
- Trust-building elements (certifications, years in business, client logos)
- Professional color palette (blues, greens, or custom brand colors)
- Efficient navigation (B2B buyers know what they want)

**Typography:**
- Headings: Professional sans-serif (Inter, Poppins, DM Sans)
- Body: Readable sans-serif (Open Sans, Roboto)
- Technical specs: Monospace for data tables (JetBrains Mono)

### 3. Comprehensive Product Data

Every product must have:
- Complete technical specifications
- Industry certifications
- Multiple applications
- SEO-optimized descriptions
- FAQ section
- High-quality images

## Jina API Image Sourcing

### How to Use Jina AI

**Step 1: Search Unsplash with s.jina.ai**
```javascript
const searchUrl = `https://s.jina.ai/https://unsplash.com/s/photos/${encodeURIComponent(productName)}`;
// Fetch this URL to get search results page with links to individual photos
```

**Step 2: Extract Individual Photo URLs**
From the search results, extract URLs that look like:
```
https://unsplash.com/photos/abc123xyz
```

**Step 3: Scrape High-Quality Image URLs with r.jina.ai**
```javascript
const imageUrl = `https://r.jina.ai/https://unsplash.com/photos/${photoId}`;
// This returns the actual Unsplash image URL (e.g., images.unsplash.com/photo-xxx)
```

**Step 4: Store Image URLs**
```javascript
{
  "hero": "https://images.unsplash.com/photo-xxx?w=1920",
  "gallery": [
    "https://images.unsplash.com/photo-yyy?w=1200",
    "https://images.unsplash.com/photo-zzz?w=1200",
    "https://images.unsplash.com/photo-aaa?w=1200"
  ]
}
```

### Search Query Strategies

**For Specific Products:**
- "ashwagandha root powder"
- "curcumin turmeric extract"
- "vitamin b12 supplement"
- "probiotic capsules"

**For Generic Category Images:**
- "herbal extract manufacturing"
- "pharmaceutical laboratory"
- "chemical compounds industrial"
- "vitamin supplements bottles"

**For Homepage Hero:**
- "B2B manufacturing facility"
- "pharmaceutical production line"
- "industrial warehouse modern"
- "laboratory research professional"

### Image Quality Requirements

- **Hero Images**: 1920x1080 minimum, professional photography
- **Gallery Images**: 1200x800 minimum, 3-5 per product
- **Category Banners**: 1920x600 wide format
- **Homepage Hero**: 1920x1080, trust-building imagery

## Product Data Structure

### TypeScript Interfaces

```typescript
interface Category {
  id: string;
  name: string;
  slug: string;
  description: string;
  metaTitle: string;
  metaDescription: string;
  image: string;
  subcategories: Subcategory[];
}

interface Subcategory {
  id: string;
  name: string;
  slug: string;
  description: string;
  parentCategory: string;
}

interface Product {
  id: string;
  sku: string;
  name: string;
  slug: string;
  category: string;
  subcategory: string;

  // Technical Specifications
  specifications: {
    assayPercentage?: string;        // "95%"
    extractionRatio?: string;        // "10:1"
    plantPartUsed?: string;          // "Root"
    solubility?: string;             // "Water soluble"
    meshSize?: string;               // "80 mesh"
    carrierPercentage?: string;      // "Maltodextrin 5%"
    appearance?: string;             // "Fine brown powder"
    odor?: string;                   // "Characteristic"
    taste?: string;                  // "Bitter"
    moisture?: string;               // "≤5%"
    heavyMetals?: string;            // "≤10ppm"
    arsenic?: string;                // "≤1ppm"
    lead?: string;                   // "≤2ppm"
    cadmium?: string;                // "≤1ppm"
    mercury?: string;                // "≤0.5ppm"
    microbiology?: {
      totalPlateCount?: string;      // "≤1000 cfu/g"
      yeastMold?: string;            // "≤100 cfu/g"
      ecoli?: string;                // "Negative"
      salmonella?: string;           // "Negative"
      staphylococcus?: string;       // "Negative"
    };
    packaging?: string;              // "25kg fiber drum"
    shelfLife?: string;              // "24 months"
    storage?: string;                // "Cool, dry place"
  };

  // Certifications
  certifications: string[];          // ["Halal", "Kosher", "GMP", "Organic USDA", ...]

  // Applications
  applications: string[];            // ["Dietary Supplements", "Nutraceuticals", ...]

  // Marketing Content
  description: string;               // 300-500 words, SEO-optimized
  benefits: string[];                // Key benefits
  features: string[];                // Unique features
  faqs: Array<{
    question: string;
    answer: string;
  }>;

  // SEO
  metaTitle: string;                 // Clickbait-style SEO title
  metaDescription: string;
  keywords: string[];

  // Media
  images: {
    hero: string;
    gallery: string[];
  };

  // Related
  relatedProducts?: string[];        // Product IDs
  alternatives?: string[];           // Alternative product IDs
}
```

### Example Product Data (Ashwagandha KSM-66)

```json
{
  "id": "ash-ksm66-001",
  "sku": "ASH-KSM66-5WT",
  "name": "Ashwagandha KSM-66 Extract 5% Withanolides",
  "slug": "ashwagandha-ksm66-extract-5-withanolides",
  "category": "standardized-herbal-extracts",
  "subcategory": "ayurvedic-extracts",

  "specifications": {
    "assayPercentage": "5% Withanolides by HPLC",
    "extractionRatio": "10:1",
    "plantPartUsed": "Root",
    "solubility": "Slightly soluble in water, soluble in ethanol",
    "meshSize": "80 mesh",
    "appearance": "Light brown fine powder",
    "odor": "Characteristic",
    "taste": "Slightly bitter",
    "moisture": "≤5%",
    "heavyMetals": "≤10ppm",
    "arsenic": "≤1ppm",
    "lead": "≤2ppm",
    "microbiology": {
      "totalPlateCount": "≤1000 cfu/g",
      "yeastMold": "≤100 cfu/g",
      "ecoli": "Negative",
      "salmonella": "Negative"
    },
    "packaging": "25kg fiber drum, inner double plastic bags",
    "shelfLife": "24 months",
    "storage": "Store in cool, dry place. Keep container tightly closed."
  },

  "certifications": [
    "Halal Certified",
    "Kosher Certified",
    "GMP Certified",
    "Organic USDA",
    "ISO 22000",
    "FSSAI Approved",
    "FDA Compliant",
    "Non-GMO Verified",
    "COA Available",
    "MSDS Available",
    "Allergen Statement Available"
  ],

  "applications": [
    "Dietary Supplements",
    "Nutraceuticals",
    "Sports Nutrition",
    "Stress Relief Formulations",
    "Sleep Support Products",
    "Cognitive Health Supplements",
    "Energy & Vitality Blends",
    "Adaptogenic Formulas",
    "Powder Blends",
    "Capsules & Tablets",
    "Functional Beverages",
    "Gummies"
  ],

  "description": "Premium Ashwagandha KSM-66 Extract standardized to 5% Withanolides by HPLC. KSM-66 is the world's most clinically studied ashwagandha extract, backed by 22+ clinical trials. Our high-concentration root extract is manufactured using a proprietary extraction process that retains the full spectrum of bioactive compounds. Ideal for stress management, cognitive function, athletic performance, and overall vitality. Sourced from organic ashwagandha roots and processed in GMP-certified facilities. Perfect for supplement manufacturers, nutraceutical brands, and functional food companies seeking premium, research-backed ingredients.",

  "benefits": [
    "Clinically proven to reduce stress and cortisol levels",
    "Supports healthy testosterone and muscle strength",
    "Enhances cognitive function and memory",
    "Promotes restful sleep and recovery",
    "Boosts energy and endurance naturally",
    "Full-spectrum extract with balanced withanolides",
    "Backed by 22+ clinical studies",
    "Non-GMO, organic, and sustainably sourced"
  ],

  "features": [
    "Standardized to 5% Withanolides by HPLC",
    "10:1 extraction ratio for maximum potency",
    "Only root extract (no leaves) for authenticity",
    "Organic USDA and EU certified",
    "Water-based extraction (no harsh solvents)",
    "Free from heavy metals and contaminants",
    "Halal and Kosher certified",
    "Comprehensive COA and testing documentation"
  ],

  "faqs": [
    {
      "question": "What is the minimum order quantity (MOQ)?",
      "answer": "Our standard MOQ is 25kg (1 drum). For larger quantities or custom formulations, please contact us for volume pricing."
    },
    {
      "question": "Is this the authentic KSM-66 branded ingredient?",
      "answer": "Yes, this is genuine KSM-66® Ashwagandha manufactured under license. We provide certificates of authenticity with every batch."
    },
    {
      "question": "What certifications do you provide?",
      "answer": "We provide Halal, Kosher, Organic USDA, GMP, ISO 22000, COA (Certificate of Analysis), MSDS (Material Safety Data Sheet), and allergen statements with every order."
    },
    {
      "question": "Can you provide samples before bulk ordering?",
      "answer": "Yes! We offer free samples (100-250g) for qualified B2B buyers. Click 'Request a Sample' to get started."
    },
    {
      "question": "What is the shelf life and storage requirement?",
      "answer": "Shelf life is 24 months from manufacture date when stored in a cool, dry place in original sealed packaging. Avoid direct sunlight and moisture."
    }
  ],

  "metaTitle": "Buy Ashwagandha KSM-66 Extract Bulk | 5% Withanolides | Organic Certified | B2B Supplier",
  "metaDescription": "Premium KSM-66 Ashwagandha Extract 5% Withanolides. Organic, GMP certified, clinically studied. Bulk supplier for supplement manufacturers. COA & samples available.",
  "keywords": [
    "ashwagandha ksm-66 bulk",
    "ashwagandha extract supplier",
    "ksm-66 manufacturer",
    "organic ashwagandha powder",
    "withanolides extract",
    "ashwagandha b2b supplier",
    "bulk ashwagandha extract",
    "standardized ashwagandha"
  ],

  "images": {
    "hero": "https://images.unsplash.com/photo-ashwagandha-hero",
    "gallery": [
      "https://images.unsplash.com/photo-ashwagandha-powder",
      "https://images.unsplash.com/photo-ashwagandha-root",
      "https://images.unsplash.com/photo-ashwagandha-capsules"
    ]
  },

  "relatedProducts": ["ash-org-001", "cur-95-001", "ber-hcl-001"],
  "alternatives": ["ash-std-001", "ash-org-root-001"]
}
```

## Category Generation Strategy

### Example: Herbal Extracts Niche

**Main Categories (6-8):**
1. Standardized Herbal Extracts
2. Organic Herbal Extracts
3. Branded Ingredients
4. Vitamins & Minerals
5. Probiotics & Enzymes
6. Bulk Formulations
7. Plant Powders
8. Botanical Derivatives

**Subcategories (2-4 per category):**

**Standardized Herbal Extracts:**
- Ayurvedic Extracts
- Traditional Chinese Medicine Extracts
- Western Herbal Extracts
- Adaptogenic Extracts

**Organic Herbal Extracts:**
- USDA Organic Certified
- EU Organic Certified
- India Organic Certified

**Vitamins & Minerals:**
- Water-Soluble Vitamins (B, C)
- Fat-Soluble Vitamins (A, D, E, K)
- Mineral Compounds
- Vitamin Blends

**Products per Subcategory (10-20):**

**Ayurvedic Extracts:**
1. Ashwagandha KSM-66 (5% Withanolides)
2. Ashwagandha Standard (2.5% Withanolides)
3. Curcumin 95% (Turmeric Extract)
4. Berberine HCl 97%
5. Boswellia Serrata 65% (Boswellic Acid)
6. Bacopa Monnieri 50% (Bacosides)
7. Tribulus Terrestris 40% (Saponins)
8. Gymnema Sylvestre 75% (Gymnemic Acid)
9. Fenugreek Seed Extract 50%
10. Bitter Melon Extract 10:1
11. Guggul Extract 2.5% Guggulsterones
12. Shatavari Root Extract 20%
13. Triphala Extract 40% Tannins
14. Mucuna Pruriens 15% L-Dopa
15. Moringa Leaf Extract 10:1

## SEO Content Generation

### Product Page SEO Title Formula

```
[Product Name] | [Key Spec] | [Certification] | [B2B/Bulk/Supplier]

Examples:
- "Ashwagandha KSM-66 Extract | 5% Withanolides | Organic Certified | Bulk B2B Supplier"
- "Curcumin 95% Turmeric Extract | High Potency | GMP Certified | Wholesale Manufacturer"
- "Vitamin B12 Cyanocobalamin USP | Pharmaceutical Grade | Bulk Supplier USA"
```

### Meta Description Formula

```
[Product name] - [Key benefit]. [Certification]. [Availability]. [CTA]

Examples:
- "Premium Ashwagandha KSM-66 Extract - Clinically proven stress relief. Organic USDA & GMP certified. Bulk quantities available. Request quote & free sample today!"
- "High-purity Curcumin 95% Extract - Maximum bioavailability. ISO & Halal certified. Wholesale pricing for manufacturers. COA provided with every batch."
```

### Product Description Structure

**Paragraph 1 (100-150 words):**
- Product introduction
- Key specifications and benefits
- Certifications and quality assurance

**Paragraph 2 (100-150 words):**
- Detailed technical information
- Applications and use cases
- Sourcing and manufacturing process

**Paragraph 3 (100-150 words):**
- Why choose this product
- Competitive advantages
- Call to action (request quote, sample)

### Internal Linking Strategy

**From Product Pages:**
- Link to parent category
- Link to subcategory
- Link to 3-5 related products
- Link to relevant industry/application pages
- Link to relevant certification pages

**From Category Pages:**
- Link to all products in category
- Link to related categories
- Link to industry pages that use these products
- Link to certification pages

**From Industry Pages:**
- Link to relevant product categories
- Link to featured products for that industry
- Link to certification pages relevant to industry

## Lead Capture Forms

### RFQ (Request for Quote) Form

```typescript
interface RFQForm {
  // Pre-filled from product page
  productName: string;
  productSKU: string;

  // Required fields
  companyName: string;
  contactPerson: string;
  email: string;
  phone: string;
  country: string;

  // Order details
  quantity: string;              // "MOQ", "500kg", "1 ton", etc.
  frequency: string;             // "One-time", "Monthly", "Quarterly"

  // Optional
  message: string;
  hearAboutUs: string;

  // Auto-captured
  timestamp: Date;
  source: string;                // "Product Page", "Category Page", etc.
}
```

### Sample Request Form

```typescript
interface SampleRequestForm {
  // Pre-filled
  productName: string;

  // Required
  companyName: string;
  contactPerson: string;
  email: string;
  phone: string;
  shippingAddress: string;
  city: string;
  state: string;
  country: string;
  zipCode: string;

  // Optional
  intendedUse: string;
  expectedOrderQuantity: string;
  message: string;

  // Auto-captured
  timestamp: Date;
}
```

### Form Validation Rules

```javascript
const validationRules = {
  companyName: {
    required: true,
    minLength: 2,
    message: "Please enter your company name"
  },
  email: {
    required: true,
    pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
    message: "Please enter a valid business email"
  },
  phone: {
    required: true,
    pattern: /^[\d\s\+\-\(\)]+$/,
    message: "Please enter a valid phone number"
  },
  quantity: {
    required: true,
    message: "Please specify required quantity"
  }
};
```

## Schema Markup Templates

### Product Schema

```json
{
  "@context": "https://schema.org/",
  "@type": "Product",
  "name": "Ashwagandha KSM-66 Extract 5% Withanolides",
  "description": "Premium Ashwagandha KSM-66 Extract standardized to 5% Withanolides...",
  "sku": "ASH-KSM66-5WT",
  "brand": {
    "@type": "Brand",
    "name": "[Company Name]"
  },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/products/ashwagandha-ksm66",
    "availability": "https://schema.org/InStock",
    "priceSpecification": {
      "@type": "PriceSpecification",
      "price": "Contact for Quote",
      "priceCurrency": "USD"
    },
    "seller": {
      "@type": "Organization",
      "name": "[Company Name]"
    }
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "127"
  }
}
```

### FAQ Schema

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is the minimum order quantity (MOQ)?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Our standard MOQ is 25kg (1 drum). For larger quantities or custom formulations, please contact us for volume pricing."
      }
    }
  ]
}
```

### Breadcrumb Schema

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://example.com"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Standardized Herbal Extracts",
      "item": "https://example.com/categories/standardized-herbal-extracts"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Ashwagandha KSM-66",
      "item": "https://example.com/products/ashwagandha-ksm66"
    }
  ]
}
```

## UI Components & Patterns

### Product Card (Category Page)

```tsx
interface ProductCardProps {
  product: Product;
}

// Display:
// - Product image
// - Product name
// - Key spec (assay %)
// - Top 3 certifications as badges
// - "Request Quote" button
// - "View Details" link
```

### RFQ Button (Sticky on Product Page)

```tsx
// Sticky button at bottom of viewport (mobile)
// Fixed position on product page sidebar (desktop)
// Opens modal with pre-filled product info
// Always visible as user scrolls
```

### Specifications Table

```tsx
// Two-column table
// Left: Specification name
// Right: Value
// Alternating row colors for readability
// Grouped by category (Physical, Chemical, Microbiological)
```

### Certification Badges

```tsx
// Icon + Text layout
// Display top 6-8 certifications
// Tooltip on hover with full certification name
// Link to certification detail page
```

## Tech Stack Recommendations

### Framework: Next.js 14+ (App Router)

```bash
npx create-next-app@latest b2b-product-catalog --typescript --tailwind --app
```

### Key Dependencies

```json
{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "tailwindcss": "^4.0.0",
    "react-hook-form": "^7.0.0",
    "zod": "^3.0.0",
    "@headlessui/react": "^1.7.0",
    "next-seo": "^6.0.0"
  }
}
```

### Directory Structure

```
/app
  /(home)
    /page.tsx
  /categories
    /[category]
      /page.tsx
      /[subcategory]
        /page.tsx
  /products
    /[slug]
      /page.tsx
  /industries
    /[industry]
      /page.tsx
  /about
  /certifications
  /manufacturing
  /contact
  /rfq
  /blog

/components
  /product
    /ProductCard.tsx
    /ProductDetail.tsx
    /ProductSpecs.tsx
    /RelatedProducts.tsx
  /forms
    /RFQForm.tsx
    /SampleRequestForm.tsx
  /layout
    /Header.tsx
    /Footer.tsx
    /Breadcrumbs.tsx
  /ui
    /Button.tsx
    /Modal.tsx
    /Badge.tsx

/lib
  /jina-api.ts          // Jina API integration
  /product-generator.ts  // Product data generation
  /seo-helpers.ts        // SEO and schema markup
  /form-handlers.ts      // Form submission logic

/data
  /categories.json
  /products
    /herbal-extracts.json
    /vitamins-minerals.json
  /certifications.json
```

## Best Practices

### Performance
- Use Next.js Image component for all images
- Lazy load gallery images
- Implement pagination for large product catalogs
- Use ISR (Incremental Static Regeneration) for product pages

### Accessibility
- Proper heading hierarchy (H1 → H2 → H3)
- Alt text for all images
- ARIA labels for buttons and forms
- Keyboard navigation support
- Color contrast compliance (WCAG AA)

### Mobile Responsiveness
- Mobile-first design approach
- Sticky RFQ button on mobile
- Simplified navigation on small screens
- Touch-friendly buttons (min 44px)
- Readable font sizes (min 16px body text)

### Form UX
- Pre-fill product info in RFQ forms
- Real-time validation
- Clear error messages
- Success confirmation
- Email notifications to admin and user

This skill provides the complete blueprint for generating comprehensive B2B product lead-generation websites!
