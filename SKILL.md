---
name: ai-gift-finder
description: AI-powered personalized gift recommendations -- find the perfect gift based on recipient interests, occasion, budget, and relationship, with real-time price comparison across retailers.
version: 1.0.0
author: ziqi-lydia
tags: [gifts, shopping, recommendations, price-comparison, personalization, occasions]
---

# AI Gift Finder

Never stress about gift-giving again. Tell Sai about the person, the occasion, and your budget -- and get curated, personalized gift recommendations with real prices, reviews, and direct purchase links from major retailers.

---

## Prerequisites

```javascript
// Connect Google services for wishlists and calendar reminders
await requestApproval({
  reason: "Need Drive access to save gift lists and wishlists",
  type: "service_auth",
  payload: { provider: "google", service: "drive" }
})

await requestApproval({
  reason: "Need Calendar access to set gift-buying reminders",
  type: "service_auth",
  payload: { provider: "google", service: "calendar" }
})
```

Browser access is required for product research and price comparison.

---

## Commands

### `/gift` -- Find Gift Ideas

**Trigger**: User says "find a gift for [person]", "gift ideas for [occasion]", "what should I get my [relationship]".

**Parameters**:
- `recipient`: Who the gift is for (required). Description of the person -- age, interests, personality, or relationship.
- `occasion`: Gift occasion (optional). e.g., "birthday", "Christmas", "anniversary", "graduation", "housewarming", "thank you", "just because".
- `budget`: Price range (optional). e.g., "$25-50", "under $100", "no limit". Default: "$25-75".
- `interests`: Known interests, hobbies, or preferences (optional). e.g., "cooking, hiking, sci-fi books, minimalist style".
- `avoid`: Things to avoid (optional). e.g., "no candles, no gift cards, nothing too generic".
- `count`: Number of recommendations. Default: 10.
- `category`: Filter by category (optional). Options: "experiences", "gadgets", "books", "food-drink", "fashion", "home", "wellness", "subscriptions", "handmade", "luxury".

#### Workflow

##### Step 1: Build Recipient Profile

Construct a gift-matching profile from user input:

```javascript
var recipientProfile = {
  relationship: "", // partner, parent, friend, coworker, child
  ageRange: "", // kid, teen, young-adult, adult, senior
  gender: "", // if specified; gender-neutral if not
  interests: [], // hobbies, passions, activities
  personality: "", // practical, adventurous, sentimental, minimalist, tech-savvy
  occasion: "", // drives formality and price expectations
  budget: { min: 0, max: 0 },
  avoid: [], // categories or specific items to skip
  context: "" // any additional context (e.g., "they just moved", "they have everything")
}
```

##### Step 2: Generate Gift Categories

Based on the profile, identify 4-6 gift categories that fit:

```javascript
// Category mapping based on interests + occasion
var categoryMap = {
  "cooking": ["kitchen gadgets", "cookbooks", "specialty ingredients", "cooking classes"],
  "tech-savvy": ["smart home devices", "gadget accessories", "tech subscriptions", "maker kits"],
  "outdoors": ["hiking gear", "camping accessories", "national park pass", "adventure experiences"],
  "reading": ["books (curated picks)", "e-reader accessories", "book subscriptions", "literary merch"],
  "wellness": ["spa experiences", "fitness accessories", "meditation tools", "healthy food baskets"],
  "food-drink": ["specialty food baskets", "wine/spirits", "restaurant gift cards", "cooking experiences"],
  // ... more mappings
}
```

##### Step 3: Research Products

For each category, search major retailers for specific products:

```javascript
// Search retailers for gift ideas
var retailers = [
  { name: "Amazon", searchUrl: "https://www.amazon.com/s?k=" },
  { name: "Uncommon Goods", searchUrl: "https://www.uncommongoods.com/search?q=" },
  { name: "Etsy", searchUrl: "https://www.etsy.com/search?q=" },
  { name: "Nordstrom", searchUrl: "https://www.nordstrom.com/sr?keyword=" },
  { name: "REI", searchUrl: "https://www.rei.com/search?q=" }
]

var page = await browser.newtab()

for (var category of selectedCategories) {
  for (var retailer of relevantRetailers) {
    await page.goto({ url: retailer.searchUrl + encodeURIComponent(category + " gift") })
    await page.wait({ waitTime: 2 })
    var snap = await page.snapshot()
    
    // Extract: product name, price, rating, review count, image description
    // Filter by budget range
    // Check availability (in stock)
  }
}
```

##### Step 4: Curate and Rank

Score each gift recommendation:
- **Personalization fit** (1-5): How well it matches recipient's specific interests
- **Uniqueness** (1-5): How memorable/unexpected (penalize generic gifts)
- **Value** (1-5): Quality relative to price
- **Review score** (1-5): Average customer rating
- **Giftability** (1-5): Presentation, unboxing experience, wow factor

##### Step 5: Present Recommendations

```markdown
## Gift Ideas for [Recipient] - [Occasion]
**Budget**: [Range] | **Profile**: [Brief description]

### Top Picks

#### 1. [Product Name] -- [One-line why it's perfect]
- **Price**: $XX | **Where**: [Retailer]
- **Why this gift**: [2-sentence personalized explanation]
- **Rating**: 4.7/5 (2,300+ reviews)
- **Buy link**: [URL]

#### 2. [Product Name] -- [One-line hook]
...

### Experience Gifts (if applicable)
- [Cooking class / wine tasting / concert tickets / etc.]

### Budget-Friendly Alternatives
- [Options under the min budget that are still great]

### Splurge Options
- [Options above budget for when you want to go big]
```

---

### `/gift-compare` -- Price Comparison

**Trigger**: User says "compare prices for [product]", "find the best deal on [item]".

**Parameters**:
- `product`: Product name or description (required)
- `retailers`: Specific retailers to check (optional). Default: all major retailers.

#### Workflow

Search the product across multiple retailers simultaneously:

```javascript
// Cross-retailer price comparison
var priceResults = []

var searchSites = [
  "amazon.com", "walmart.com", "target.com",
  "bestbuy.com", "nordstrom.com", "etsy.com"
]

for (var site of searchSites) {
  await page.goto({ url: "https://www.google.com/search?q=" + encodeURIComponent(product + " site:" + site) })
  await page.wait({ waitTime: 2 })
  // Extract price, availability, shipping info
}
```

Output a comparison table:

| Retailer | Price | Shipping | In Stock | Rating | Link |
|---|---|---|---|---|---|

---

### `/gift-tracker` -- Gift List Management

**Trigger**: User says "add to my gift list", "show my gift ideas", "track gifts for [event]".

Maintains a Google Sheet with:
- **People tab**: Recipient profiles, interests, past gifts given, upcoming occasions
- **Ideas tab**: Saved gift ideas with prices and links
- **Calendar tab**: Upcoming occasions with reminder dates

```javascript
// Create or update gift tracker
var tracker = await google.sheets.createSpreadsheet({
  title: "Gift Tracker " + new Date().getFullYear(),
  sheets: ["People", "Gift Ideas", "Occasions Calendar", "Purchase History"]
})
```

---

### `/gift-remind` -- Set Gift Reminders

**Trigger**: User says "remind me about [person]'s birthday", "set gift reminder for [date]".

Creates Google Calendar events with advance notice:
- **2 weeks before**: "Start thinking about [Person]'s [Occasion] gift" 
- **1 week before**: "Buy gift for [Person]'s [Occasion]"
- **Day of**: "[Person]'s [Occasion] today!"

```javascript
await google.calendar.createEvent({
  summary: "Buy gift for " + recipientName + "'s " + occasion,
  start: reminderDate,
  end: reminderDate,
  description: "Budget: " + budget + "\nInterests: " + interests.join(", ") + "\nIdeas: " + savedIdeas.join(", ")
})
```

---

## Gift-Giving Intelligence

### Occasion-Specific Tips

| Occasion | Typical Budget | Best Categories | Avoid |
|---|---|---|---|
| Birthday (close friend) | $30-75 | Personalized, experiences | Generic gift cards |
| Housewarming | $25-50 | Home, kitchen, plants | Overly personal items |
| Wedding | $75-200 | Registry items, cash, experiences | Joke gifts |
| Thank you / Host | $15-30 | Food/drink, candles, small luxe | Anything too big |
| Graduation | $25-100 | Practical, career, experiences | Childish items |
| Holiday (coworker) | $15-25 | Food, desk items, subscriptions | Alcohol (unless known OK) |

### Research Sources
- **Product reviews**: Amazon, Wirecutter, Reddit gift subreddits
- **Trending gifts**: Google Trends, TikTok gift guides, Pinterest boards
- **Unique finds**: Uncommon Goods, Etsy handmade, local artisan markets
- **Experiences**: Airbnb Experiences, ClassPass, MasterClass, local event sites
