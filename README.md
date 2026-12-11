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
{{ section.settings.image | image_url: width: 1600 | image_tag:
  loading: 'eager',
  fetchpriority: 'high',
  widths: '800, 1200, 1600',
  sizes: '100vw' }}
```

Use `fetchpriority: 'high'` only on the main image at the top of the page, and only on one image per page. Never use it together with lazy loading.

- Add `defer` to scripts that do not need to run first:

```html
<script src="your-script.js" defer></script>
```

Test after this change. Some scripts need to run early.

## INP: slow response to taps

**Common causes**
- Heavy JavaScript from apps
- Chat widgets, popups and trackers
- Large theme scripts that run on every page
- Old code left behind by uninstalled apps

**Fixes to try**
- Remove apps you no longer use
- Delete leftover app code from theme files
- Delay non-urgent scripts, such as chat widgets
- Test one change at a time

## CLS: page jumping

**Common causes**
- Images without width and height
- Banners or popups that push content down
- App widgets that load late
- Fonts that swap and change the layout

**Fixes to try**
- Use `image_tag`. It adds width and height for you:

```liquid
{{ image | image_url: width: 800 | image_tag }}
```

- Reserve space for banners and widgets
- Load fonts with `font-display: swap`. `font_face` outputs CSS, so place it inside `<style>` tags:

```liquid
<style>
  {{ settings.type_body_font | font_face: font_display: 'swap' }}
</style>
```

Many themes already load fonts this way. Check your theme first, and only add `font_display: 'swap'` to the existing line.

## How to test

1. Run PageSpeed Insights on your key pages.
2. Write down LCP, INP and CLS before you change anything.
3. Make one fix.
4. Test again and compare.

Lab scores and real user data can differ. Check both.

## Safe workflow

Never edit your live theme first.

1. Duplicate the live theme.
2. Make changes on the copy.
3. Test before and after.
4. Publish only after the store owner approves.

Theme code differs from store to store. Shopify can change how filters and themes work. Check each snippet against your own theme and the Shopify developer docs before you use it.

## Want a speed audit?

I fix slow Shopify stores on a theme copy, so your live store stays safe.

Message me on Upwork with your store link:
https://www.upwork.com/freelancers/~0146d6116bf5ce755f
