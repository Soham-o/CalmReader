# CalmReader

A quiet reading page for the browser. Bring an article, and it helps you understand it: no feeds, streaks or notifications.

![An article open in CalmReader](docs/screenshots/reading.png)

## Features

- **Bring your own text:** paste it, upload a `.txt` or `.md` file, or import a link
- **Deep Focus:** dims the paragraphs around the one you're reading
- **Socratic Margin:** tap a paragraph for a question that makes you think, not a summary
- **Inline definitions:** about 50 academic terms expand in place when tapped
- **Pause Points:** every six paragraphs, it asks what you remember
- **Wisdom Ledger and Reflection Archive:** search what you wrote this session, or in past ones

| Import | Inline definition |
| :---: | :---: |
| ![Import screen](docs/screenshots/import.png) | ![A definition expanded inside a paragraph](docs/screenshots/definition.png) |

## Run it

Needs Node.js 18 or newer.

```bash
git clone https://github.com/Soham-o/CalmReader.git
cd CalmReader
npm install
npm run dev
```

`npm run build` writes a static site to `dist/`.

## Privacy

There is no backend, account or tracking. Reflections stay in your browser's `localStorage`. Two things use the network:

- **Link import** sends the URL you enter to [Jina Reader](https://r.jina.ai/), which fetches the page.
- **Fonts** load from Google Fonts.

## Structure

| Path | Role |
| :--- | :--- |
| `src/CalmReader.jsx` | Top-level state and layout |
| `src/components/` | Import screen, reading view, ledger and archive |
| `src/hooks/` | Document loading, focus tracking and saved insights |
| `src/lib/` | Text parsing, definitions, questions and storage |

Built with React and Vite, with no state-management or UI library.

## Limitations and next steps

- The archive keeps the 200 most recent reflections, in one browser.
- There are no automated tests yet.
- Planned: export to Markdown, dark mode, offline support, and your own definitions.

## License

[MIT](LICENSE)
