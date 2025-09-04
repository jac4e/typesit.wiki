[**typesit**](../README.md)

***

[typesit](../globals.md) / ProductCategories

# Enumeration: ProductCategories

Defined in: [src/product.ts:46](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L46)

Enumeration of product categories for organizational purposes.

Categories help organize products into logical groups for easier browsing,
inventory management, and reporting. Each product must belong to exactly
one category.

## Example

```typescript
const product: IProduct = {
  // ...other properties
  category: ProductCategories.Food,
};

// Filtering products by category
const foodProducts = products.filter(p => p.category === ProductCategories.Food);
```

## Enumeration Members

### Clothing

> **Clothing**: `"clothing"`

Defined in: [src/product.ts:54](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L54)

Clothing items including apparel, accessories, and uniforms

***

### Drinks

> **Drinks**: `"drinks"`

Defined in: [src/product.ts:51](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L51)

Beverages including soft drinks, coffee, and specialty drinks

***

### Food

> **Food**: `"food"`

Defined in: [src/product.ts:48](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L48)

Food items including snacks, meals, and ingredients

***

### Merch

> **Merch**: `"merch"`

Defined in: [src/product.ts:57](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L57)

Merchandise including branded items, collectibles, and promotional materials

***

### Other

> **Other**: `"other"`

Defined in: [src/product.ts:60](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L60)

Miscellaneous items that don't fit other categories
