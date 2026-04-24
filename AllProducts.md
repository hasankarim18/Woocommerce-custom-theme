Here’s a **clean, well-structured Markdown guide** you can copy and save. I’ve formatted it like documentation with highlighted code, definitions, and important notes.

---

# 🛒 Custom WooCommerce Theme Development Guide

## 📌 Goal

Build a **custom WooCommerce product listing system** without relying on the default shop page.

---

# 🧩 1. Custom Product Loop

## ✅ Definition

A **custom product loop** means querying WooCommerce products manually using `WP_Query` and rendering them with your own HTML.

---

## 📄 Create Custom Page Template

```php
// page-all-products.php
```

---

## 🔁 Product Loop Code

```php
<?php

$args = [
    'post_type'      => 'product',
    'posts_per_page' => 12,
    'paged'          => get_query_var('paged') ?: 1,
];

$query = new WP_Query($args);

if ($query->have_posts()) :
    while ($query->have_posts()) : $query->the_post();
        global $product;
        ?>

        <div class="custom-product-card">
            <a href="<?php the_permalink(); ?>">
                <?php echo $product->get_image(); ?>
                <h3><?php the_title(); ?></h3>
            </a>

            <p class="price">
                <?php echo $product->get_price_html(); ?>
            </p>
        </div>

        <?php
    endwhile;

    wp_reset_postdata();
endif;
?>
```

---

## ⚠️ Important Notes

- Always use `global $product;`
- Use `$product` methods instead of raw post data
- You now control **100% UI/UX**

---

# 🎯 2. Display Product Data

---

## 🧠 Definition

WooCommerce stores product data inside the **WC_Product object**

---

## ✅ Common Product Methods

```php
$product->get_id();
$product->get_name();
$product->get_price();
$product->get_price_html();
$product->get_regular_price();
$product->get_sale_price();
$product->get_short_description();
$product->get_average_rating();
$product->get_rating_count();
```

---

## 🖼️ Product Image

```php
$product->get_image();
```

---

## 🏷️ Product Categories

```php
echo wc_get_product_category_list($product->get_id());
```

---

## 🧾 Custom Meta Fields

### ✅ Definition

Custom fields stored in database (via ACF or manually)

```php
$custom_value = get_post_meta($product->get_id(), '_my_custom_field', true);
echo $custom_value;
```

---

## ⚠️ Best Practice

```php
$product->get_id();
```

✔ Use this instead of:

```php
get_the_ID();
```

---

# 🛒 3. Add to Cart System

---

## 🧠 Definition

Adding products to cart can be done:

- **Traditional (page reload)**
- **AJAX (no reload)** ✅ recommended

---

# ✅ OPTION A — Built-in WooCommerce Button (Easy)

```php
echo apply_filters(
    'woocommerce_loop_add_to_cart_link',
    sprintf(
        '<a href="%s"
            data-quantity="1"
            class="button add_to_cart_button ajax_add_to_cart"
            data-product_id="%s">%s</a>',
        esc_url($product->add_to_cart_url()),
        esc_attr($product->get_id()),
        esc_html($product->add_to_cart_text())
    ),
    $product
);
```

---

## ⚡ Features

- Supports AJAX automatically
- Minimal setup
- Uses WooCommerce core system

---

# 🚀 OPTION B — Custom AJAX Add to Cart

---

## 🧩 Step 1: Button

```html
<button class="custom-add-to-cart" data-id="<?php echo $product->get_id(); ?>">
  Add to Cart
</button>
```

---

## 🧩 Step 2: JavaScript (AJAX)

```javascript
jQuery(document).on("click", ".custom-add-to-cart", function (e) {
  e.preventDefault();

  let product_id = jQuery(this).data("id");

  jQuery.ajax({
    url: wc_add_to_cart_params.ajax_url,
    type: "POST",
    data: {
      action: "woocommerce_ajax_add_to_cart",
      product_id: product_id,
      quantity: 1,
    },
    success: function (response) {
      if (response.error) return;

      jQuery(document.body).trigger("added_to_cart", [
        response.fragments,
        response.cart_hash,
      ]);
    },
  });
});
```

---

## 🧩 Step 3: PHP AJAX Handler

```php
add_action('wp_ajax_woocommerce_ajax_add_to_cart', 'custom_ajax_add_to_cart');
add_action('wp_ajax_nopriv_woocommerce_ajax_add_to_cart', 'custom_ajax_add_to_cart');

function custom_ajax_add_to_cart() {
    $product_id = intval($_POST['product_id']);

    WC()->cart->add_to_cart($product_id);

    WC_AJAX::get_refreshed_fragments();

    wp_die();
}
```

---

# 🔄 4. Update Cart Icon (Fragments)

---

## 🧠 Definition

WooCommerce uses **fragments** to update parts of the UI (like cart count) without reloading.

---

## ✅ Cart Count Update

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

## ⚡ Result

- Cart updates instantly
- No page reload
- Works with AJAX

---

# 🧠 Final Strategy

---

## 🏗️ Architecture Idea

You are building:

> **Custom WooCommerce Frontend System**

---

## 🎯 Best Approach

1. Start with:
   - Custom loop
   - Built-in add-to-cart

2. Upgrade to:
   - Custom AJAX system
   - Dynamic UI updates

---

## 💰 Freelance Positioning

Sell this as:

- Custom WooCommerce UI
- Conversion optimized product layout
- Fast AJAX-based shop system

---

# 🚀 Next Step (Optional)

If you want, I can help you build:

- 🔹 Reusable product card component
- 🔹 Clean theme folder structure
- 🔹 Turn this into a plugin
- 🔹 Fiverr gig based on this

Just tell me 👍
