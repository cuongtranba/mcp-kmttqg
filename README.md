# @cuongtran001/mcp-kmttqg

An MCP server for [kmttqg.vietrade.gov.vn](https://kmttqg.vietrade.gov.vn/), the portal of Vietnam's national promotion programme (Khuyến mại tập trung quốc gia, Vietnam Grand Sale) run by VIETRADE. Built with [mcp-anything](https://github.com/cuongtranba/mcp-anything), it runs the site in your installed Chrome. Every tool is a read and none needs an account.

> ⚠️ Automating a website may break its terms of service. This is a personal, local tool: it acts at human speed (one call every 3–5 s, at most 120 an hour) and stops at the first security challenge.

## Requirements

- [Bun](https://bun.sh) ≥ 1.5
- Google Chrome, or another Chromium-based browser (tools use it on a separate empty profile, never your own)
- Only to change the tools: [agent-browser](https://github.com/vercel-labs/agent-browser) ≥ 0.37 (`npm i -g agent-browser`)

## Install

Until this package is on npm, run it from GitHub with bun:

```sh
claude mcp add mcp-kmttqg -- bunx github:cuongtranba/mcp-kmttqg serve   # Claude Code; other clients: command "bunx", args ["github:cuongtranba/mcp-kmttqg", "serve"]
bunx github:cuongtranba/mcp-kmttqg eval                                 # prove the tools work on this machine
bunx github:cuongtranba/mcp-kmttqg doctor                               # check Chrome, the keychain and saved state
```

From a checkout, use `bun install` and then `bun bin/serve.ts <command>`.

### As one executable

From a checkout, build a single file that runs without Bun and starts faster:

```sh
bun install && bun run compile
./dist/mcp-kmttqg install --client claude-code   # or claude-desktop, cursor, print
```

It runs only on the kind of machine you built it on. On macOS, choose **Always Allow** when the keychain asks about it.

## Tools

| Tool | What it does |
| --- | --- |
| `kmttqg_search_promotions` | Search promotion programmes by `query` (title or company, accents optional), `province` and `status` (`ongoing`, `upcoming`, `ended`): title, organizer, dates, status, location and the `slug` for `get_promotion`. |
| `kmttqg_get_promotion` | One programme: organizer, dates, location, what is offered and to whom, and the attached confirmation PDF when there is one. |
| `kmttqg_list_news` | News and policy articles, newest first, 10 per page. |
| `kmttqg_get_article` | The full text of one article, with its date, source and images. |
| `kmttqg_list_videos` | The videos on the home page, with YouTube links. |

All five are verified by `eval`. Each reads the server-rendered page in one request and falls back to opening the page in the browser. The fallback of `search_promotions` has no `organizer`, and the fallback of `list_videos` has no dates or descriptions and only some of the links, because the site does not show them there.

## What the site does differently from what it shows

- **Programme type and industry filters do nothing.** The site accepts them and returns every programme (checked in December 2026), so `search_promotions` does not offer them.
- **At most 100 matches** come back, with no further pages. Narrow the search when `total` is higher.
- **A province matches only programmes that name it.** Nationwide ones are listed as "Toàn quốc": search for that too. Use "Hồ Chí Minh", not "TP. Hồ Chí Minh", because companies write the prefix in different ways.
- **The status labels in the site's list can be out of date**, so `status` in the results is worked out from the dates.
- The contact form is left out on purpose: it sends a message to a government office.

## Development

This repository is a site package: `manifest.json` describes the site and mcp-anything does the rest. See [AGENTS.md](AGENTS.md).

The site streams its pages, so parts of a page arrive in hidden `#S:n` blocks that a script moves into `<template id="P:n">` placeholders, and where it splits changes between responses. The request strategies put them back before reading, or fields would go missing at random.

## License

Apache-2.0
