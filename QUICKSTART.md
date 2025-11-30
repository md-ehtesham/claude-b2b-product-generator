# Quick Start Guide - B2B Product Website Generator

Get your B2B product catalog website up and running in minutes!

---

## Prerequisites Checklist

Before you begin, make sure you have:

- [ ] **Claude Code** installed ([claude.com/claude-code](https://claude.com/claude-code))
- [ ] **Node.js 18+** installed ([nodejs.org](https://nodejs.org))
- [ ] **Jina AI API Key** (free signup at [jina.ai](https://jina.ai))
- [ ] A **product niche** in mind (e.g., "Herbal Extracts", "Industrial Chemicals")

---

## Step 1: Get Your Jina API Key

1. Go to [jina.ai](https://jina.ai)
2. Sign up for a free account
3. Navigate to API Keys section
4. Copy your API key (looks like: `jina_xxxxxxxxxxxxx`)

**Why Jina?** We use Jina AI to automatically source high-quality product images from Unsplash.

---

## Step 2: Navigate to the Generator Directory

```bash
cd claude-b2b-product-generator
```

---

## Step 3: Install Playwright MCP (One-Time Setup)

```bash
npm install -g @playwright/mcp
```

This enables visual testing of your generated website.

---

## Step 4: Start Claude Code

```bash
claude-code
```

Or if you're using the Claude Code GUI, open this directory in Claude Code.

---

## Step 5: Provide Your Requirements

When the orchestrator starts, it will ask you for:

### Required Inputs:

**1. Product Niche**
```
Example: "Herbal Extracts"
Other ideas:
  - Industrial Chemicals
  - Laboratory Equipment
  - Pharmaceutical Ingredients
  - Biotechnology Products
  - Agricultural Inputs
  - Packaging Materials
  - Manufacturing Components
```

**2. Jina API Key**
```
Example: jina_xxxxxxxxxxxxxxxxxxxxx
Paste the key you got from jina.ai
```

**3. Target Market/Region**
```
Examples:
  - North America (USA & Canada)
  - European Union
  - APAC (Asia-Pacific)
  - Global
  - United States only
  - India & Southeast Asia
```

### Optional Input:

**4. Design/Theme** (if not provided, will auto-generate)
```
Example: "Modern B2B with blue primary color (#1E40AF),
          professional sans-serif fonts, trust-building layout"

Or just press Enter to auto-generate a clean B2B design.
```

---

## Step 6: Watch the Magic Happen

The orchestrator will now:

1. ✅ Generate category structure for your niche
2. ✅ Create 50-100+ products with complete data
3. ✅ Source images from Unsplash via Jina API
4. ✅ Build the Next.js website
5. ✅ Test everything with Playwright
6. ✅ Report completion with zero 404s

**This process takes 15-30 minutes depending on product count.**

---

## Step 7: What You'll Get

### Generated Directory Structure:

```
your-b2b-website/
├── app/                    # Next.js pages
│   ├── (home)/
│   ├── categories/
│   ├── products/
│   ├── about/
│   ├── contact/
│   └── rfq/
├── components/             # React components
│   ├── product/
│   ├── forms/
│   └── layout/
├── data/                   # Product & category data
│   ├── categories.json
│   └── products/
├── lib/                    # Helper functions
├── public/                 # Static assets
├── package.json
└── README.md
```

### What's Included:

✅ **100+ Product Pages** with:
- Complete technical specifications
- 10-15 certifications
- 10-15 applications
- SEO-optimized descriptions
- Benefits, features, FAQs
- High-quality images
- Request Quote & Sample buttons

✅ **Category Pages** with:
- Product grids and filters
- SEO-optimized content
- Category banners

✅ **Static Pages**:
- About Us
- Certifications
- Manufacturing
- Quality Control
- Contact (with RFQ form)
- Privacy Policy
- Terms of Service

✅ **SEO Optimization**:
- Schema markup on all pages
- Meta tags
- Internal linking
- Sitemap

✅ **Lead-Gen Forms**:
- Request a Quote forms
- Request a Sample forms
- Bulk inquiry forms

---

## Step 8: Run Your Website Locally

Once generation is complete:

```bash
cd your-b2b-website
npm install
npm run dev
```

Visit: **http://localhost:3000**

---

## Step 9: Customize (Optional)

### Update Company Information:

Edit `/app/about/page.tsx`, `/app/contact/page.tsx` with your:
- Company name
- Contact details
- Company history
- Office locations

### Update Product Data:

Edit `/data/products/*.json` to:
- Adjust specifications
- Update pricing/MOQ details
- Modify certifications
- Change applications

### Customize Design:

Edit `tailwind.config.js` for:
- Brand colors
- Typography
- Spacing

---

## Step 10: Deploy (Production)

### Option 1: Vercel (Recommended)

```bash
npm install -g vercel
vercel
```

Follow the prompts to deploy.

### Option 2: Netlify

```bash
npm run build
# Upload the 'out' folder to Netlify
```

### Option 3: Your Own Server

```bash
npm run build
npm start
```

---

## 🎯 Real-World Example

**Input:**
```
Niche: Herbal Extracts
Jina API Key: jina_abc123xyz
Target Market: North America
Design: (auto-generate)
```

**Output (in 20 minutes):**
- 8 main categories
- 100+ products (Ashwagandha, Curcumin, Berberine, etc.)
- All images sourced from Unsplash
- Complete Next.js website
- All pages tested with Playwright
- Zero 404 errors
- Fully responsive
- SEO-optimized

---

## 🔧 Troubleshooting

### Issue: "Jina API key invalid"

**Solution:**
- Double-check your API key
- Make sure there are no extra spaces
- Generate a new key at jina.ai

### Issue: "Playwright not found"

**Solution:**
```bash
npm install -g @playwright/mcp
```

### Issue: "Not enough products"

**Solution:**
The stuck agent will ask if you want more. Respond with desired count.

### Issue: "Images not loading"

**Solution:**
- Verify Jina API key
- Check internet connection
- Some Unsplash URLs may expire (rare)

---

## 📞 Need Help?

If you encounter issues:

1. Check the **stuck agent messages** - it will ask for your input when needed
2. Review **[README.md](./README.md)** for detailed documentation
3. Check **[B2B-GENERATOR-SPEC.md](./B2B-GENERATOR-SPEC.md)** for technical details

---

## 🚀 You're Ready!

```bash
cd claude-b2b-product-generator
claude-code
```

Provide your niche, API key, and target market → Get your B2B website in minutes! 🎉

---

**Tip:** The more specific your niche, the better the results. "Herbal Extracts for Nutraceuticals" is better than "Health Products".
