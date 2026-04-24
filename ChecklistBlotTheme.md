---
# 🧱 WooCommerce Block Theme Development (FSE) — Full Checklist
---

# 🎯 GOAL

> Build a **Block Theme (FSE)** with:

- Custom templates (no PHP templates like classic)
- Custom Gutenberg blocks
- WooCommerce integration (product grids, cart, etc.)
- AJAX-ready interactions

---

# ⚙️ 1. BLOCK THEME SETUP

---

## ✅ REQUIRED FILES

```bash
theme/
│
├── style.css
├── theme.json
├── functions.php
├── index.html
│
├── templates/
│   ├── index.html
│   ├── page.html
│   ├── single-product.html
│
├── parts/
│   ├── header.html
│   ├── footer.html
│
├── blocks/
│   ├── product-card/
│   ├── product-grid/
```

---

## ✅ DO

- Use `.html` templates (NOT `.php`)
- Use `theme.json` for styles/config
- Register block styles globally

---

## ❌ DON’T

- Don’t rely on PHP templates for layout
- Don’t mix classic theme structure

---

# 🎨 2. theme.json (VERY IMPORTANT)

---

## 🧠 Definition

Controls:

- Colors
- Typography
- Spacing
- Global styles

---

## ✅ Example

```json
{
  "version": 2,
  "settings": {
    "color": {
      "palette": [{ "name": "Primary", "slug": "primary", "color": "#111" }]
    }
  },
  "styles": {
    "typography": {
      "fontFamily": "sans-serif"
    }
  }
}
```

---

## ✅ DO

- Centralize styles here
- Use CSS variables from theme.json

---

## ❌ DON’T

- Don’t hardcode styles everywhere

---

# 🛍️ 3. WOOCOMMERCE BLOCK INTEGRATION

---

## 🧠 Key Idea

WooCommerce now supports:

- Product Grid Block
- Cart Block
- Checkout Block

---

## ✅ USE BUILT-IN BLOCKS FIRST

Examples:

- `woocommerce/product-collection`
- `woocommerce/cart`
- `woocommerce/checkout`

---

## ❌ DON’T

- Don’t rebuild everything from scratch
- Extend instead of replacing

---

# 🧩 4. CUSTOM BLOCK DEVELOPMENT

---

## 🧠 Definition

A **block** = reusable UI component built with:

- React (JS)
- WordPress Block API

---

## ✅ Create Block (Manual)

```bash
blocks/product-card/
├── block.json
├── edit.js
├── save.js
├── style.css
```

---

## 📄 block.json

```json
{
  "apiVersion": 2,
  "name": "custom/product-card",
  "title": "Product Card",
  "category": "widgets",
  "editorScript": "file:./index.js"
}
```

---

## 🧩 edit.js (Editor View)

```javascript
export default function Edit() {
  return <div>Product Card Block (Editor)</div>;
}
```

---

## 💾 save.js (Frontend)

```javascript
export default function save() {
  return <div className="product-card">Frontend Product</div>;
}
```

---

## ✅ DO

- Keep blocks small & reusable
- Separate logic per block

---

## ❌ DON’T

- Don’t create one giant block
- Don’t hardcode product data in JS

---

# 🔁 5. DYNAMIC BLOCK (IMPORTANT FOR WOO)

---

## 🧠 Definition

Dynamic block = rendered with PHP (needed for products)

---

## 📄 block.json

```json
{
  "name": "custom/product-grid",
  "render": "file:./render.php"
}
```

---

## 📄 render.php

```php
<?php

$args = [
    'post_type' => 'product',
    'posts_per_page' => 8,
];

$query = new WP_Query($args);

if ($query->have_posts()) {
    echo '<div class="product-grid">';

    while ($query->have_posts()) {
        $query->the_post();
        global $product;

        echo '<div class="product-card">';
        echo $product->get_image();
        echo '<h3>' . $product->get_name() . '</h3>';
        echo $product->get_price_html();
        echo '</div>';
    }

    echo '</div>';
}

wp_reset_postdata();
```

---

## ✅ DO

- Use dynamic blocks for WooCommerce
- Fetch products via PHP

---

## ❌ DON’T

- Don’t fetch products via REST unless needed
- Don’t overload frontend JS

---

# 🛒 6. ADD TO CART (BLOCK THEME WAY)

---

## ✅ OPTION 1 (BEST)

Use Woo block:

```html
<!-- wp:woocommerce/product-button /-->
```

---

## ✅ OPTION 2 (CUSTOM)

Inside `render.php`:

```php
echo sprintf(
    '<a href="%s" class="button add_to_cart_button ajax_add_to_cart" data-product_id="%s">Add to cart</a>',
    esc_url($product->add_to_cart_url()),
    esc_attr($product->get_id())
);
```

---

## ⚡ AJAX WORKS AUTOMATICALLY

---

## ❌ DON’T

- Don’t reinvent Woo AJAX unless needed

---

# 🔄 7. CART UPDATE (FRAGMENTS)

Same as classic:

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

# 🧩 8. TEMPLATE BUILDING (FSE)

---

## 📄 Example: templates/index.html

```html
<!-- wp:template-part {"slug":"header"} /-->

<!-- wp:group -->
<h1>All Products</h1>

<!-- wp:custom/product-grid /-->
<!-- /wp:group -->

<!-- wp:template-part {"slug":"footer"} /-->
```

---

## ✅ DO

- Compose UI using blocks
- Keep templates clean

---

## ❌ DON’T

- Don’t write logic in HTML templates

---

# ⚡ 9. PERFORMANCE

---

## ✅ DO

- Use server-rendered blocks
- Limit query size
- Cache queries if needed

---

## ❌ DON’T

- Don’t fetch too many products
- Don’t overload React

---

# 🔐 10. SECURITY

---

## ✅ DO

```php
intval($_GET['id']);
sanitize_text_field();
```

---

## ❌ DON’T

- Don’t trust block attributes blindly

---

# 🧪 11. TESTING

---

## CHECK

- Block renders correctly frontend
- WooCommerce compatibility
- Cart updates
- Mobile responsive

---

# 🚀 12. EXTRA FEATURES (HIGH VALUE)

---

## 🔥 Add custom blocks:

- Product Grid (with filters)
- Product Card
- AJAX Filter Block
- Quick View Block
- Wishlist Block

---

# 🎯 FINAL STRATEGY

---

## 🧠 Build THIS stack:

1. Product Grid Block (dynamic)
2. Product Card Block
3. Add-to-cart integration
4. Cart fragment update
5. Filters block

---

## 💰 SELL THIS AS:

> “Custom WooCommerce Block Theme with Dynamic Gutenberg Blocks & AJAX Cart”

---

# ⚠️ REALITY CHECK

👉 Block themes are:

- More powerful
- More future-proof
- But harder than classic themes

---

# 🚀 If you want next step

I can help you:

- Build your **first real block (step-by-step)**
- Create **production-ready architecture**
- Turn this into a **sellable product/plugin**
- Make a **premium Fiverr gig from it**

Just tell me 👍
