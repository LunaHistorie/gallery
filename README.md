# Luna Historie Gallery

A minimal Hugo gallery template styled with Tailwind CSS v4. Images are automatically
resized and compressed to fit within **1920x1080** (1080p) WebP by Hugo's built-in
image pipeline - no external tools needed.

## Requirements

- Hugo (extended) v0.146+
- Node.js 18+

## Development

Run these in two separate terminals:

```sh
npm run css:watch   # rebuilds Tailwind CSS on change
npm run dev         # hugo server at http://localhost:1313
```

## Build

```sh
npm run build       # builds CSS, then the site into public/
```

## Adding an image

1. Drop your image into `assets/gallery/<YYYY_MM_DD>/`.
2. Create a post:

   ```sh
   hugo new gallery/my-image-name.md
   ```

3. Edit `content/gallery/my-image-name.md`:

   ```yaml
   ---
   title: "My Image Title"
   date: 2026-08-23
   image: "assets/gallery/2026_08_23/your-image.png"
   categories:
     - Poster
   tags:
     - Digital Art
     - Indonesia
   ---
   ```

4. Set `draft: false` (or remove the line) to publish it.

Images embedded in the post body via markdown (`![alt](...)`) are also automatically
compressed to fit within 1920x1080 WebP. If the file path contains spaces, wrap the
destination in angle brackets:

```md
![Alt text](<assets/gallery/2026_08_23/my poster.png>)
```

## Pages

| Route | Layout | Notes |
|---|---|---|
| `/` | `layouts/home.html` | Masonry grid of all images, paginated 36/page |
| `/gallery/<slug>/` | `layouts/page.html` | Single image + description + related images |
| `/categories/`, `/tags/` | `layouts/taxonomy.html` | Lists every term with count |
| `/categories/x/`, `/tags/x/` | `layouts/term.html` | Grid for that term |
| `/archive/` | `layouts/archive.html` | Grouped by year and month |
| `/about/` | `layouts/about.html` | Edit `content/about.md` |

The footer lists all tags and archive years.

## Customizing

- **Images per page:** `[pagination] pagerSize` in `hugo.toml`
- **Image size/compression:** specs in `layouts/_partials/gallery-image.html`
- **Colors/spacing:** Tailwind utility classes in `layouts/*.html`
- **Site title/description/footer text:** `hugo.toml` and `[params]`
