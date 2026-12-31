[Lee esta página en español](README.md)

# Whiteboard Bridge

A whiteboard in a web page. You draw on it and copy your notes and shapes to Microsoft Whiteboard.

**[Open Whiteboard Bridge](https://svn11x.github.io/whiteboard_bridge/)**

![A Whiteboard Bridge board, in Spanish, with a process diagram: start, define task, a decision and its two paths.](docs/images/capture-board.en.svg)

## The idea in one minute

You are preparing the ideas for a meeting. You want them to end up in Microsoft Whiteboard as objects that your team can move and correct, not as a picture.

With Bridge:

1. **✏️ Draw.** Add notes, texts and shapes, or start from one of the 12 templates.
2. **📋 Copy.** Pick the objects and copy them with the mode **Microsoft Whiteboard · editable**.
3. **📌 Paste.** In Microsoft Whiteboard, paste and keep editing.
4. **💾 Save.** Download a backup of your board.

It asks for no account and your boards stay in your browser.

**Limits:** notes, text and seven basic shapes are copied. Ink, images and the lines that join shapes stay in Bridge. Pasting was checked by hand on 2026-10-16, not on every browser.

## Words you will find

| Word | What it means |
| --- | --- |
| Clipboard | The place where what you copy stays before you paste it. |
| Template | A ready made board that you fill in. |
| Backup | A file with your board, so you do not lose it. |
| AI agent | An assistant that takes instructions and prepares a result. |

## Quick start

To use it, just [open the page](https://svn11x.github.io/whiteboard_bridge/). To try changes on your computer you need [Git](https://git-scm.com/downloads) and [Node.js](https://nodejs.org/) 22.12 or later, the program that runs the project. Type this in a terminal, the window where you give orders with text:

```powershell
git clone https://github.com/SVN11X/whiteboard_bridge
cd whiteboard_bridge
npm ci
npm run dev
```

The terminal shows an address. Open `http://127.0.0.1:5173/whiteboard_bridge/` and an empty board appears. The page is in Spanish.

## One step further: what happens inside

![You draw on the page, copy the objects and paste them by hand in Microsoft Whiteboard.](docs/images/copy-flow.en.svg)

When you copy, Bridge leaves in the clipboard a description of each object. Microsoft Whiteboard reads it when you paste by hand. The page does not enter your Microsoft account.

The board saves itself in the browser and does not sync with other computers. If you delete the browser data, it is lost. The backup is a `.wbridge` file, which you can open again.

You can also create a board with an AI agent in Microsoft 365 Copilot. The page gives its instructions, and the result is imported into Bridge.

## Go deeper

The documents are in Spanish.

| If you want to | Read |
| --- | --- |
| See every function, shortcut and format | [Reference](docs/reference.md) |
| Know what can fail | [Limitations](docs/LIMITATIONS.md) |
| Create the AI agent | [AI agent](docs/AGENTE_IA.md) |
| Know how copying to Microsoft works | [Clipboard](docs/WHITEBOARD_CLIPBOARD.md) |
| Understand the code | [Architecture](docs/ARCHITECTURE.md) |

## Contributing

Propose a change with a pull request on GitHub. Run `npm run check` before that.

## License

The code uses the [MIT](LICENSE) license, which allows using and changing it. The third party libraries keep [their own](licenses/README.md).
