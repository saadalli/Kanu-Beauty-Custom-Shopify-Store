# Product Description Section Usage

## How to Use

Add this snippet to your product page template (e.g., `main-product.liquid` or `product.liquid`):

```liquid
{% render 'product-description-section', product: product %}
```

## Example Usage in main-product.liquid

You can add it as a custom_liquid block or directly in the template:

```liquid
{%- when 'custom_liquid' -%}
  {% if block.settings.custom_liquid contains 'product-description-section' %}
    {% render 'product-description-section', product: product %}
  {% else %}
    {{ block.settings.custom_liquid }}
  {% endif %}
```

Or add it directly after the product info section:

```liquid
<div class="product-description-wrapper">
  {% render 'product-description-section', product: product %}
</div>
```

## Dynamic Content via Metafields (Optional)

The snippet supports dynamic content through Shopify metafields:

1. **Product Description**: `product.metafields.custom.product_description`
2. **Made With Ingredients**: `product.metafields.custom.made_with_ingredients` (JSON array)
3. **How to Use**: `product.metafields.custom.how_to_use`
4. **Full Ingredients List**: `product.metafields.custom.full_ingredients_list`

If metafields are not set, it will use the default content matching your screenshot.

## Styling

The snippet includes all necessary CSS inline. The design matches:
- Background: #fbfcfc
- Text color: #333
- Heading size: 1.25rem, weight 600
- Body text: 1rem, weight 400
- Proper spacing and alignment

## Sections Included

1. **Shipping Banner**: "Free shipping • Easy returns • Secure checkout"
2. **Product Description**: Main product description text
3. **Made with**: List of key ingredients with benefits
4. **How to use**: Usage instructions
5. **Ingredients**: Full scientific ingredient list
