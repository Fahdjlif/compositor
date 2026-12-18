# Compositor: a Claude connector and MCP server for Adobe InDesign, Photoshop, Illustrator and After Effects

Compositor is an Adobe extension and a local **MCP server** (a **Claude connector** for desktop Adobe apps) that lets **Claude** or **ChatGPT** work in the document you have open in **Adobe InDesign**, **Photoshop**, **Illustrator** or **After Effects**. You ask in plain language; the AI reads the document and edits it with real paragraph styles, swatches, tables, layers and keyframes. Nothing is flattened or pasted as an image, and every change is one undo step.

![Compositor: Claude working in Adobe InDesign, Photoshop, Illustrator and After Effects](https://www.lingway.io/images/products/hero-compositor.webp)

**[Get it on Adobe Exchange](https://exchange.adobe.com/apps/cc/206346/compositor)** · [Product page](https://www.lingway.io/products/compositor?utm_source=github) · [Claude in InDesign: setup guide](https://www.lingway.io/blog/use-claude-in-adobe-indesign?utm_source=github) · [ChatGPT in InDesign: setup guide](https://www.lingway.io/blog/chatgpt-in-adobe-indesign?utm_source=github)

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

1. **Install the panel**: get it on [Adobe Exchange](https://exchange.adobe.com/apps/cc/206346/compositor) and Creative Cloud installs it. Open it in **Window > Extensions > Compositor** (Photoshop: **Extensions (legacy)**).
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

## Compositor, Adobe's Claude connector or Sidekick?

Three tools bring Claude to Adobe InDesign, and they do different jobs. We make Compositor, so check the other two on their own pages too.

| | Compositor | Adobe for creativity | Sidekick for InDesign |
| --- | --- | --- | --- |
| Made by | Lingway | Adobe | East Pole |
| Works on | The documents open in your desktop apps | Adobe's own tools, run from the Claude chat | The document open in desktop InDesign |
| Adobe apps | InDesign, Photoshop, Illustrator, After Effects | Tools from Photoshop, Illustrator, Firefly, Express, Premiere, Lightroom, InDesign and Stock | InDesign |
| AI apps | Claude Desktop, ChatGPT desktop app, Cursor, VS Code, other MCP apps | Claude | Claude, ChatGPT, Cursor and other MCP apps |
| Price | $20 a year | A Claude account; an Adobe sign-in adds tools and higher limits | Free for 30 days, then $9.95 a month |

**Adobe for creativity** is Adobe's own connector: use it to generate and edit assets from a chat. **Compositor and Sidekick** connect Claude to the desktop app instead, so the AI works in the layout you already have open, with your paragraph styles and swatches. Sidekick covers InDesign alone, billed monthly. Compositor also works in Photoshop, Illustrator and After Effects, for a yearly price.

## FAQ

**Is there an MCP server for Adobe InDesign?** Yes. Compositor's connector is a standard MCP server for InDesign (and Photoshop, Illustrator and After Effects). Claude Desktop installs it in one click from the panel; ChatGPT, Cursor and VS Code add it as a local (STDIO) MCP server.

**Can Claude connect to InDesign?** Yes, through Claude Desktop. The web version of Claude can't reach a desktop app, so it can't edit your open document.

**Does my document go to a Lingway server?** No. The connector talks only to the panel on `127.0.0.1`. What the AI reads goes to your AI provider as part of your conversation.

**Do I need an API key?** No. Compositor uses the Claude or ChatGPT account you already have.

## Limits

- It doesn't replace your eye: check line breaks, hyphenation and image crops before print.
- It can't look inside an image file. It places images by their path and sees them on the page picture.
- Big jobs use your AI plan's allowance: one request becomes many steps.

## Price

$20 a year, with every update during the year, on [Adobe Exchange](https://exchange.adobe.com/apps/cc/206346/compositor) (Creative Cloud installs it for you) or as a download from the [product page](https://www.lingway.io/products/compositor?utm_source=github).

## Support

Open an [issue](../../issues) for bugs and feature requests, or write to contact@lingway.io.
