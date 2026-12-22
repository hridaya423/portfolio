# hridya.tech

This is the code behind [hridya.tech](https://www.hridya.tech), my personal site. It has my projects and their write-ups, where I've worked, the hackathons I've been to and a bit about me.

![The home page: "I follow an idea until it works." above an aluminium tray with Work, Events and About tabs](.github/assets/hero.webp)

It's built with Next.js, Tailwind and Three.js. The tray on the home page is a Blender render, and its paper tabs are real links.

![The events section, with the word "Sonar" spelled out in clouds](.github/assets/events.webp)

The clouds in the events section are drawn live in WebGL and drift when you move the cursor through them. All the WebGL effects on the home page share one renderer, which moves to whichever effect matters most on screen. The others hold their last frame, so the page doesn't run them all at once.

## Where things are

- `content/`: the project write-ups and the About page, in plain Markdown
- `src/data/`: the events, certifications and work history
- `src/components/portfolio/`: the page sections and their effects
- `src/components/portfolio/gl/`: the shared WebGL renderer and its quality settings for slower devices
- `art/`: the Blender scenes and the scripts that export them

## Running it locally

```sh
npm install
npm run dev
```

Open `http://localhost:3000`. No env vars needed.

## Licence

The code is under the [MIT licence](LICENSE). The write-ups and images aren't.
