# davebeer.com

Dave Beer's personal website, built with [Astro](https://astro.build).

## Structure

- `src/pages/posts/` — blog posts, one Markdown file each
- `src/pages/` — standalone pages (`index`, `gps`, `fire-preparedness`, etc.)
- `src/layouts/` — page and post layouts
- `src/components/` — shared components
- `public/` — static assets, served as-is

## Commands

| Command           | Action                                      |
| :---------------- | :------------------------------------------ |
| `npm install`     | Install dependencies                        |
| `npm run dev`     | Start the dev server at `localhost:4321`    |
| `npm run build`   | Build the production site to `./dist/`      |
| `npm run preview` | Preview the production build locally        |
