# Milk-Tea Menu Maker (AI)

A single-file web tool that helps a small milk-tea shop build a printable menu in minutes — no install, no backend, no account.

## The problem

Small tea shops usually make menus in a design app or pay someone to do it. Every price change means re-doing the layout and re-exporting the image. This tool turns the menu into data: edit the drinks and prices in a table, and the poster redraws itself live.

## What it does

- **Edit menu as a table** — shop name, 12 demo drinks in 3 categories, prices, cup-size price difference, and a remark line. Everything is editable; replace the demo data with your real menu.
- **Live poster preview** — the menu is drawn on a Canvas the moment you type. Two layouts share the same data: vertical poster (3:4) and horizontal in-store sign (4:3). 8–12 drinks fit on one page; the tool warns you if it overflows instead of silently clipping.
- **One-click PNG export** — the exact preview canvas is downloaded as a print-ready PNG.
- **AI help (DeepSeek `deepseek-flash`)** — three AI features:
  1. *Write all selling points*: one short line per drink (≤12 Chinese characters), printed on the menu.
  2. *Pricing suggestions*: a suggested price per drink based on current market rates. Suggestions only — the tool never changes your prices automatically.
  3. *Generate remark copy*: one line for toppings, hot/cold, sweetness rules.
- **Privacy by design** — your DeepSeek API key is stored only in your own browser (`localStorage`). The page calls `api.deepseek.com` directly from your browser; nothing is sent to any other server. No key is bundled in this file.

## How to use

1. Download `menu-tool-v2.html` and double-click it — it opens in any modern browser. No server needed.
2. Replace the 12 demo drinks with your own menu and adjust prices.
3. *(Optional, for AI features)* Get a free DeepSeek API key at <https://platform.deepseek.com/api_keys>, paste it into the **AI Settings** panel, and click **Save Key**. AI calls are pay-as-you-go; one batch of selling points for 12 drinks costs a few cents. Click **Test Connection** to verify the key.
4. Pick a layout, check the preview, and click **Download Menu PNG**.

The demo drinks are fictional sample data — swap in your real menu before printing.

## Tech stack

- One static HTML file (~18 KB): vanilla JavaScript + Canvas 2D, zero dependencies, zero build step.
- AI: DeepSeek `deepseek-flash` via the OpenAI-compatible `api.deepseek.com/v1/chat/completions` endpoint, called directly from the browser (CORS-enabled).

## Built for

GenHacks 2026 — track: **AI, Agentic Systems, Cybersecurity, and Dev Tools**.
Solo project by a second-year college student. Project started 2026-11-26.
