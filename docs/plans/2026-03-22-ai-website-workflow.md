# AI Website Building Workflow — Jack Roberts

Source: https://youtu.be/TZUTe7s11-I

Jack Roberts — built and sold a tech startup (60k+ customers), now runs an AI automation business. This video walks through building premium, responsive, SEO-optimized websites using AI tools in ~5 steps.

---

## Tools Used

| Tool | Purpose | URL / Notes |
|------|---------|-------------|
| **Claude Code** | AI coding agent inside VS Code (Antigravity/Cursor) | CLI + VS Code extension |
| **Antigravity (Cursor)** | AI-enhanced code editor (IDE) | The primary workspace |
| **Nana Banana 2** | Image generation model | Used for hero images, 3D assets, deconstructed views |
| **Hailuo (Hixfield/Kling 3.0)** | AI video generation | Turns start+end frames into animated video transitions |
| **Firecrawl** | Web scraping / brand extraction | firecrawl.dev — scrapes brand assets (colors, logos, typography) from any URL; has an API for automation |
| **HTML Website Extractor** | Downloads any website as raw HTML | Google "HTML website extractor" — used to scaffold from existing sites |
| **GitHub** | Code hosting / version control | Repos are created via MCP from within Antigravity |
| **Vercel** | Website hosting & deployment | Free hobby plan; custom domains, analytics, speed insights |
| **Claude Skills (custom)** | Reusable prompt/workflow templates for Claude Code | Shared via community; installed into the IDE |

---

## Claude Skills (Custom Slash Commands)

These are downloadable skill files imported into Claude Code / Antigravity:

1. **Asset Generation Skill** (`/skill-creator` -> 3D asset generator)
   - Generates optimized prompts for image generation tools
   - Outputs structured prompts for assembled view, exploded/deconstructed view, and video transition

2. **Scroll Stop Prompter** (`/scroll-stop-prompter`)
   - Takes a text description and produces an HTML preview + copy-ready prompts for image and video generation

3. **3D Website Builder** (`/scroll-stop-builder`)
   - Builds a full website with scroll-driven animations from a video asset
   - Walks through step-by-step: picks animation file, builds scaffold, integrates assets

4. **SEO Optimization Skill** (`/seo`)
   - Full SEO audit: fetches homepage, discovers internal pages, checks robots.txt/sitemap
   - Scores each page, generates an HTML report with executive summary, keyword analysis, internal linking, action plan
   - Outputs a score out of 100 with prioritized fix recommendations

5. **Skill Creator** (`/skill-creator`)
   - Meta-skill: builds new Claude skills from descriptions
   - Tests the skill, generates examples, iterates

---

## The 5-Step Workflow

### Step 1 — Brand Identity Extraction

1. Go to **firecrawl.dev**
2. Navigate to Scrape > Markdown > Branding
3. Enter the target company's URL
4. Extract: colors, logos, typography, brand voice, taglines
5. Save this as context for all subsequent steps

**Key insight**: Firecrawl has an API, so this can be automated at scale via Claude Code skills.

### Step 2 — Hero Image & Video Asset Creation

1. Open **Nana Banana 2** (image gen)
2. Set aspect ratio to **16:9**, resolution to **2K minimum**, **4 iterations**
3. Generate the **assembled image** (e.g., van full of furniture)
   - Drop in the company logo as a reference image
   - Drop in a real photo from their site for style reference
   - Specify **clean white background** (nothing touching edges — critical for web use)
4. Pick the best result, click **Reference** on it
5. Generate the **exploded/deconstructed image** referencing the first
6. Download both images
7. Go to **Hailuo/Kling 3.0** video generator
   - Upload start frame (assembled) and end frame (exploded)
   - Paste the video transition prompt from the Claude skill
   - Settings: no multi-shot, no enhance, Kling 3.0, 7 seconds
   - Generate and download the video

**Key insight**: The scroll animation is only as good as the start and finish images. Spar with it — do 4-5 versions.

### Step 3 — Website Build (MVP with Scroll-Stopper Animation)

1. Open **Antigravity (Cursor)** with Claude Code
2. Create a new project folder
3. Install the **3D Website Builder** skill
4. Run `/scroll-stop-builder`
5. Point it to the downloaded video file
6. Claude builds an MVP website with:
   - Brand colors and identity from Step 1
   - Scroll-driven animation using the video
   - Logo transitions
   - Mobile responsive layout

**Pro tip**: Use `Shift+Scroll` in Claude Code to toggle between modes:
- Ask before edits
- **Edit automatically** (faster — recommended)
- Plan mode

### Step 4 — Scaffold from Existing Website + Deploy

#### Replicate existing site structure:
1. Google "HTML website extractor"
2. Enter the target company's URL
3. Download as HTML
4. Drop into Antigravity project folder
5. Prompt: "I've downloaded the HTML from the original website. Recreate it with the new copy and the scroll-stopping animation included."
6. Claude replicates the structure, typography, logo — adds the new animation

#### Deploy to Vercel:
1. Connect Antigravity to **GitHub** and **Vercel** via MCP:
   - Get Vercel token: vercel.com/account/settings/tokens
   - Add to MCP config: `@mcp_config` in Antigravity prompt
   - Tell Antigravity: "Add the Vercel MCP with this API key"
2. Prompt: "Create a GitHub repo, publish it, and create a new website on Vercel"
3. Result: live GitHub repo + live Vercel URL
4. To update: "Push the new version live for me please"
5. Buy a domain in Vercel dashboard > Domains

#### Add analytics:
1. Vercel dashboard > Analytics > Enable
2. Copy the analytics code snippet
3. Paste into Antigravity: "Add this analytics code to my website"

### Step 5 — Multi-Page Site + SEO Optimization

#### Add pages:
1. Prompt Antigravity: "Look at my current site and understand the existing design language. Ask me which pages I want to create. For each page, match the existing design exactly. Add full SEO optimization. Include structured data. Make it fully responsive and update the navigation across all pages. After creating all pages, run a full SEO audit across every page."
2. Specify pages (e.g., About, Testimonials, Team)
3. Result: matching design, full SEO (titles, meta descriptions, OG tags, canonical URLs, Twitter cards, JSON-LD structured data), cross-linked navigation, shared CSS

#### Deep SEO audit with Claude skill:
1. Install the SEO optimization skill
2. Run `/seo` in Claude Code
3. Choose full page analysis
4. Provide the website URL
5. Skill performs:
   - Fetch homepage + discover internal pages
   - Fetch robots.txt and sitemap
   - Analyze each page individually
   - Cross-page analysis
   - Score all categories
   - Generate HTML report
6. Output: score/100, executive summary, keyword analysis, internal linking map, prioritized action plan with implementation checklist

---

## Business Model — "MONEY Framework"

For selling websites as a service:

| Letter | Step | Description |
|--------|------|-------------|
| **M** | Map | Find boring niches with existing businesses |
| **O** | Obtain | Get leads — scrape, enrich, get names and contacts |
| **N** | Nail | Build beautiful websites using this workflow |
| **E** | Execute | Give the websites away for **free** (automated at scale) |
| **Y** | Yield | Sell **recurring revenue** services on top |

---

## Key Techniques & Tips

- **One-shot website replication**: Extract HTML from any site, feed to Claude, get a near-identical scaffold with your additions
- **Nana Banana 2 image referencing**: Generate image A, then reference it when generating image B for visual consistency
- **White background rule**: Always specify clean white background for web assets — nothing touching edges
- **2K minimum resolution**: 1K looks amateur
- **4 iterations minimum**: Don't settle on the first generation
- **MCP connections**: Connect GitHub + Vercel to your IDE for seamless deploy from chat
- **Firecrawl API**: Automate brand extraction at scale
- **Edit automatically mode**: Skip confirmation prompts in Claude Code for faster iteration
- **Scroll-driven animations**: Use start/end frame video as the core "scroll stopper" element
