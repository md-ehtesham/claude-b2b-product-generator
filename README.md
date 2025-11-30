# B2B Product Lead-Generation Website Generator

**Powered by Claude Code Multi-Agent Orchestration**

Automatically generate comprehensive, SEO-optimized B2B product catalog websites focused on lead generation (not e-commerce). This system uses Claude Code's 200k context window as an orchestrator that delegates tasks to specialized subagents for data generation, implementation, and visual testing.

---

## 🎯 What This Generator Does

This system automatically creates **production-ready B2B product websites** that include:

✅ **Comprehensive Product Catalog** - 50-100+ products with detailed specs, certifications, applications
✅ **Intelligent Category Structure** - 6-8 main categories with subcategories tailored to your niche
✅ **Automated Image Sourcing** - High-quality images from Unsplash via Jina AI API
✅ **Lead-Gen Focused UI** - Request Quote & Sample buttons (NO e-commerce/checkout)
✅ **SEO Optimization** - Schema markup, meta tags, internal linking, sitemaps
✅ **Technical Specifications** - Complete specs, certifications, applications for each product
✅ **B2B Design** - Professional, trust-building design with certification badges
✅ **Fully Tested** - Every page validated with Playwright visual testing

---

## 🏗️ Architecture

### Multi-Agent System

```
┌─────────────────────────────────────────────────────┐
│  ORCHESTRATOR (Claude Code - 200k context)         │
│  • Maintains big picture and project state         │
│  • Creates and tracks todo list                    │
│  • Delegates tasks one-by-one to subagents         │
└─────────────────────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│   CODER      │ │   TESTER     │ │   STUCK      │
│  (Sonnet)    │ │  (Sonnet)    │ │  (Sonnet)    │
├──────────────┤ ├──────────────┤ ├──────────────┤
│ • Implements │ │ • Visual QA  │ │ • Human      │
│   code       │ │   with       │ │   escalation │
│ • Generates  │ │   Playwright │ │ • Gets user  │
│   data       │ │ • Screenshots│ │   decisions  │
│ • Integrates │ │ • Validates  │ │ • No         │
│   Jina API   │ │   pages      │ │   fallbacks  │
└──────────────┘ └──────────────┘ └──────────────┘
```

### Key Principle: "No Fallbacks"

When ANY agent encounters an error, it **immediately escalates** to the `stuck` agent, which asks the human for guidance. No blind workarounds or assumptions.

---

## 🚀 Quick Start

### Prerequisites

1. **Claude Code** installed and configured
2. **Node.js** 18+ (for Playwright MCP)
3. **Jina AI API Key** (get free at [jina.ai](https://jina.ai))

### Installation

```bash
# Clone or navigate to this directory
cd claude-b2b-product-generator

# Install Playwright MCP (for visual testing)
npm install -g @playwright/mcp

# You're ready to go!
```

### Usage

1. **Start Claude Code** in this directory:
   ```bash
   claude-code
   ```

2. **Provide Your Requirements:**

   The orchestrator will ask you for:
   - **Product Niche** (e.g., "Herbal Extracts", "Industrial Chemicals", "Laboratory Equipment")
   - **Jina API Key** (for image sourcing)
   - **Target Market/Region** (e.g., "North America", "EU", "Global")
   - **Design/Theme** (optional - will auto-generate if not provided)

3. **Sit Back and Watch:**

   The orchestrator will:
   - Generate category structure for your niche
   - Create 50-100+ products with complete data
   - Source images via Jina API from Unsplash
   - Build the Next.js website
   - Test everything with Playwright
   - Report completion with zero 404s

---

## 📋 Example: Herbal Extracts Niche

**Input:**
```
Niche: Herbal Extracts
Target Market: North America
Jina API Key: your-api-key-here
```

**Generated Output:**

### Categories (8 main categories)
1. Standardized Herbal Extracts
   - Ayurvedic Extracts
   - Traditional Chinese Medicine Extracts
   - Western Herbal Extracts
   - Adaptogenic Extracts

2. Organic Herbal Extracts
   - USDA Organic Certified
   - EU Organic Certified
   - India Organic Certified

3. Branded Ingredients
4. Vitamins & Minerals
5. Probiotics & Enzymes
6. Bulk Formulations
7. Plant Powders
8. Botanical Derivatives

### Sample Products (100+ total)
**Ayurvedic Extracts:**
- Ashwagandha KSM-66 (5% Withanolides)
- Curcumin 95% (Turmeric Extract)
- Berberine HCl 97%
- Boswellia Serrata 65%
- Bacopa Monnieri 50%
- ... (15 more)

Each product includes:
- Full technical specifications (assay %, extraction ratio, solubility, mesh size, etc.)
- 10-15 certifications (Halal, Kosher, GMP, Organic, ISO, FDA, etc.)
- 10-15 applications (supplements, beverages, cosmetics, etc.)
- 300-500 word SEO-optimized description
- 5+ benefits and features
- 5-7 FAQs
- Hero image + 3-5 gallery images

### Pages Generated
- **Homepage** with hero, featured categories, trust indicators
- **8 Category pages** with product grids and filters
- **100+ Product pages** with RFQ buttons, specs tables, schema markup
- **About Us, Certifications, Manufacturing, Quality Control**
- **Contact, RFQ Form, Blog, Privacy Policy, Terms**
- **Sitemap (XML & HTML)**

### Technology Stack
- Next.js 14 (App Router)
- Tailwind CSS v4
- TypeScript
- React Hook Form + Zod
- Playwright for testing
- Jina AI for images

---

## 🎨 Features in Detail

### Lead Generation (NOT E-Commerce)

**What's Included:**
- ✅ "Request a Quote" buttons on every product
- ✅ "Request a Sample" buttons on every product
- ✅ Contact forms with product pre-filled
- ✅ Bulk inquiry forms
- ✅ WhatsApp/Email quick contact
- ✅ Lead capture modals

**What's NOT Included:**
- ❌ Add to Cart buttons
- ❌ Shopping cart
- ❌ Checkout process
- ❌ Payment gateways
- ❌ E-commerce pricing

### Jina AI Image Sourcing

**How it works:**
1. **Search Unsplash** via `s.jina.ai/https://unsplash.com/s/photos/{product-name}`
2. **Extract photo URLs** from search results
3. **Scrape high-res images** via `r.jina.ai/{unsplash-photo-url}`
4. **Select best images** for hero and gallery

**Image Quality:**
- Hero images: 1920x1080 minimum
- Gallery images: 1200x800 minimum, 3-5 per product
- Category banners: 1920x600
- Professional, trust-building photography

### SEO Optimization

**On-Page SEO:**
- Clickbait-style titles: "Buy Premium Ashwagandha KSM-66 | 5% Withanolides | Bulk Supplier USA"
- Compelling meta descriptions with CTAs
- Proper H1-H6 hierarchy
- Internal linking (categories ↔ products ↔ industries)
- Image alt text with keywords
- Clean URLs: `/category/subcategory/product-name`

**Schema Markup:**
- Product schema with offers
- Organization schema
- Breadcrumb schema
- FAQ schema
- Review/Rating schema

**Content:**
- 300-500 word product descriptions
- Benefits and features
- FAQ sections (5-7 questions per product)
- Blog posts (optional)

### Visual Testing with Playwright

**Every page is tested:**
- ✅ All product pages render correctly
- ✅ All category pages load
- ✅ RFQ forms submit successfully
- ✅ No 404 errors on internal links
- ✅ Responsive design verified
- ✅ Schema markup present
- ✅ Screenshots captured as proof

---

## 📁 Project Structure

```
claude-b2b-product-generator/
├── .claude/
│   ├── CLAUDE.md                          # Orchestrator configuration
│   ├── agents/
│   │   ├── coder.md                       # Implementation agent
│   │   ├── tester.md                      # Visual testing agent
│   │   └── stuck.md                       # Human escalation agent
│   └── skills/
│       └── b2b-product-generation/
│           └── SKILL.md                   # B2B generation guidelines
├── examples/
│   ├── herbal-extracts-categories.example.json
│   └── product-example.json
├── .mcp.json                              # Playwright MCP config
├── .gitignore
├── B2B-GENERATOR-SPEC.md                  # Technical specification
└── README.md                              # This file
```

**Generated Website Structure:**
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
  /about
  /certifications
  /manufacturing
  /contact
  /rfq

/components
  /product
    /ProductCard.tsx
    /ProductDetail.tsx
    /RFQButton.tsx
  /forms
    /RFQForm.tsx
    /SampleRequestForm.tsx
  /layout

/data
  /categories.json
  /products/
  /certifications.json

/lib
  /jina-api.ts
  /product-generator.ts
  /seo-helpers.ts
```

---

## 🔧 Customization

### Supported Niches

This generator works for **any B2B product niche**, including:

- 🌿 Herbal Extracts & Nutraceuticals
- ⚗️ Industrial Chemicals
- 🧪 Laboratory Equipment & Supplies
- 💊 Pharmaceutical Ingredients
- 🏭 Manufacturing Components
- 🔬 Biotechnology Products
- 🌾 Agricultural Inputs
- 📦 Packaging Materials
- 🔩 Industrial Hardware
- ... and many more!

### Design Customization

**Option 1: Provide Your Design**
```
Design: Clean, modern B2B with blue primary color (#1E40AF),
        professional sans-serif fonts, trust-building layout
```

**Option 2: Auto-Generate**
The system will create a professional B2B design automatically with:
- Clean, trustworthy color palette
- Professional typography
- Information-dense layouts
- Trust-building elements

### Product Quantity

- **Default:** 50-100 products
- **Customizable:** Request more or fewer products per category
- **Distribution:** Automatically spread across categories

---

## 🛠️ Workflow Details

### Phase 1: Data Generation (Coder Agent)
1. Generate category structure JSON
2. Generate product data files with:
   - Technical specifications
   - Certifications
   - Applications
   - SEO content
   - FAQs

### Phase 2: Image Sourcing (Coder Agent)
1. Search Unsplash via Jina API for each product
2. Extract high-quality image URLs
3. Select hero and gallery images
4. Source category banners
5. Source homepage hero

### Phase 3: Website Generation (Coder Agent)
1. Set up Next.js 14 project
2. Create product page templates
3. Create category page templates
4. Implement RFQ/Sample request forms
5. Add SEO meta tags and schema markup
6. Create static pages
7. Implement internal linking

### Phase 4: Testing (Tester Agent)
1. Navigate to all pages with Playwright
2. Take screenshots
3. Verify RFQ buttons present
4. Test form submissions
5. Check responsive design
6. Validate no 404 errors

---

## ⚙️ Configuration

### .mcp.json (Playwright MCP)

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"],
      "env": {}
    }
  }
}
```

### Environment Variables (Optional)

```env
JINA_API_KEY=your-api-key-here
NEXT_PUBLIC_SITE_NAME=Your Company Name
NEXT_PUBLIC_CONTACT_EMAIL=sales@yourcompany.com
```

---

## 📊 Success Criteria

Before the orchestrator reports completion, it verifies:

- ✅ All user inputs collected
- ✅ Category structure generated (6-8+ categories)
- ✅ Product catalog generated (50-100+ products)
- ✅ All products have complete specs, certs, applications
- ✅ All images sourced via Jina API
- ✅ All product pages have RFQ and Sample buttons
- ✅ All category and static pages created
- ✅ SEO meta tags and schema markup implemented
- ✅ Internal linking strategy implemented
- ✅ All pages tested with Playwright
- ✅ Zero 404 errors
- ✅ RFQ forms functional
- ✅ Responsive design verified

---

## 🔍 Troubleshooting

### "Jina API key invalid"
- Verify your Jina API key at [jina.ai](https://jina.ai)
- Ensure no extra spaces in the key
- The stuck agent will ask for a new key if needed

### "Playwright not found"
```bash
npm install -g @playwright/mcp
```

### "Not enough products generated"
- The orchestrator will ask if you want more products
- Specify minimum product count when starting

### "Images not loading"
- Check Jina API key validity
- Verify internet connection
- Unsplash images may have changed URLs (rare)

---

## 🎯 Best Practices

### For Best Results:

1. **Be Specific with Niche**
   - ✅ Good: "Herbal Extracts for Nutraceuticals"
   - ❌ Too broad: "Health Products"

2. **Provide Clear Target Market**
   - ✅ Good: "North America (USA & Canada)"
   - ❌ Too vague: "Worldwide"

3. **Let the System Work**
   - Don't interrupt the orchestration process
   - Trust the "no fallbacks" philosophy
   - Respond to stuck agent questions promptly

4. **Review Generated Content**
   - Product specs are auto-generated but may need fine-tuning
   - Company-specific information will need customization
   - Pricing and MOQ details should be reviewed

---

## 📚 Documentation

- **[B2B-GENERATOR-SPEC.md](./B2B-GENERATOR-SPEC.md)** - Complete technical specification
- **[.claude/CLAUDE.md](./.claude/CLAUDE.md)** - Orchestrator instructions
- **[.claude/skills/b2b-product-generation/SKILL.md](./.claude/skills/b2b-product-generation/SKILL.md)** - B2B generation guidelines
- **[examples/](./examples/)** - Example category and product data

---

## 🤝 Contributing

This generator is built on the **Claude Code Multi-Agent Architecture**. To customize:

1. Modify `.claude/CLAUDE.md` for orchestration logic
2. Update `.claude/skills/b2b-product-generation/SKILL.md` for generation rules
3. Add new agents in `.claude/agents/` for specialized tasks

---

## 📄 License

This is a custom Claude Code generator. Use it to build amazing B2B product websites!

---

## 🚀 Get Started Now

```bash
cd claude-b2b-product-generator
claude-code
```

Then provide:
1. Your product niche
2. Jina API key
3. Target market

Watch as the multi-agent system builds your complete B2B product catalog website automatically! 🎉

---

**Built with ❤️ using Claude Code Multi-Agent Orchestration**
