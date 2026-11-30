# Deploy note: PMS product setup articles

- **Change:** three new articles in `content/en/pms-and-integrations/`: `apaleo-products.html`, `mews-products.html`, `cloudbeds-products.html`, registered in `taxonomy.json` (`pms-and-integrations`, after `sync-behavior`). `sync-behavior.html` (Brixa now also adds accepted extras to the PMS reservation; sync Products after a product change) and `hotel-setup/rooms-products-and-amenities.html` link to them.
- **When:** publish at production ship of PMS product sync (Mews and Apaleo products, locked PMS price, one time per room, extras per room in multi-room bookings, Cloudbeds products). Do not merge to main before then; pushing to main redeploys the site. Cloudbeds can ship later than Mews and Apaleo: if so, hold `cloudbeds-products.html` and its links, or publish it with the Cloudbeds release.
- **Open:**
  - The Apaleo city tax display product name and description are English renderings of the Spanish wording decided for the hotelier guide ("Tasa turística (se paga en el hotel)"); confirm the English text.
  - Reconnect for new permissions: the Apaleo article tells hotels connected before folio access was added to reconnect once from Brixa (see Connect Apaleo) and never to use Disconnect app in Apaleo's dashboard; the Cloudbeds article tells hotels to contact Brixa support to reconnect once and not to disconnect themselves, because the effect of disconnecting a live hotel is not documented. Update when the reconnect path is confirmed.
  - Per-night products in multi-room bookings count once per night, not per room; the articles say so and tell staff to check. Update if that rule changes.
  - Mews age-specific prices are not documented (unverified); the article sends hotels to Brixa support.
- **Verified:** `npm test`.
