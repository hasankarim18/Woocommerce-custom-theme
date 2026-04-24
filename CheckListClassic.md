# 🛒 Custom WooCommerce Theme Development Checklist

---

# 🎯 PROJECT GOAL

> Build a **custom WooCommerce theme** with:

- Custom product listing (no default shop)
- Custom product card UI
- AJAX add to cart
- Fast, scalable, clean architecture

---

# 🧱 1. PROJECT SETUP

## ✅ DO

- Install WordPress + WooCommerce
- Use a **starter theme** (\_underscores, custom blank theme)
- Enable:
  - Permalinks → Post name

- Create:
  - `functions.php`
  - `style.css`
  - `index.php`

---

## ❌ DON’T

- Don’t modify WooCommerce core plugin files
- Don’t start from a bloated theme (like multipurpose themes)

---

# ⚙️ 2. THEME STRUCTURE

## ✅ Recommended Structure

```bash
theme/
│
├── assets/
│   ├── css/
│   ├── js/
│
├── inc/
│   ├── woocommerce/
│   ├── ajax/
│
├── template-parts/
│   ├── product-card.php
│
├── page-all-products.php
├── functions.php
├── style.css
```

---

## ✅ DO

- Separate logic (`inc/`)
- Reuse UI (`template-parts/`)
- Keep code modular

---

## ❌ DON’T

- Don’t write everything inside `functions.php`
- Don’t mix HTML + logic everywhere

---

# 🛍️ 3. CUSTOM PRODUCT LISTING

## ✅ DO

### Create custom page template

```php
// page-all-products.php
```

---

### Custom Query

```php
$args = [
    'post_type' => 'product',
    'posts_per_page' => 12,
];

$query = new WP_Query($args);
```

---

### Loop products

```php
while ($query->have_posts()) {
    $query->the_post();
    global $product;

    get_template_part('template-parts/product', 'card');
}
```

---

## ❌ DON’T

- Don’t use WooCommerce default loop if you want full control
- Don’t hardcode product data without `$product`

---

# 🎨 4. PRODUCT CARD COMPONENT

## ✅ DO

Create reusable file:

```php
// template-parts/product-card.php
```

---

### Example

```php
<div class="product-card">
    <a href="<?php the_permalink(); ?>">
        <?php echo $product->get_image(); ?>
        <h3><?php echo $product->get_name(); ?></h3>
    </a>

    <span class="price">
        <?php echo $product->get_price_html(); ?>
    </span>
</div>
```

---

## 🔥 Include:

- Image
- Title
- Price
- Rating
- Add to cart button

---

## ❌ DON’T

- Don’t duplicate markup in multiple files
- Don’t mix styles inline

---

# 🧠 5. PRODUCT DATA HANDLING

## ✅ DO

Use WooCommerce methods:

```php
$product->get_id();
$product->get_name();
$product->get_price_html();
$product->get_image();
```

---

### Custom Meta

```php
get_post_meta($product->get_id(), '_custom_field', true);
```

---

## ❌ DON’T

- Don’t directly query database
- Don’t rely on `the_title()` for product logic

---

# 🛒 6. ADD TO CART SYSTEM

---

## ✅ PHASE 1 (EASY)

Use built-in Woo button:

```php
echo $product->add_to_cart_url();
```

OR Woo template function

---

## ✅ PHASE 2 (ADVANCED - AJAX)

### Button

```html
<button class="add-to-cart" data-id="123">Add</button>
```

---

### JS

```javascript
jQuery(document).on("click", ".add-to-cart", function () {
  let id = jQuery(this).data("id");

  jQuery.post(
    wc_add_to_cart_params.ajax_url,
    {
      action: "custom_add_to_cart",
      product_id: id,
    },
    function (res) {
      jQuery(document.body).trigger("added_to_cart");
    },
  );
});
```

---

### PHP

```php
add_action('wp_ajax_custom_add_to_cart', 'custom_add_to_cart');
add_action('wp_ajax_nopriv_custom_add_to_cart', 'custom_add_to_cart');

function custom_add_to_cart() {
    WC()->cart->add_to_cart($_POST['product_id']);
    WC_AJAX::get_refreshed_fragments();
    wp_die();
}
```

---

## ❌ DON’T

- Don’t reload page for add-to-cart
- Don’t skip fragment refresh

---

# 🔄 7. CART UI UPDATE (IMPORTANT)

## ✅ DO

```php
add_filter('woocommerce_add_to_cart_fragments', function ($fragments) {
    ob_start();
    ?>
    <span class="cart-count">
        <?php echo WC()->cart->get_cart_contents_count(); ?>
    </span>
    <?php
    $fragments['.cart-count'] = ob_get_clean();
    return $fragments;
});
```

---

## ❌ DON’T

- Don’t manually update cart UI with JS only
- Don’t ignore Woo fragments system

---

# ⚡ 8. PERFORMANCE OPTIMIZATION

## ✅ DO

- Lazy load images
- Use pagination (not load all products)
- Minify CSS/JS
- Use caching plugin

---

## ❌ DON’T

- Don’t load 100+ products at once
- Don’t use heavy libraries unnecessarily

---

# 🧩 9. EXTRA FEATURES (FOR PORTFOLIO)

---

## 🔥 Must-have

- AJAX filter (category, price)
- Search (live)
- Wishlist (optional)
- Quick view modal

---

## 🚀 Advanced

- Infinite scroll
- REST API integration
- Headless-ready structure

---

# 🔐 10. SECURITY

## ✅ DO

```php
intval($_POST['product_id']);
sanitize_text_field();
```

---

## ❌ DON’T

- Don’t trust user input
- Don’t skip nonce (for advanced apps)

---

# 🧪 11. TESTING

## ✅ CHECK

- Add to cart works (guest + logged in)
- Cart updates correctly
- Mobile responsiveness
- Product variations (if needed)

---

## ❌ DON’T

- Don’t test only logged-in mode
- Don’t ignore mobile UI

---

# 🚀 12. FINAL POLISH

## ✅ DO

- Clean UI
- Fast load (<2s target)
- Consistent design
- Reusable components

---

## 🎯 PORTFOLIO POSITIONING

Sell this as:

> **“Custom WooCommerce Frontend System with AJAX Cart & Optimized UI”**

---

# 🧠 FINAL ADVICE (IMPORTANT)

👉 Don’t try to build everything at once

### Best path:

1. Custom loop
2. Product card
3. Add to cart (basic)
4. AJAX upgrade
5. Filters & UI polish

---

# 🚀 If you want next level

I can help you:

- Design **real project architecture**
- Build **plugin from this theme**
- Create **Fiverr gig that sells fast**
- Show **how to get first client**

Just tell me 👍
