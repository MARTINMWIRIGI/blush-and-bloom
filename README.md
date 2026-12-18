# Blush & Bloom

A mobile-first, WhatsApp-first beauty storefront for Kenya.

## Launch notes
- Static site: no build step, database, or paid service required.
- WhatsApp ordering is configured for **+254 703 823 398**.
- Product catalogue and proposed retail prices are in the `products` array inside `index.html`.
- Prices are proposed retail prices, not confirmed profit margins. Confirm supplier cost, packaging, delivery, promotions and stock before accepting orders.
- Product photos are illustrative lifestyle imagery, not verified packshots of the listed SKUs. Replace with genuine product photos before launch to avoid packaging mismatch.
- Stock, delivery charges and payment options are confirmed with the customer on WhatsApp; the site does not claim live inventory or process payments.
- Canonical, Open Graph and sitemap currently use `https://blush-and-bloom.vercel.app/`; update these if Vercel assigns a different production domain.

## Update catalogue
Edit the `products` array in `index.html`. Each product has `id`, `name`, `size`, `category`, `price`, `tag`, `desc` and `image` fields.
