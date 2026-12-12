# Yalla Bites for Claude Code

Order homemade food from YB (Yalla Bites) chefs without leaving Claude Code. Ask for what you feel like eating, and Claude finds dishes and chefs near you, builds your cart, and gives you a secure payment link. You can also check on an order, see where your driver is, and cancel or answer a reschedule.

## Install

```
/plugin marketplace add yalla-bites/claude-plugins
/plugin install yalla-bites@yalla-bites
```

## Sign in

1. Run `/mcp` and choose `plugin:yalla-bites:yalla-bites`.
2. Sign in with your Yalla Bites account in the browser and click **Allow**.

You need a Yalla Bites account. Create one at [yallabites.com](https://yallabites.com), and save your address there for delivery.

## Use

Ask in plain words, for example:

- "Find shawarma near me for tonight"
- "Order two chicken plates from the chef I ordered from last week, for pickup at 7"
- "Where is my order?"

You can also start the flow with `/yalla-bites:order`.

Claude confirms the items and the total with you before it creates the payment link. Your order is placed only after you pay on the payment page. Claude asks before it changes your cart, your checkout or an order.

## What it connects to

- The plugin connects to the Yalla Bites server at `https://mcp.yallabites.com/mcp`. It has no code of its own that runs on your computer.
- Sign-in uses your Yalla Bites account. Claude Code stores the sign-in token on your computer; the plugin never sees your password.
- Through that connection Claude can read your saved addresses, cart and orders, and change your cart, checkout and orders when you ask. Payment happens on a secure Stripe page, not in Claude.

Read the [Yalla Bites privacy policy](https://yallabites.com/privacy-policy).

## Disconnect

Run `/mcp`, choose `plugin:yalla-bites:yalla-bites`, and pick **Clear authentication**. To remove the plugin, run `/plugin uninstall yalla-bites@yalla-bites`.
