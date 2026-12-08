# MageSuite_Wishlist

## Overview

- Module: `MageSuite_Wishlist`
- Namespace: `MageSuite\Wishlist`
- Package: `creativestyle/magesuite-wishlist`
- GitLab repo: `magesuite/wishlist`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Wishlist`: customer-data section, controllers and `add-to-wishlist` JS widget extended here
  - `Magento_Checkout` (not declared): `Helper\Cart::getShouldRedirectToCart()`
  - theme-creativeshop (frontend): `mgsWaitForElement`, header badge selectors `.cs-header-user-nav__qty-counter--wishlist`, `.towishlist` icon styles
- Admin config: Customers tab, section `wishlist` (core section), group `additional_data`
- ACL: `MageSuite_Wishlist::config_wishlist`
- Config reader: `Helper/Configuration.php`

## Summary

Turns Magento's add-to-wishlist into an Ajax toggle on product tiles, PDP, CMS, category landing, cart and customer account pages: adding, removing (click on a filled heart) and updating a configured item happen without a page reload, with a badge animation and a redirect to login for guests. With `wishlist/additional_data/is_enabled` it adds `product_ids` and `items_remove_data` to the `wishlist` customer-data section, which a frontend component uses to mark products already on the wishlist with the `selected` class. It also shortens the add-to-wishlist success message and returns JSON from the remove controller for Ajax calls.

## Features

### 1. Wishlist state in customer data (NKD-3535, KRG-3465)

- Entry: `Plugin/Wishlist/CustomerData/Wishlist/AddProductIdsForAllWishlistItems.php`, after `Magento\Wishlist\CustomerData\Wishlist::getSectionData`, `etc/frontend/di.xml`, sortOrder 10; `Model/ResourceModel/Wishlist/GetProductIds.php`
- Config: `wishlist/additional_data/is_enabled`, default `0`, default scope only
- Logic:
  - `product_ids`: all item product IDs of the current wishlist limited to its shared store IDs (NKD-3535: DE and AT showed the same items)
  - `items_remove_data`: `product_id` + `getRemoveParams()` for visible items
  - queried only for a saved wishlist, so no empty guest wishlist is created (KRG-3465)
- Gotchas:
  - `GetProductIds` builds the table name with the adapter's `getTableName()`, which does not add a table prefix

### 2. "Is in wishlist" marker (KRA-1629, MGS-5522)

- Entry: `view/frontend/layout/default.xml` block `is.in.wishlist` (`ifconfig` on the flag above) → `view/frontend/web/js/wishlist/is-in-wishlist.js`
- Logic:
  - after DOM ready, adds `selected`, title and `aria-label` to every `.towishlist[data-product-id]` in `product_ids` and stores the remove params in `data-item-remove-params`
  - re-runs when the recently viewed grid appears (`mgsWaitForElement`) and on every section update
- Gotchas:
  - without the config flag no product is marked and removal by click is impossible, while the Ajax add (feature 3) still runs

### 3. Ajax add / remove / update (HAKA-1759, MGS-5522, MGS-5401, CAP-251)

- Entry: mixin `view/frontend/web/js/wishlist/add-to-wishlist-ext.js` on `Magento_Wishlist/js/add-to-wishlist` (`view/frontend/requirejs-config.js`); `Magento\Wishlist\Block\AddToWishlist` added to `before.body.end` on `cms_index_index`, `cms_page_view`, `checkout_cart_index`, `customer_account`, moved there on `catalog_category_view` (SCAFA-683)
- Logic:
  - replaces `_validateWishlistQty`: element with `updated` → update, `selected` with remove params → remove, otherwise add; all via POST with `form_key` from cookie
  - add response without `backUrl` (guest without a guest-wishlist module) → `location.assign` to `customer/account/login/referer/<uenc>` (assign keeps history, CAP-251)
  - update ("Update wishlist" on configure page) follows `backUrl` or the final XHR URL, so multiple wishlists keep their ID; the `/qty/<n>` URL segment follows the qty input
  - success: optimistic `selected` toggle, customer data reload, flying badge clone, messages reloaded after 5 s
- Gotchas:
  - core form-submit behaviour of the widget is gone; every trigger goes through Ajax

### 4. Controller adjustments for Ajax

- Entry: `Plugin/Wishlist/Controller/Index/Remove/ResultJsonForAjaxRequest.php` (after `Magento\Wishlist\Controller\Index\Remove::execute`), `Plugin/Wishlist/Controller/Index/Cart/RemoveBackUrlForConfigureReferer.php` (after `Magento\Wishlist\Controller\Index\Cart::execute`), both `etc/frontend/di.xml`, sortOrder 10
- Logic:
  - Ajax remove always answers `{"success": true}`; errors only reach the messages section
  - Ajax add-to-cart from the wishlist gets an empty JSON body unless "redirect to cart" is on, so the browser is not sent back to the configure page (MGS-5401)
- Gotchas:
  - `RemoveBackUrlForConfigureReferer` injects `RedirectInterface`, `UrlInterface` and `ItemFactory` without using them

### 5. Shorter success message (MGS-5091)

- Entry: `addProductSuccessMessage` template replaced in `MessageConfigurationsPool` (`etc/frontend/di.xml`) by `view/frontend/templates/messages/addProductSuccessMessage.phtml`
- Logic:
  - "%1 has been added to your Wish List." without the "continue shopping" link

## Known inaccuracies

- `is-in-wishlist.js` header comment says the remove params come from a "Plugin of CustomizationNkd"; they come from this module's plugin
- `etc/changelog.xml` 1.0.13 has no ticket (MGS-5401); NKD-3535, KRG-3465, PROS-502, CAP-251 are not listed

## Tests

- `Test/Integration/Plugin/Wishlist/CustomerData/Wishlist/AddProductIdsForAllWishlistItemsTest.php`: `product_ids` in the section data
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-wishlist/Test/` (run as in `mgs-cli`)
- Not covered: `items_remove_data`, controller plugins, all JS
