# Next-Step Suggestion Demo

A clickable prototype of the **"下一步建议"** mechanism for [Neta Studio](https://neta.studio) — a single-channel recommendation surface that lives at the bottom of the World Agent panel and adapts its content to the current dialogue state.

## What it shows

- **Four trigger moments**: enter world / open item / completion event / actively asked
- **Three card categories**:
  - 补完世界 (filled cream cards) — start a new structural change
  - 派生创作 (dark cards with style preview gradient) — start a templated derivative work
  - 决策选项 (cream outline cards) — choose direction during an in-progress task
- **Turn-based lifecycle**: cards exit the moment user sends, return only after Agent responds
- **Minimized mode**: collapse the agent panel for canvas overview while keeping the input pinned at its original position

The conversation logic is a deterministic mock (no LLM call) — fully client-side, zero dependencies.

## Run locally

Just open `index.html` in any modern browser.

## Try

- Type `做个女角色` → see the draft confirmation flow with decision-option cards
- Type `做个故事` → see the synopsis confirmation flow
- Type `给我点想法` → see the actively-asked candidate panel
- Type `你好` → see the chitchat case (cards return unchanged)
- Click `⌄` in the agent header → see minimized mode (decision cards hidden, others kept)

## Deploy

This is a single static HTML file — drop it on any static host. Tested on Cloudflare Pages.
