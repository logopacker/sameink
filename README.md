<img src="assets/logo.png" width="96" alt="SameInk">

# SameInk for AI apps

[SameInk](https://sameink.logopacker.com) keeps a company's brand in one place: logo files, exact colors, fonts, tone of
voice, image templates and design references. This repository connects your AI app to it, so what it makes matches your
brand.

You need a SameInk account and a logo as an SVG or PNG. You can create the account when you connect.

## Install

**Gemini CLI**

```bash
gemini extensions install https://github.com/logopacker/sameink
```

Restart Gemini CLI, then sign in to SameInk:

```text
/mcp auth sameink
```

**Grok Build**

Find SameInk on the Customize page and choose **Install**, if it is listed there. Otherwise, add the server address below as
an MCP server.

**Any other app that supports remote MCP servers**

Add this address, then sign in when the app asks. There is no API key.

```text
https://sameink.logopacker.com/mcp
```

## Try it

- "Read my Acme brand and tell me its colors, fonts and voice."
- "Build a landing page for my Acme brand."
- "Make a meta image for Acme titled 'Now open'."
- "Write a short launch post in Acme's voice."

## What's inside

| File | What it does |
|---|---|
| `mcp.json`, `gemini-extension.json` | The address of SameInk's server |
| `skills/on-brand` | Tells the AI how to work with a brand: read it first, use the real files, check the result |
| `plugin.json` | Describes the plugin, in the [Agent Plugins](https://agent-plugins.org) format |

Nothing here runs on your computer. The server itself is a hosted service and isn't part of this repository.

## What it can and can't do

- It reads your brands, makes graphics from your templates, and saves references and generated files.
- It can change a brand's words, voice and templates. Changes apply straight away in every app you connected, and earlier
  versions can be restored in SameInk.
- It can suggest colors and fonts for interfaces. You approve each one.
- It can't change a brand's name, logo, colors or fonts, and it can't delete anything.
- It doesn't design logos or generate images with AI. Graphics are drawn from templates.

## Help

[Help](https://sameink.logopacker.com/help) · [Privacy policy](https://sameink.logopacker.com/privacy) ·
[Terms](https://sameink.logopacker.com/terms)

## License

The files here are under the [MIT License](LICENSE). The SameInk and LogoPacker names and logos aren't: please don't use them
for something else.
