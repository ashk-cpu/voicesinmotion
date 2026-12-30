# Voices In Motion

**Project maintainer: Ashrith Kasinadhuni**

A website for Voices In Motion, a speech and debate coaching program serving elementary, middle, and high school students. The site is built with Next.js, TypeScript, Tailwind CSS, and Motion.

## Run locally

Use Node.js 20 or newer.

```bash
npm install
npm run dev
```

Then open `http://localhost:3000` in your browser.

Useful project commands:

```bash
npm run build       # Create a production build
npm start           # Run the production build
npm run lint        # Check code style and common issues
npx tsc --noEmit    # Check TypeScript types
```

## Project layout

- `src/app/` contains the application routes, page layout, global styles, and metadata.
- `src/components/` contains reusable page sections, navigation, layout elements, and motion effects.
- `src/content/` stores most of the website's editable copy and structured content.
- `public/` contains images and other static assets.

### Updating site content

Most text, links, dates, and display settings are managed in `src/content/`:

| File | Purpose |
|---|---|
| `site.ts` | Site identity, metadata, navigation, and social links |
| `hero.ts` | Homepage introduction and primary calls to action |
| `why.ts` | Program overview and supporting information |
| `programs.ts` | Workshop and private-coaching descriptions |
| `workshops.ts` | Upcoming sessions and registration links |
| `reviews.ts` | Family and student testimonials |
| `team.ts` | Founder and staff profiles |
| `closing.ts` | Final homepage message and calls to action |
| `footer.ts` | Footer copy, contact details, and navigation |
| `about.ts` | About-page heading and introduction |
| `media.ts` | Media gallery content |
| `flags.ts` | Feature switches, including the media-page setting |
| `types.ts` | TypeScript definitions for the content structures |

Keep testimonials accurate and use only feedback that was actually provided. When updating team profiles, confirm that names, roles, biographies, achievements, and photos are current and approved for publication.

## Common updates

### Add or edit a team profile

Update the `members` collection in `src/content/team.ts`. Each profile includes a unique slug, display name, role, profile tier, biography, and photo path. Optional highlights and photo positioning can also be configured there.

Place profile images in `public/team/` and make sure each `photo` value points to the correct file. The `tier` field determines whether a profile appears in the founder or staff section.

### Add a testimonial

Add an entry to the `reviews` collection in `src/content/reviews.ts`. Use a unique ID and include the reviewer's approved display name. Preserve the review's original wording rather than editing it into a new endorsement.

### Manage media items

Add gallery entries in `src/content/media.ts` and place their image or video files in `public/media/`. Each item defines its media type, source, accessible description, caption, aspect ratio, and category. Set the placeholder flag according to whether the final media asset is available.

### Update workshop information

Edit the session entries in `src/content/workshops.ts`. Update dates and descriptions when confirmed. Add a registration link to `signupUrl` when registration is open; leave it `null` when a link is not yet available.

### Enable or disable the media page

Change `showMedia` in `src/content/flags.ts`. Set it to `true` to make the media route available, or `false` to keep it disabled.

## Design and motion

Global design tokens are defined in the theme section of `src/app/globals.css`. Shared animation utilities are in `src/components/motion/`; reusable visual elements are in `src/components/ui/`.

The motion components include reduced-motion handling. Preserve those accessibility considerations when changing or adding animations, and check the experience with the operating system's reduced-motion preference enabled.

## Deployment

See `DEPLOY.md` for deployment guidance, including the Vercel setup and domain configuration notes. Review the current hosting and domain settings before publishing changes.

---

Maintained by **Ashrith Kasinadhuni**.
