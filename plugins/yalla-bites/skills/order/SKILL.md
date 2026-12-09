---
name: order
description: Order homemade food from Yalla Bites chefs. Use when the user wants to find food or a chef near them, order a dish, check their cart, pay, or track, cancel or reschedule a Yalla Bites order.
allowed-tools:
  - mcp__plugin_yalla-bites_yalla-bites__get_user_addresses
  - mcp__plugin_yalla-bites_yalla-bites__search_catalog_items
  - mcp__plugin_yalla-bites_yalla-bites__search_chefs
  - mcp__plugin_yalla-bites_yalla-bites__get_chef_menu
  - mcp__plugin_yalla-bites_yalla-bites__get_item_details
  - mcp__plugin_yalla-bites_yalla-bites__get_ordering_item
  - mcp__plugin_yalla-bites_yalla-bites__get_cart
  - mcp__plugin_yalla-bites_yalla-bites__get_checkout_availability
  - mcp__plugin_yalla-bites_yalla-bites__get_checkout_session
  - mcp__plugin_yalla-bites_yalla-bites__get_customer_orders
  - mcp__plugin_yalla-bites_yalla-bites__get_customer_order
  - mcp__plugin_yalla-bites_yalla-bites__get_delivery_status
---

# Order from Yalla Bites

The Yalla Bites tools act as the signed-in customer. If a tool says the user is not signed in, ask them to run `/mcp`, choose `plugin:yalla-bites:yalla-bites`, and sign in with their Yalla Bites account.

## Find food

1. Call `get_user_addresses` and use the selected address's `lat` and `lng`. If there is none, ask which area they are in and search around it; for delivery, ask them to save the address at yallabites.com.
2. Search with `search_catalog_items` (dishes) or `search_chefs`. `radius` is in meters: 15000 is about 10 miles.
3. Open a chef with `get_chef_menu` (by slug) and a dish with `get_ordering_item` to see portions, required options and prices.

## Build the cart

- Confirm the dish, portion, options and quantity with the user, then call `add_to_cart` with `portionSizeId` and any `selectedModifiers`.
- A cart holds one chef. `get_cart` shows the `cartId` and the supported methods: `delivery`, `chefPickup` or `yallaSpot`.

## Check out

1. `create_checkout_session` with the `cartId` and the method the user picked.
2. `get_checkout_availability` with `startDate` and `endDate` as ISO timestamps (for example today to two days out). Offer the user a few open times.
3. `update_checkout_session`:
   - Pickup: `pickupTime` and `scheduledAt` set to the chosen slot start.
   - Delivery: `deliveryAddress` and `scheduledAt`. The delivery fee is quoted after this.
4. `get_checkout_session`. Show the items, fees and `pricing.total`, and get a clear yes. Continue only when `canProceedToPayment` is true; otherwise read `canProceedToPaymentError`.
5. `pay_checkout_session` with `expectedTotalCents` = `pricing.total` × 100. If it says the total changed, show the new total and ask again.
6. Give the user the payment link. The order is placed only after they pay on that page. Never say it is placed before that.

## After ordering

- `get_customer_orders` and `get_customer_order` for status, `get_delivery_status` for the driver.
- `cancel_order` and `respond_to_reschedule`: call with `confirm: false` first, show the result, and send `confirm: true` only after the user agrees.
