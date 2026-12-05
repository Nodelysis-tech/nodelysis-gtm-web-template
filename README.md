# Nodelysis Pixel tag template for Google Tag Manager (web)

Send page views, events, identities and groups from your website to [Nodelysis](https://nodelysis.tech), the customer data platform, without writing code.

## What one tag can do

| Call type | Use it for |
| --- | --- |
| **Page** | Every page view (fire on *Initialization - All Pages*) |
| **Track** | Actions: form submits, sign-ups, purchases, clicks |
| **Identify** | Say who the visitor is once you know (form submit, login) |
| **Group** | Link the visitor to a company or account |
| **Alias** | Merge an old user ID into a new one (fire it *before* Identify) |
| **Screen** | Screen views in single-page web apps |
| **Reset** | Log out: forget the user on this device |
| **Load only** | Load Nodelysis without sending anything |

Every call loads the Nodelysis library first if it is not on the page yet, and calls fired before it has loaded are queued, so tag order does not matter. If the plain Nodelysis snippet is already on the page, the tag reuses it.

**Event names.** Pick a standard event (Lead Submitted, Order Completed, Product Added...), type your own, or take the GA4 dataLayer event and let the tag rename GA4 recommended events to standard names (`purchase` -> `Order Completed`, `add_to_cart` -> `Product Added`, `generate_lead` -> `Lead Submitted`...).

**GA4 e-commerce.** Tick one box to turn the dataLayer `ecommerce` object into standard properties: `items` -> `products`, `transaction_id` -> `order_id`, `value` -> `revenue`, plus currency, tax, shipping and coupon.

**Consent.** The tag reads Google Consent Mode (`analytics_storage`, `ad_storage`) and sends it as `context.consent.categoryPreferences`. In Nodelysis (Privacy > Consent) a destination that requires a category only receives events where the visitor granted it. Works with any banner that updates Consent Mode (CookieYes, Cookiebot, OneTrust, Usercentrics...).

## Set up in 3 minutes

1. In Nodelysis, open **Connections > Sources**, pick (or add) a JavaScript website source and copy its **write key**.
2. In GTM: **Templates > Search Gallery > Nodelysis Pixel > Add to workspace** (or **Templates > New > ⋮ > Import** and pick `template.tpl` from this repo).
3. Make a **Constant** variable `Nodelysis write key` with the key.
4. Add tags:
   - *Nodelysis - Page*: Call type **Page**, trigger **Initialization - All Pages**.
   - *Nodelysis - Lead*: Call type **Track**, Standard event **Lead Submitted**, trigger: your form-submit event.
   - *Nodelysis - Identify*: Call type **Identify**, traits `email`, `firstName`, `lastName` from your form variables, same trigger.
5. **Preview**, then open the source's **Debugger** in Nodelysis and watch the events arrive. Publish.

Tick **Advanced > Log what the tag does** to see each step in the browser console while in Preview.

## Permissions it asks for

- Inject `https://*.nodelysis.tech/` scripts (the Nodelysis library).
- Read and write `window.analytics` (the library and its call queue).
- Read the dataLayer keys `event` and `ecommerce` (GA4 options only).
- Read the `analytics_storage` and `ad_storage` consent states.
- Log to the console in Preview mode only.

## License

Apache 2.0. See [LICENSE](LICENSE).
