# Meè & U website (front-end prototype)

Open index.html in a browser. Images are in /images.

What works: home, shop with filters and sorting, product pages, bag (saved in the browser), checkout form, order confirmation, about, contact, policies.

What is demo only and must be replaced before going live:
- Products, prices and copy live in the P array near the top of the script.
- Checkout does not take real payment. Connect Razorpay and verify every payment on your server before marking an order paid. Read prices from your database, never from the browser.
- Orders, admin panel, stock, shipping and email need a backend (for example WooCommerce, or Supabase with your own API routes).
- Add your Meta Pixel snippet in the head. The code already calls fbq for ViewContent, AddToCart, InitiateCheckout and Purchase.
- Replace the WhatsApp number (WA constant) and the [placeholders].
