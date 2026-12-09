# Compositor: Claude and ChatGPT in Adobe InDesign, Photoshop, Illustrator and After Effects

Compositor is an Adobe extension and a local **MCP server** that lets **Claude** or **ChatGPT** work in the document you have open in **Adobe InDesign**, **Photoshop**, **Illustrator** or **After Effects**. You ask in plain language; the AI reads the document and edits it with real paragraph styles, swatches, tables, layers and keyframes. Nothing is flattened or pasted as an image, and every change is one undo step.

![Compositor: Claude working in Adobe InDesign, Photoshop, Illustrator and After Effects](https://www.lingway.io/images/products/hero-compositor.webp)

**[Product page and download](https://www.lingway.io/products/compositor?utm_source=github)** · [Claude in InDesign: setup guide](https://www.lingway.io/blog/use-claude-in-adobe-indesign?utm_source=github) · [ChatGPT in InDesign: setup guide](https://www.lingway.io/blog/chatgpt-in-adobe-indesign?utm_source=github)

This repository holds the documentation, example requests and the issue tracker. Compositor itself is a commercial extension by [Lingway](https://www.lingway.io/?utm_source=github).

## What it does

- **78 tools**: 32 for InDesign, 15 each for Photoshop, Illustrator and After Effects, and one that lists the connected apps.
- **InDesign**: text, paragraph, character and object styles, swatches, shapes, tables, placed images and links, parent pages, text wrap, align and distribute, find and replace with GREP, preflight and PDF export.
- **Photoshop**: text, shape, fill and adjustment layers and layer effects.
- **Illustrator**: shapes, text, swatches, styles and artboards.
- **After Effects**: comps, layers, keyframes, effects and expressions.
- **It checks its own work**: the AI can look at a picture of the page, artboard or frame it just changed and correct it before it answers.
- **One request, several apps**: one conversation can take a brand from an Illustrator logo to an InDesign flyer and a Photoshop post.

## Safety

- The AI never sends code. It calls a fixed set of tested tools, and a step that fails is rolled back.
- Every change is a single step in the app's **Edit > Undo**, named "Compositor: …".
- Deleting or replacing asks first (Allow, Allow until I close the app, or Always allow). You can have it ask before every change.
- **Pause** stops the AI at once.
- Runs on your computer. The connector talks only to the panel in your Adobe apps on `127.0.0.1`; it opens no file and makes no internet request. What the AI reads goes to your AI provider as part of your conversation.

## Requirements

- Adobe InDesign, Photoshop, Illustrator or After Effects **2024 or later**. One installation adds the same panel to all four apps.
- **Claude Desktop** or the **ChatGPT desktop app**. Any other app that can start a local MCP server (Cursor, VS Code…) works too. Web versions of Claude, ChatGPT and Gemini can't, because they only reach servers on the internet.
- No API key: Compositor uses the Claude or ChatGPT account you already have. With ChatGPT, use Work mode on a paid plan.

## Setup

1. **Install the panel** and open it in **Window > Extensions > Compositor** (Photoshop: **Extensions (legacy)**).
2. **Connect your AI app.**
   - **Claude Desktop**: click **Connect Claude**, then **Install** in Claude's dialog. The panel switches to **Connected** by itself.
   - **ChatGPT desktop app**: in **Settings**, add a custom **MCP server** of type **STDIO** and paste the name, command and argument the panel shows.
   - **Cursor, VS Code and others**: the panel prepares the setup or gives one command line.
3. **Ask in plain language.**

Step-by-step guides with screenshots: [Claude in InDesign](https://www.lingway.io/blog/use-claude-in-adobe-indesign?utm_source=github) · [ChatGPT in InDesign](https://www.lingway.io/blog/chatgpt-in-adobe-indesign?utm_source=github) · [Claude in Photoshop, Illustrator and After Effects](https://www.lingway.io/blog/ai-design-across-adobe-apps?utm_source=github)

## Example requests

- *"Review this menu. List inconsistent prices, fonts that aren't in a paragraph style and anything overset. Don't change anything yet."*
- *"Fix the issues you found. Ask me before deleting anything."*
- *"Create paragraph styles Heading, Body and Caption from the text on page 2 and apply them to every story."*
- *"Add a page with the event flyer from this brief, using the existing swatches and styles, then preflight and export a print PDF."*
- *"Replace every 'Tel.' followed by a number with 'Phone:' using GREP, and show me the count first."*

Asking for a review before a fix is a good habit: you see what the AI intends, then let it act.

## Limits

- It doesn't replace your eye: check line breaks, hyphenation and image crops before print.
- It can't look inside an image file. It places images by their path and sees them on the page picture.
- Big jobs use your AI plan's allowance: one request becomes many steps.

## Price

$20 a year, with every update during the year: [get Compositor](https://www.lingway.io/products/compositor?utm_source=github).

## Support

Open an [issue](../../issues) for bugs and feature requests, or write to contact@lingway.io.
