# Buy together

Help a shopper add a product and useful extras in one action. The **Buy together** product block shows up to three merchant-selected products. The shopper chooses whether to include each extra and, when it has multiple variants, selects the version. Each item is added as a separate Shopify cart line, one of each. Merchants must review suitability; the theme does not establish fitment.

## Configure products

1. In Shopify admin, create a product metafield definition named **Buy together**, namespace and key `siftwell.buy_together`, with type **List of products** and storefront access enabled.
2. Assign up to three reviewed products to the main product. Put only extras suitable for every version in this shared list.
3. If a particular main-product version needs different extras, create the same list-of-products definition for variants and assign a complete replacement list to that variant. An assigned variant list replaces the shared list; an empty or inaccessible assignment never restores the shared list. An unassigned variant inherits the product list.
4. Add **Buy together** to the product template in the theme editor. The default template includes it; existing installed templates need the block added. Products without usable assignments leave no empty space.

Shopify does not create these definitions or assignments when the theme is installed. Reference only products published to the Online Store. Review the extras and available variant choices for each main-product version, particularly voltage, connection and vehicle application. The block does not verify compatibility. Use separate products or variant overrides if a set of available choices cannot be safely offered for a version.

## Shopping behavior

Extras are unchecked initially. When an extra does not have a populated `siftwell.compatibility` profile (requirements, exclusions or application notes), the block displays **Compatibility not confirmed** beside that extra so missing fitment details stay explicit while keeping the option unchecked.

The main product is included when the shopper chooses at least one extra. Each selected item is added at quantity one, independent of the main product's quantity selector. Prices show current product prices before discounts, shipping and taxes where applicable; Shopify calculates eligible discounts in the cart. No discount or savings is promised by the theme. With JavaScript unavailable, product links remain available for individual purchases.

On phones, the sticky [mobile purchase bar](shopping-recovery.md#mobile-purchase-bar) stays synchronized with **Buy together**. When one or more extras are checked and ready, the bar displays the extra count and combined total, updates its primary action to **Add selected**, and submits the combined setup. If a checked extra still needs a version chosen, the bar prompts for that choice and scrolls to the incomplete selector rather than dropping the extra. Switching the main product's variant refreshes the extras list, clears checked selections and returns the sticky bar to the selected version's base price and **Add to bag**.

To keep the first version predictable, the block hides unavailable variants and products requiring selling plans, gift cards, and items whose minimum or increment does not allow a quantity of one. A main product with a selling plan, gift card or incompatible quantity rules hides the block. The shopper can still use the ordinary purchase controls. If a cart request fails, Shopify may have added some items; the shopper is asked to review the bag before retrying. Stock is checked by Shopify when adding and at checkout and is not reserved by this block.

This is a curated shopping set, not a Shopify bundle product. Items remain separately editable in the cart and individually tracked in inventory and orders. The theme does not enforce that they remain together, create a parent SKU, create discounts or claim that customers previously bought them together.

## Try the live preview

Open the [Dual-Voltage Workshop Inflator demo at 12 V](https://siftwell-theme.myshopify.com/products/dual-voltage-workshop-inflator?variant=68385974911205) (or the [direct 24 V link](https://siftwell-theme.myshopify.com/products/dual-voltage-workshop-inflator?variant=68386057060581)). If prompted, enter visitor password **`siftwell`**.

1. On **12 V**, scroll to **Buy together**. Unconfirmed extras show **Compatibility not confirmed** and remain unchecked.
2. Check **The Roadside Torch**. On phones (`390 px`), the sticky purchase bar updates to `+1 extra selected`, `$158.00`, and **Add selected**, and tapping it adds both the `12 V` inflator (`$129.00`) and The Roadside Torch (`$29.00`) to the bag.
3. Switch to **24 V**. The variant override replaces the suggested extras, resets checked selections, displays **Compatibility not confirmed** for the `24 V` profile, and resets the sticky bar to `$169` and **Add to bag**.

Preview an available product with an available extra and a main product with two differently configured variants. Check selection, prices, the full cart, sold-out extras, an unavailable main version, empty assignments, keyboard and no-JavaScript behavior. Test with the store's markets and discounts before promoting an offer.

[Explain compatibility requirements](product-compatibility.md) · [Keep shopping moving](shopping-recovery.md)
