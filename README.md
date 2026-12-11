# Shopify Core Web Vitals Fixes

Causes and fixes for slow LCP, INP and CLS on Shopify stores. Written in plain English for store owners and developers.

If your store feels slow or Google flags it, this guide shows what usually causes it and where to look first.

## The three metrics

| Metric | What it means | Good |
|---|---|---|
| LCP | How fast the main content appears | 2.5 s or less |
| INP | How fast the page reacts to taps and clicks | 200 ms or less |
| CLS | How much the page jumps while loading | 0.1 or less |

## LCP: slow main content

**Common causes**
- Large hero image or banner
- Hero image set to lazy load
- Render-blocking code in `theme.liquid`
- Too many apps loading scripts in the head
- Slow font loading

**Fixes to try**
- Resize and compress the hero image
- Do not lazy load the first image on the page
- Give the hero image high priority:

```liquid
{{ section.settings.image | image_url: width: 1600 | image_tag: loading: 'eager', fetchpriority: 'high' }}
```

- Add `defer` to scripts that do not need to run first:

```html
<script src="your-script.js" defer></script>
```

## INP: slow response to taps

**Common causes**
- Heavy JavaScript from apps
- Chat widgets, popups and trackers
- Large theme scripts that run on every page
- Old code
