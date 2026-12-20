# hridya.tech

This is the code behind [hridya.tech](https://www.hridya.tech), my personal site and project write-ups.

It's built with Next.js, Tailwind and Three.js. Project write-ups and the About page are plain Markdown under `content/`. The WebGL effects on the home page all share one canvas (`src/components/portfolio/gl`), and the Blender scenes for the rendered assets are in `art/`.

## Running it locally

```sh
npm install
npm run dev
```

Open `http://localhost:3000`. No env vars needed.

## Licence

The code is under the [MIT licence](LICENSE). The write-ups and images aren't.
