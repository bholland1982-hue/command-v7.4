# COMMAND App Store IAP Setup

This package updates the COMMAND web layer with:
- Full Privacy Policy screen
- Full Terms of Service screen
- Support contact email
- Command Paths explanation
- Purchase buttons
- Restore Purchases button
- Product IDs ready for Apple App Store Connect

## Required Apple Product IDs

Create these in App Store Connect under In-App Purchases / Subscriptions:

1. `command_flow_monthly`
   - Type: Auto-renewable subscription
   - Price: $4.99/month
   - Display name: Flow Path

2. `command_mastery_yearly`
   - Type: Auto-renewable subscription
   - Price: $39/year
   - Display name: Mastery Path

3. `command_founder_lifetime`
   - Type: Non-consumable In-App Purchase
   - Price: $79 one-time
   - Display name: Founder Path

## Important

The buttons are now in the app, but Apple purchases cannot be completed by plain HTML/JavaScript alone. The iOS wrapper must connect these buttons to StoreKit through Capacitor/Xcode.

The app expects one of these native bridges:

- `window.CommandIAP.purchase(productId)` and `window.CommandIAP.restore()`
- or `window.Capacitor.Plugins.CommandIAP.purchase({ productId })` and `.restore()`

## Restore Purchases

Apple expects a clear Restore Purchases mechanism for restorable products. This version includes that visible button on the COMMAND Paths screen.

## Support Email

Current support email in the app: `commandappofficial@gmail.com`

Change it in `index.html` and `app.js` if you prefer a different address.
