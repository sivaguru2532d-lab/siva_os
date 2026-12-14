# SIVA.OS 🖥️

**Sivaguru M’s portfolio boots like an operating system.** Start at the desktop, jump to the Lab or press `~` to open the built-in terminal.

[**Launch SIVA.OS ↗**](https://sivaos.vercel.app/) · [Explore the source](siva-web/src) · [Run locally](#run-locally)

## The live interface tour

| Section | What to try |
| --- | --- |
| 00 · Root | Open **Map** for a constellation view or use **CLI** to bring up the terminal. |
| 01 · Identity | Read how Sivaguru approaches programming, interfaces and AI-assisted development. |
| 02 · Lab | Filter the projects by Games or Systems and select **Inspect Specs** on a project. |
| 03 · Stack | Switch between languages, tools and focus domains to explore the toolkit. |
| 04 · Archive | Browse the portfolio archive. |
| 05 · Signal | Find ways to get in touch. |

## Controls

Scroll through the sections or choose a numbered destination. Use **Volume** to adjust sound and **YT Station** to pick a music or learning stream.

## Behind the scenes

The live site has an operating-system interface. The source checked into this repository is a separate portfolio version with a scrolling layout, animated background and custom cursor.

The app lives in [`siva-web/`](siva-web). React and TypeScript assemble the sections, Tailwind CSS styles the glass panels, and Framer Motion handles animation. Vite runs the local server and builds the site.

| To change | Start here |
| --- | --- |
| Page order | [App.tsx](siva-web/src/App.tsx) |
| Cursor, background and scroll effects | [UI components](siva-web/src/components/ui) |
| Project cards and other page sections | [Section components](siva-web/src/components/sections) |
| Portfolio content | [Data files](siva-web/src/data) |

## Run locally

With Node.js and npm installed, start at the repository root.

```sh
cd siva-web
npm install
npm run dev
```

Open the local URL Vite prints. To check a production build, run `npm run build` followed by `npm run preview` in the same directory. The output is in `siva-web/dist/`.

## Featured project

[**Neon Arena**](https://neon-arena-1.vercel.app/) drops you into a shrinking arena with seven bots. [Browse the game repository](https://github.com/sivaguru2532d-lab/neon-arena).

## About the developer

Sivaguru M is a B.Tech Information Technology student interested in web development, AI-assisted development, UI design, Linux and creative technology.

**Build → Break → Learn → Create**

[GitHub](https://github.com/sivaguru2532d-lab) · [LinkedIn](https://www.linkedin.com/in/sivaguru-m-b84175370) · [Personal portfolio](https://sivaguru-portfolio-two.vercel.app/)
