# JFL Results AI — Wix Editor Build Guide

Follow these steps exactly to recreate your site in Wix. Each section tells you what element to add, what text to type, and how to style it.

---

## Before You Start

1. Log in to **wix.com** and go to your dashboard
2. Open **"Jfl Results Ai"** (your existing site) or create a new blank site
3. Click **Edit Site** to open the Wix Editor
4. In the top-left, click **Site Design** → set background color to `#0a0a0a` (near black)

---

## GLOBAL SETTINGS (Do These First)

### Set Site Colors
- Go to **Site Design** → **Theme Colors**
- Set your primary color to `#FFD700` (gold)
- Set your background to `#0a0a0a`
- Set text color to `#ffffff`

### Set Site Font
- Go to **Site Design** → **Text Theme**
- Set heading font: **Arial Black** or **Impact** (bold, uppercase feel)
- Set body font: **Arial**

---

## PAGE 1: HOME

### Step 1 — Navigation Bar
1. Click the existing header strip at the top
2. **Background color**: `#0a0a0a`, opacity 100%
3. **Add a Text element** on the left → type: `JFL Results.AI`
   - Font: Arial Black, size 22px, color white
   - Make `.AI` color `#FFD700`
4. **Add Text links** on the right → type each:
   - `HOW IT WORKS` — font Arial, 12px, white, UPPERCASE, link to section anchor
   - `CALCULATOR` — same style
   - `FEATURES` — same style
5. **Add a Button** on the far right → text: `TRY FREE DEMO`
   - Background: `#FFD700`, text: black, font bold, radius 4px
   - Link to: `/book-meeting-with-us` page

---

### Step 2 — Hero Section
1. **Add a Strip** (full width, full height ~100vh)
2. **Background**: solid color `#0a0a0a`
3. Inside the strip, add a **Column** centered:
4. **Add Text** → `AI That Turns Lost Customers Into Sales`
   - Font: Arial, 11px, color `#FFD700`, letter spacing 3px, UPPERCASE
5. **Add Text** (heading) → `BOOK MORE WITH AI`
   - Font: Arial Black, 80px (desktop), white
   - Make `AI` color `#FFD700`
6. **Add Text** → `And INSTANTLY save time and close deals with leads`
   - Font: Arial, 20px, color `#aaaaaa`
7. **Add Button** → `TRY FREE DEMO`
   - Background `#FFD700`, text black, bold, padding 16px 40px
   - Link to: `/book-meeting-with-us`

---

### Step 3 — AI Skyrocket Section
1. **Add a new Strip** below hero
2. **Background**: `#111111`
3. Add a **Text** heading: `AI CAN SKYROCKET YOUR SALES`
   - 40px, bold, white, centered. Make `SKYROCKET` color `#FFD700`
4. **Add a 3-column layout** (use a Columns widget):

   **Column 1:**
   - Title text: `CLOSE NEW LEADS MUCH FASTER` — 14px, `#FFD700`, bold
   - Body text: `Achieve faster, better, and more personal follow-up, that creates more happy customers at a higher conversion rate.` — 15px, `#aaaaaa`
   - Column background: `#1a1a1a`, border top `3px solid #FFD700`, border `1px solid #2a2a2a`, padding 32px 24px

   **Column 2:**
   - Title: `SELL MORE TO YOUR CURRENT CUSTOMERS`
   - Body: `Increase the lifetime value of every single customer, by upselling and cross-selling new products and driving additional purchases.`
   - Same styling as Column 1

   **Column 3:**
   - Title: `TURN OLD LEADS INTO NEW REVENUE`
   - Body: `Close more deals without increasing marketing expenses, and lower the cost of acquiring a new customer.`
   - Same styling

5. **Add Button** below columns: `AI DEMO`
   - Border `2px solid #FFD700`, text `#FFD700`, background transparent
   - On hover: background `#FFD700`, text black
   - Link to: `/book-meeting-with-us`

---

### Step 4 — Revenue Calculator Section
1. **Add a new Strip** — background `#0a0a0a`
2. Add heading text: `CALCULATE YOUR LOST REVENUE` — 38px, white, centered
3. Add subtext: `THESE NUMBERS are based on the results we usually see in the market` — 15px, `#aaaaaa`, centered
4. **Add a Box** (container): background `#1a1a1a`, border `1px solid #2a2a2a`, rounded corners, max-width 700px, centered
5. Inside the box, add **3 input fields** (use Wix Forms app or Input elements):
   - Label: `MONTHLY LEADS`, placeholder: `e.g. 200`
   - Label: `CURRENT CLOSE RATE (%)`, placeholder: `e.g. 10`
   - Label: `AVG DEAL SIZE ($)`, placeholder: `e.g. 5000`
   - Style each: background `#222222`, border `1px solid #2a2a2a`, text white, label color `#FFD700`, 11px, uppercase
6. **Add Button**: `CALCULATE MY LOST REVENUE` — full width, background `#FFD700`, text black

> **Note**: For a working calculator, you'll need Wix Velo (developer mode). Alternatively, embed the HTML calculator from your standalone file using **Add > Embed > HTML iFrame**.

---

### Step 5 — How It Works Section
1. **Add a new Strip** — background `#111111`
2. Add section label: `THE PROCESS` — 11px, `#FFD700`, centered
3. Add heading: `HERE IS HOW IT WORKS...`
   - 38px, white, bold, centered. Make `HOW IT WORKS` color `#FFD700`
4. **Add 3 boxes** side by side (use columns):

   **Box 1 (Step 1):**
   - Add a Circle shape: 50px, background `#FFD700`, text `1` in black bold
   - Title text: `A NEW LEAD COMES IN FROM YOUR CAMPAIGN` — 14px, white, uppercase, centered
   - Box background: `#1a1a1a`, border `1px solid #2a2a2a`, padding 40px 24px, rounded

   **Box 2 (Step 2):**
   - Circle with `2`
   - Title: `THE AI ENSURES EVERY LEAD IS ENGAGED OVER Instagram / Facebook / SMS`

   **Box 3 (Step 3):**
   - Circle with `3`
   - Title: `QUALIFIED LEADS ARE BOOKED IN WITH YOUR TEAM`

5. **Add Button** below: `TRY FREE DEMO` — gold, link to `/book-meeting-with-us`

---

### Step 6 — Never Miss a Lead Section
1. **Add a new Strip** — background `#FFD700`
2. Add heading text: `Your sales team will NEVER miss a lead again`
   - 60px, black, bold, centered
   - Underline `NEVER`
3. **Add Button**: `Talk to JFL`
   - Background: `#000000`, text: white
   - Link to: `/book-meeting-with-us`

---

### Step 7 — Industries Section
1. **Add a new Strip** — background `#0a0a0a`
2. Add intro text: `Industries We Have Seen` — 15px, `#aaaaaa`, centered
3. Add heading: `REMARKABLE SUCCESS In...` — 38px, white. Make `REMARKABLE` gold
4. **Add a Grid or Repeater** with 10 items (5 columns × 2 rows):
   - Each card: background `#1a1a1a`, border `1px solid #2a2a2a`, rounded, padding 24px 16px, centered text
   - Cards: 🚗 AUTOMOTIVE | ✈️ TRAVEL | ☀️ SOLAR | 🏠 ROOFING | 🏗️ SIDING | 🪟 WINDOW REMODELING | 🏥 CLINICS | 🍳 KITCHEN REMODELING | 🪵 FLOORING | ➕ AND MORE
   - Text: 12px, white, bold, uppercase, letter spacing 1.5px
   - On hover: border color `#FFD700`, text color `#FFD700`

---

### Step 8 — Don't Burn Your Leads / Features Checklist
1. **Add a new Strip** — background `#111111`
2. Add intro text: `Don't Burn Your Leads` — 15px, `#aaaaaa`
3. Add heading: `ENSURE YOUR AI COMPANY HAS THE FOLLOWING...` — 34px, white. Make `THE FOLLOWING` gold
4. Add subtext: `Before choosing an AI partner, make sure they tick every box below.` — 15px, `#aaaaaa`
5. **Add 8 checklist boxes** in a 2-column grid. For each:
   - Box background: `#1a1a1a`, border `1px solid #2a2a2a`, rounded, padding 24px
   - Add a **Circle** shape: 28px, background `#FFD700`, text `✓` in black
   - Title text: [see list below] — 13px, white, bold
   - Body text: [see list below] — 14px, `#aaaaaa`

   Checklist items:
   1. **Does the AI Sound Human?** — AI that can text without sounding like a robot.
   2. **Is It a Done-For-You Service?** — Get an expert to create AI for you. Ensuring high conversion rates and setup in under 7 days.
   3. **Do You Pay on Results Only?** — No upfront costs. Run a 100% free test, and only pay on real results.
   4. **Multi-Text Responses** — AI's ability to respond to multiple messages when a lead sends two or more messages in a row.
   5. **In-Convo Scheduling** — The AI's ability to schedule appointments dynamically in the conversation — not with a booking link. Results in higher conversions.
   6. **Stop Sequence** — AI's ability to stop responding when the lead isn't interested anymore.
   7. **Azure Servers** — Custom solutions on robust Azure servers with better uptime and end-to-end encryption. No use of limited no-code automation tools.
   8. **Custom Integrations** — The ability to custom code integrations to any calendar/CRM. Ensuring you don't have to change day-to-day operations.

6. Add text: `Start using AI today` — 15px, `#aaaaaa`, centered
7. **Add Button**: `Run a Free Test` — gold, link to `/book-meeting-with-us`

---

### Step 9 — Footer
1. Click the **Footer** at the bottom of the page
2. **Background**: `#050505`
3. Add **Text**: `JFL Results.AI` — 20px, white bold. Make `.AI` gold
4. Add **Text**: `info@jflresultsai.com  |  +1 224 804 3692` — 14px, `#aaaaaa`
   - Make each clickable (email link / tel link)
5. Add two **Text links**:
   - `Terms and Conditions` → link to `/termsofservice` page
   - `Privacy Policy` → link to `/privacypolicy` page
6. Add **Text**: `© 2026 JFL Results. All Rights Reserved.` — 12px, `#555555`

---

## PAGE 2: Book Meeting (/book-meeting-with-us)

1. In the Pages panel (left sidebar), click **+** to add a new page
2. Name it: `book-meeting-with-us`
3. **Background**: `#111111`
4. Add label text: `TALK TO AN AI EXPERT` — 11px, `#FFD700`, centered, uppercase
5. Add heading: `BOOK A FREE DEMO CALL` — 60px, white bold, centered
6. Add subheading: `Let's show you exactly what AI can do for your business` — 24px, `#FFD700`, centered
7. **Add a Wix Form** (from Add Panel → Contact):
   - Fields: Name, Email, Phone, Message (text area)
   - Submit button text: `BOOK MY FREE DEMO →`
   - Style: background `#1a1a1a`, field backgrounds `#222`, labels gold, button `#FFD700`
   - Connect form to your email notifications in the Wix Forms dashboard
8. Copy the same **footer** from the home page

---

## PAGE 3: Terms of Service (/termsofservice)

1. Add a new page, name it `termsofservice`
2. **Background**: `#0a0a0a`
3. Add a centered content column (max-width 900px)
4. Add heading: `Terms of Service` — 50px, white
5. Add subtext: `Last updated: May, 2026` — white bold
6. Add each section as a heading + paragraph:
   - Use 18px `#FFD700` for section headings
   - Use 15px `#aaaaaa` for body paragraphs
   - Copy all 20 sections from the Terms on your existing GoHighLevel site
7. Copy the same **footer**

---

## PAGE 4: Privacy Policy (/privacypolicy)

1. Add a new page, name it `privacypolicy`
2. Same layout as Terms page
3. Add heading: `Cookies + Privacy` — 50px, white
4. Add all 9 sections from your existing privacy policy
5. `Last Updated: 5/10/2026`
6. Copy the same **footer**

---

## Final Steps

1. **Preview** your site using the Preview button (top right)
2. Click through every button and link to make sure they go to the right pages
3. Go to **Settings → SEO** and add:
   - Page title: `JFLResults.AI - Boost Sales with AI`
   - Description: `Let our AI agents handle your DMs and fill your calendar with booked calls.`
4. Go to **Settings → Favicon** and upload your logo
5. When ready, click **Publish** (top right)

---

## Tips

- Use **Wix's mobile editor** (bottom of the editor) to check how each section looks on phones — you may need to adjust font sizes
- The **Revenue Calculator** requires Wix Velo (developer mode) to make it interactive — or use the Embed HTML option to drop in the working calculator from the standalone HTML file
- To embed your **GoHighLevel booking calendar** on the Book Meeting page, use **Add → Embed → HTML iFrame** and paste your GHL embed code
- You can upload your actual **logo image** via **Add → Image** to replace the text logo
