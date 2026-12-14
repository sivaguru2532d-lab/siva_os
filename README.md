# SIVA.OS 🖥️

**A portfolio you can take apart.** Move the pointer over a project card, watch the page respond, then follow the effect back to the component that draws it.

[Explore the source](siva-web/src) · [Run locally](#run-locally) · [Play Neon Arena](https://neon-arena-1.vercel.app/)

## The interface tour

| Stop | What to try |
| --- | --- |
| 01 · Home | Move the cursor across the animated background, then use the navigation to jump to a section. |
| 02 · Skills | Browse the tools and languages Sivaguru is learning and using. |
| 03 · Projects | Compare the featured work with the rest of the collection. Each card lists its technologies. |
| 04 · Certificates | Look for new credentials here as Sivaguru adds them. |
| 05 · Contact | Find Sivaguru’s profiles and ways to get in touch. |

## Behind the scenes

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
