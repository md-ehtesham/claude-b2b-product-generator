# B2B Product Lead-Generation Website Generator Specification

## Overview
A specialized Claude Code generator for creating comprehensive B2B product catalog websites focused on lead generation (NOT e-commerce). Built on the multi-agent orchestration architecture.

## User Inputs

### Required
1. **Product Niche** - The industry/product category (e.g., "Herbal Extracts", "Industrial Chemicals", "Laboratory Equipment")
2. **Jina API Key** - For automated image sourcing from Unsplash
3. **Target Market/Region** - Geographic focus (e.g., "North America", "EU", "APAC", "Global")

### Optional
4. **Design/Theme** - UI design preferences (if not provided, auto-generate clean B2B design)

## Core Architecture

### Data Structure Generation

**Category Hierarchy:**
```
Niche (e.g., Herbal Extracts)
├── Category 1: Standardized Herbal Extracts
│   ├── Subcategory: Ayurvedic Extracts
│   │   ├── Product: Ashwagandha KSM-66
│   │   ├── Product: Curcumin 95%
│   │   └── Product: Berberine Extract
│   └── Subcategory: Adaptogenic Extracts
├── Category 2: Organic Extracts
├── Category 3: Branded Ingredients
├── Category 4: Vitamins & Minerals
├── Category 5: Probiotics
└── ... (comprehensive category structure)
```

**Product Data Model:**
Each product must include:

```typescript
interface Product {
  name: string;
  sku: string;
  category: string;
  subcategory: string;

  // Technical Specifications
  specifications: {
    assayPercentage?: string;        // e.g., "95%"
    extractionRatio?: string;        // e.g., "10:1"
    plantPartUsed?: string;          // e.g., "Root", "Leaf"
    solubility?: string;             // e.g., "Water soluble"
    meshSize?: string;               // e.g., "80 mesh"
    carrierPercentage?: string;      // e.g., "Maltodextrin 5%"
    appearance?: string;             // e.g., "Fine brown powder"
    odor?: string;                   // e.g., "Characteristic"
    moisture?: string;               // e.g., "≤5%"
    heavyMetals?: string;            // e.g., "≤10ppm"
    microbiology?: {
      totalPlateCount?: string;
      yeastMold?: string;
      ecoli?: string;
      salmonella?: string;
    };
  };

  // Certifications
  certifications: string[];          // ["Halal", "Kosher", "GMP", "Organic", "ISO 22000", "FSSAI", "FDA-compliant", "Non-GMO", "COA Available", "MSDS Available", "Allergen Statement"]

  // Applications
  applications: string[];            // ["Nutraceuticals", "Dietary Supplements", "Beverages", "Gummies", "Tablets & Capsules", "Sports Nutrition", "Functional Foods", "Cosmetics", "Skin Care"]

  // Marketing Content
  description: string;               // SEO-optimized detailed description
  benefits: string[];                // Key benefits/selling points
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
}
```

## Image Sourcing Strategy

### Using Jina AI (r.jina.ai + s.jina.ai)

**Step 1: Search Unsplash**
```
s.jina.ai/https://unsplash.com/s/photos/{product-name}
```
Returns: Search results page with links to individual images

**Step 2: Scrape Image URLs**
```
r.jina.ai/{individual-unsplash-image-url}
```
Returns: High-quality image URL from the Unsplash result page

**Image Requirements:**
- **Hero images**: 1920x1080 minimum, professional product photography
- **Gallery images**: 3-5 images per product showing different angles/uses
- **Category banners**: Wide format, industry-relevant
- **Homepage hero**: Premium, trust-building imagery

**Fallback Strategy:**
If Unsplash doesn't have good results for a specific product, use:
- Generic category imagery
- Industry/application imagery
- Manufacturing/laboratory imagery

## Lead Generation Focus

### NO E-COMMERCE FUNCTIONALITY
- ❌ No "Add to Cart" buttons
- ❌ No checkout process
- ❌ No shopping cart
- ❌ No payment gateways

### YES LEAD CAPTURE
- ✅ "Request a Quote" (RFQ) buttons on every product
- ✅ "Request a Sample" buttons on every product
- ✅ Contact forms with product pre-filled
- ✅ Bulk inquiry forms
- ✅ Catalog download lead magnet
- ✅ WhatsApp/Email quick contact
- ✅ Custom quote calculator (optional)

### Lead Capture Form Fields
```typescript
interface LeadForm {
  productName: string;        // Pre-filled
  companyName: string;        // Required
  contactPerson: string;      // Required
  email: string;              // Required
  phone: string;              // Required
  country: string;            // Required
  quantity: string;           // "MOQ", "500kg", "1 ton", etc.
  message: string;            // Optional
  requestType: "Quote" | "Sample" | "Bulk Inquiry";
}
```

## Page Structure

### 1. Homepage
- Hero section with value proposition
- Featured categories
- Featured products
- Certifications showcase
- Industries served
- Trust indicators (years in business, countries served, certifications)
- Latest blog posts
- CTA sections for RFQ

### 2. Category Pages
- Category hero banner
- Category description (SEO-optimized)
- Subcategory navigation
- Product grid with filters
- Bulk inquiry CTA
- Related categories
- Industry applications
- Breadcrumb navigation

### 3. Product Pages
- Product hero image
- Product name and SKU
- **Prominent RFQ and Sample buttons**
- Technical specifications table
- Certifications badges
- Applications list
- Benefits and features
- Product image gallery
- FAQ section
- Related products
- Suggested alternatives
- SEO schema markup
- Breadcrumb navigation

### 4. Industry/Application Pages
- Industry overview
- Relevant product categories
- Use cases and applications
- Success stories (optional)
- Industry-specific certifications
- CTA for consultation/quote

### 5. Static Pages
- **About Us**: Company story, mission, values
- **Certifications**: All certifications with badges and descriptions
- **Manufacturing**: Process, facilities, quality control
- **Quality Control**: Testing, compliance, standards
- **Contact Us**: Multiple contact options, office locations, inquiry form
- **RFQ Page**: Dedicated bulk quote request page
- **Blog**: Industry insights, product guides (SEO)
- **Privacy Policy**: GDPR-compliant
- **Terms of Service**: B2B terms
- **Sitemap**: XML and HTML

## SEO Strategy

### On-Page SEO
- **Title tags**: Clickbait + Keyword-rich (e.g., "Buy Premium Ashwagandha KSM-66 Extract | 5% Withanolides | Bulk Supplier USA")
- **Meta descriptions**: Compelling, benefit-focused, include CTA
- **H1-H6 hierarchy**: Proper structure
- **Internal linking**: Category ↔ Products ↔ Industries ↔ Certifications
- **Image alt text**: Descriptive and keyword-rich
- **URL structure**: `/category/subcategory/product-name`

### Schema Markup
```json
{
  "@context": "https://schema.org/",
  "@type": "Product",
  "name": "Ashwagandha KSM-66 Extract",
  "description": "...",
  "sku": "ASH-KSM66-001",
  "brand": {
    "@type": "Brand",
    "name": "[Company Name]"
  },
  "offers": {
    "@type": "Offer",
    "availability": "https://schema.org/InStock",
    "priceSpecification": {
      "@type": "PriceSpecification",
      "price": "Contact for Quote"
    }
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "127"
  }
}
```

### Content Strategy
- Long-form product descriptions (300-500 words)
- Benefits-focused copy
- Technical specifications for credibility
- FAQ sections for long-tail keywords
- Blog posts targeting industry keywords
- Certification pages for trust keywords

## UI/UX Design Principles

### B2B Design Language
- **Professional**: Clean, modern, trustworthy
- **Information-dense**: Technical specs visible
- **Trust-building**: Certifications, years in business, client logos
- **Efficient**: Easy navigation, quick RFQ process
- **Mobile-responsive**: Works on tablets used in manufacturing floors

### Color Palette (Auto-generated if not provided)
- **Primary**: Deep blue or green (trust, professionalism)
- **Secondary**: Orange or gold (urgency, premium)
- **Accent**: Teal or purple (modern, innovative)
- **Neutrals**: Grays, whites for readability

### Typography
- **Headings**: Professional sans-serif (e.g., Inter, Poppins)
- **Body**: Readable sans-serif (e.g., Open Sans, Roboto)
- **Technical specs**: Monospace for data tables

### Components
- Product cards with specs preview
- Certification badges
- RFQ modal/forms
- Comparison tables
- Specification data tables
- Image galleries with zoom
- Sticky CTA buttons
- Breadcrumb navigation
- Category mega-menus

## Technical Implementation

### Tech Stack (Recommended)
- **Framework**: Next.js 14+ (App Router)
- **Styling**: Tailwind CSS v4
- **Content**: JSON/YAML data files or Headless CMS
- **Forms**: React Hook Form + Zod validation
- **Email**: Nodemailer or SendGrid for lead notifications
- **Images**: Next/Image with Unsplash URLs
- **SEO**: next-seo package
- **Schema**: JSON-LD in head

### File Structure
```
/
├── app/
│   ├── (homepage)/
│   ├── categories/
│   │   └── [category]/
│   │       └── [subcategory]/
│   │           └── page.tsx
│   ├── products/
│   │   └── [slug]/
│   │       └── page.tsx
│   ├── industries/
│   │   └── [industry]/
│   ├── about/
│   ├── certifications/
│   ├── manufacturing/
│   ├── contact/
│   ├── rfq/
│   └── blog/
├── components/
│   ├── product/
│   │   ├── ProductCard.tsx
│   │   ├── ProductDetail.tsx
│   │   ├── RFQButton.tsx
│   │   └── SampleRequestButton.tsx
│   ├── forms/
│   │   ├── RFQForm.tsx
│   │   └── SampleRequestForm.tsx
│   └── layout/
├── data/
│   ├── categories.json
│   ├── products/
│   │   ├── herbal-extracts.json
│   │   └── ...
│   └── certifications.json
└── lib/
    ├── jina-api.ts
    ├── product-generator.ts
    └── seo-helpers.ts
```

## Automation Workflow

### Phase 1: Data Generation
1. User provides niche + API key + target market
2. System generates category structure based on niche
3. System generates products for each category/subcategory
4. System generates technical specs, certifications, applications
5. System generates SEO content, FAQs, descriptions

### Phase 2: Image Sourcing
1. For each product, search Unsplash via s.jina.ai
2. Scrape individual image URLs via r.jina.ai
3. Select best quality images
4. Organize hero + gallery images
5. Source category banners and homepage hero

### Phase 3: Website Generation
1. Generate Next.js project structure
2. Create data files (JSON) with all products/categories
3. Generate product page templates
4. Generate category page templates
5. Generate static pages (About, Contact, etc.)
6. Implement RFQ/Sample request forms
7. Add schema markup and SEO meta
8. Create internal linking structure
9. Generate sitemap and robots.txt

### Phase 4: Testing
1. Playwright validates all pages render
2. Test RFQ form submissions
3. Test product navigation
4. Verify no 404s on internal links
5. Check responsive design
6. Verify schema markup validity

## Example Niche: Herbal Extracts

### Auto-Generated Categories
1. **Standardized Herbal Extracts**
   - Ayurvedic Extracts
   - Traditional Chinese Medicine Extracts
   - Western Herbal Extracts

2. **Organic Extracts**
   - USDA Organic Certified
   - EU Organic Certified

3. **Branded Ingredients**
   - Patented Formulations
   - Trademarked Blends

4. **Vitamins & Minerals**
   - Water-Soluble Vitamins
   - Fat-Soluble Vitamins
   - Mineral Compounds

5. **Probiotics**
   - Lactobacillus Strains
   - Bifidobacterium Strains
   - Spore-Based Probiotics

6. **Bulk Formulations**
   - Pre-Mixed Blends
   - Custom Formulation Services

7. **Plant Powders**
   - Spray-Dried Powders
   - Freeze-Dried Powders

8. **Botanical Derivatives**
   - Essential Oils
   - CO2 Extracts
   - Isolates

### Example Products per Category

**Standardized Herbal Extracts → Ayurvedic Extracts:**
- Ashwagandha KSM-66 (5% Withanolides)
- Curcumin 95% (Turmeric Extract)
- Berberine HCl 97%
- Boswellia Serrata 65% (Boswellic Acid)
- Bacopa Monnieri 50% (Bacosides)
- Tribulus Terrestris 40% (Saponins)
- Gymnema Sylvestre 75% (Gymnemic Acid)
- Fenugreek Seed Extract 50% (Saponins)

Each product gets full specs, certs, applications, images, SEO content.

## Success Criteria

✅ **Comprehensive product catalog** generated automatically
✅ **All images sourced** from Unsplash via Jina API
✅ **Lead-gen focused** (no e-commerce)
✅ **SEO-optimized** with schema markup
✅ **Professional B2B design**
✅ **No 404 errors** on internal links
✅ **All pages validated** by Playwright
✅ **RFQ/Sample forms** functional
✅ **Mobile responsive**
✅ **Fast performance**

## Future Enhancements (Optional)
- Multi-language support based on target market
- Dynamic pricing tiers (MOQ-based)
- Product comparison tool
- Advanced filtering (by certification, application, spec ranges)
- PDF catalog generator
- Quote history dashboard for returning visitors
- Integration with CRM systems
- Live chat for B2B sales
