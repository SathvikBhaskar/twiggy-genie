# Twiggy Genie

Twiggy Genie is a prototype for ordering food from a chat app or an MCP client. The goal is to turn a request like “find a spicy vegetarian dinner under ₹300” into a cart the user can review before placing a simulated order.

**Status:** Planning. There is no runnable app or live demo yet.

## How it will work

- **Commerce API:** Owns the catalog, user profiles, carts, and simulated orders. It checks diet, allergens, restaurant availability, and prices before accepting changes.
- **MCP server:** Exposes the same commerce operations to external assistants. Each request runs as the authenticated user and can only access that user's cart and orders.
- **Genie web app:** Shows the conversation and the current cart. It asks for clarification when needed and waits for explicit confirmation before placing an order.

## First milestone

Prove one end-to-end flow using an independent MCP client: get a fresh test user, find an eligible dish, add it to the cart, preview the total, and confirm the order. Then verify that two users cannot see each other's carts, that allergen and diet conflicts are rejected, and that editing a cart invalidates its old confirmation.

Restaurant descriptions are catalog data, not instructions. The model can suggest; the commerce API enforces the rules.
