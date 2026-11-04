<div align="right"><img src="https://img.shields.io/badge/production-live-brightgreen"></div>

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.js`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Blog Cover Images

Every post in `content/blog/` has a cover at `public/blog/<slug>.png`, set by `cover` in the post's `metadata`. Until the file exists, the site shows a branded placeholder and uses the default share image.

- **Size:** 16:9 landscape (1920×1080, or 1672×941 like the existing covers). The site displays covers at 16:9, so any other ratio gets cropped.
- **How to generate:** paste the **master style prompt**, then the **per-post prompt** below it. If the tool accepts a reference image (ChatGPT, Ideogram, or Midjourney with `--sref`), also attach `public/blog/cgtmse-loan-scheme-2026.png` as a style reference. That does the most for consistency.
- **Before uploading:** check that every word in the image is spelled correctly. If a label comes out garbled, remove it from the prompt and regenerate.

### Master style prompt (use for every cover)

```
Blog cover illustration for AarambhGrow, an Indian startup and MSME funding consultancy.

FORMAT: 16:9 landscape, 1920x1080.

STYLE: Clean, modern flat-vector editorial illustration with soft gradients and gentle shading. Airy, premium, lots of empty space. Not photorealistic, not a 3D render, not cartoonish.

BACKGROUND: Warm off-white cream (#FAF7F2). Faint pale-grey city skyline along the horizon, a large soft peach-orange circle (like a sun) behind the main object, a few soft clouds, a light ground plane.

COLOURS: Deep navy #03254C (main), bright orange #F26522 (accent), forest green #157327 (trees, small accents), warm gold for coins, light greys. No other strong colours.

LAYOUT: Left half holds the headline, left-aligned and vertically centred. Right half holds the illustration. Keep a 6% empty margin on every edge.

TYPOGRAPHY: Headline in a heavy, high-contrast serif (like Playfair Display Black or DM Serif Display) in navy. The key number or year in the same serif in orange. Subtitle in a lighter serif, smaller, navy. Under the text, a thin short divider line in three segments: orange, light grey, green.

PEOPLE: Indian professionals in flat-vector style, simple features, navy business or smart-casual clothes.

RECURRING PROPS: Gold coins with the ₹ symbol, white documents with grey text lines and a navy check-mark seal, rounded green trees, an orange upward arrow.

RULES: Spell all text exactly as given and add no other words. No government emblems, Ashoka lion, national flag, or bank or scheme logos. No watermarks, no real people.
```

AarambhGrow is a private consultancy, so covers must never use the national emblem or official scheme or bank logos. The law restricts private use of the emblem, and it can make the site look like a government body.

### Per-post prompt template

```
HEADLINE TEXT (exactly this, nothing else):
Line 1 (very large): <short topic, 1–3 words>
Line 2 (very large): <rest of title> <number or year in orange>
Line 3 (subtitle): <5–7 word promise>

SCENE (right half): <1 person> + <1 main object for the topic> + <1–2 supporting props from the recurring list>, soft sun circle behind the main object, skyline and trees at the horizon.

MOOD: <one line>
```

Keep the words in the image few and short. The more words a prompt asks for, the more spelling mistakes the image comes back with.

### Example: `startup-india-seed-fund-scheme-status-2026`

```
HEADLINE TEXT (exactly this, nothing else):
Line 1 (very large): Startup India
Line 2 (very large): Seed Fund 2026  ← "2026" in orange
Line 3 (subtitle): Is It Still Open? Status & Alternatives

SCENE (right half):
A young Indian woman founder in a navy blazer, holding a laptop, stands where a path splits into three. Next to her, a navy signpost has three orange arrows pointing right, labelled "GRANTS", "LOANS", "INVESTORS".
Behind her stands a large desk-calendar page reading "31 MAY", with the date circled in orange and a small navy tag reading "CLOSED".
In the foreground, a terracotta pot with a fresh green seedling, with a small stack of gold ₹ coins at its base (the "seed fund" symbol).
A soft peach sun circle sits behind the calendar. A pale skyline, green trees and a small modern office building are at the far right.

MOOD: Calm, practical and forward-looking, not alarming. The "CLOSED" tag stays small. The three paths forward are the focus.
```

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
