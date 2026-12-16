# Shopify & Klaviyo Retention Toolkit

Practical technical notes, AJAX `Added to Cart` listener snippet, flow filter architecture, and pre-launch QA checklist for Shopify + Klaviyo lifecycle setups.

Full walkthrough & calculators: [Klaviyo Abandoned Cart Flow for Shopify (2026 Setup)](https://aakar.studio/blog/klaviyo-abandoned-cart-flow-shopify) · [AAKAR.studio](https://aakar.studio/)

---

## 1. Added to Cart vs. Started Checkout Architecture

Separating browse/cart abandonment from checkout abandonment prevents double-emailing shoppers on the same day:

| Flow | Klaviyo Trigger Metric | Who Enters | Primary Job |
| :--- | :--- | :--- | :--- |
| **Abandoned Cart** | `Added to Cart` (web tracking) | Cookied shoppers who add an item and leave before checkout | Product reminder, shipping clarity, pre-purchase FAQs |
| **Abandoned Checkout** | `Started Checkout` (Shopify checkout) | Shoppers who enter contact/shipping details and abandon | Direct dynamic checkout recovery link, payment/delivery objection handling |

### Core Flow Filters (`Added to Cart`)
Lock these three filters on the **Added to Cart** flow before writing copy:
1. `Started Checkout` **zero times** since starting this flow
2. `Placed Order` **zero times** since starting this flow
3. Has not been in this flow in the last **14 to 30 days**

Recommended conditional split inside the flow:
- **`Placed Order equals 0 over all time`**: Show social proof, return guarantees, and sizing/usage FAQs to first-time buyers; keep repeat buyers discount-free with a direct cart link.

---

## 2. Custom Shopify AJAX Drawer Listener (`Added to Cart` Fallback)

On custom Shopify themes with slide-out AJAX cart drawers, Klaviyo's default button-class selector often misses add-to-cart events. When using `/cart/add.js` directly, forward successful cart adds to `_learnq` with a lightweight wrapper in your theme JS:

```javascript
(function () {
  if (window.__aakarKlaviyoAtcBound) return;
  window.__aakarKlaviyoAtcBound = true;

  const origFetch = window.fetch;
  if (!origFetch) return;

  window.fetch = async function (...args) {
    const response = await origFetch.apply(this, args);
    try {
      const url = typeof args[0] === 'string' ? args[0] : (args[0] && args[0].url) || '';
      if (url.includes('/cart/add') && response.ok) {
        const cloned = response.clone();
        const data = await cloned.json().catch(() => null);
        const item = data && (data.items ? data.items[0] : data);
        if (item && window._learnq) {
          window._learnq.push([
            'track',
            'Added to Cart',
            {
              $value: (item.final_price || item.price || 0) / 100,
              AddedItemProductName: item.product_title || item.title || '',
              AddedItemProductID: item.product_id || null,
              AddedItemSKU: item.sku || '',
              AddedItemPrice: (item.final_price || item.price || 0) / 100,
              AddedItemQuantity: item.quantity || 1,
              AddedItemURL: item.url ? window.location.origin + item.url : window.location.href
            }
          ]);
        }
      }
    } catch (_) {
      // Fail silently so storefront cart UX is never interrupted
    }
    return response;
  };
})();
```

> **Note:** Disable Klaviyo's duplicate button-click listener or test with `?_kx=` debug profile first so `Added to Cart` only fires once per item add.

---

## 3. Pre-Launch QA Checklist

- [ ] Confirm **Klaviyo App Embed** is active in the live published Shopify theme.
- [ ] Test adding to cart on both **desktop** and **mobile** with a cookied test email (`utm_email` / form signup) and confirm `Added to Cart` triggers **once**.
- [ ] Confirm entering Shopify checkout removes the test profile immediately via Flow Filter 1 (`Started Checkout` zero times since starting this flow).
- [ ] Exclude non-delivered / cancelled COD orders via courier webhooks before triggering post-purchase review or replenishment flows.

---

## Free D2C & Shopify Calculators (AAKAR.studio)

- [Klaviyo Email & Flow ROI Calculator](https://aakar.studio/resources/klaviyo-roi-calculator) — Model incremental retention revenue across core Shopify flows
- [D2C CAC Payback Period Calculator](https://aakar.studio/resources/cac-payback-calculator) — Benchmark 30/60/90-day contribution margin payback vs. blended CAC
- [India & UAE COD RTO Margin Calculator](https://aakar.studio/resources/cod-rto-calculator) — Quantify two-way Cash-on-Delivery return logistics loss
- [Full Abandoned Cart Flow Guide](https://aakar.studio/blog/klaviyo-abandoned-cart-flow-shopify) · [Shopify Klaviyo Flows Cost & Setup](https://aakar.studio/blog/shopify-klaviyo-flows-guide)
