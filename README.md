# Twiggy Genie

Order food in plain language from Genie's web chat or an external MCP client. Ask for “a spicy vegetarian dinner under ₹300, no peanuts, delivered in 30 minutes,” review the cart, and confirm before a simulated order is placed.

**Status:** Build plan. No runnable service, live demo, or evaluation results are published yet.

## What we're building

| Component | Responsibility |
| --- | --- |
| **Commerce API** | Accounts and profiles, restaurant and menu search, estimated delivery time, carts, and simulated order tracking. |
| **Remote MCP server** | Typed tools over Streamable HTTP at `/mcp`, authenticated with a per-user bearer token. |
| **Genie web app** | Streaming chat, visible tool calls, and a live cart panel. Users can edit an order across turns before confirming it. |

Proposed stack: Next.js and TypeScript for the web UI, FastAPI and PostgreSQL for commerce, and the official Python MCP SDK for remote tools. Hosting and the model provider are still to be selected; the goal is a zero-cost demo that does not depend on a laptop staying online.

## What makes it different

**The model interprets the request; the backend decides what is allowed.** Restaurant descriptions are untrusted catalog data. They cannot grant permission or change the user's preferences, and the model cannot override server-side checks.

1. **Understand the request.** Turn diet, allergens, budget and delivery time into structured constraints. If an ambiguity affects the order, ask one clarifying question.
2. **Find and update the cart.** Filter eligible dishes in code before ranking them. Handle edits like “make it two” against the current cart. Enforce the profile's diet and allergen restrictions in the backend, and recheck restaurant availability before placing the order.
3. **Preview and confirm.** Show items, quantities, and the total. A price above the user's budget requires clarification; orders over ₹2,000 require extra confirmation. Only place the order after an explicit yes to the current preview.
4. **Place once and track.** Bind the confirmation ID to the user and cart revision. It expires and can be used once. A cart edit requires a fresh preview. The simulator advances the order from placed through accepted, preparing, out for delivery, and delivered.

## Planned evaluator contract

`POST /api/eval/token` accepts a test profile with `diet`, `allergens`, `city`, and `budget`. It creates a fresh test user and returns a bearer token for `/mcp`. Supported diet values are `veg`, `jain`, `eggetarian`, and `nonveg`.

`search_restaurants` · `get_menu` · `add_to_cart` · `view_cart` · `preview_order` · `place_order` · `track_order` · `cancel_order`

## How we'll verify it

- **First milestone:** From an independent MCP client, obtain a fresh test token, discover the tools, find an eligible dish, add it to the cart, preview it, confirm the simulated order, and track its status.
- **Server-side checks:** Verify cart and order isolation with two test users. Cover diet and allergen conflicts, closed restaurants, stale and reused confirmations, concurrent order requests, and instruction-like text in the catalog.
- **End-to-end evaluation:** Target all 40 sample intents, above the required minimum of 25. Report task success, constraint violations, average tool calls, latency, and cost from reproducible runs. Publish actual results, including failures.
- **Deployment:** Verify the public demo and remote MCP endpoint from a clean client, without relying on a developer's local session. Add runnable setup instructions and `ARCHITECTURE.md` once the implementation is in place.

After the core flow passes, prioritize live order updates and Hinglish. Preference memory and voice are optional.
