[**typesit**](../README.md)

***

[typesit](../globals.md) / ICartItem

# Interface: ICartItem

Defined in: [src/cart.ts:21](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/cart.ts#L21)

Represents a product in a shopping cart with quantity and calculated total.
Extends the base IProduct interface to include cart-specific information.

## Extends

- [`IProduct`](../type-aliases/IProduct.md)

## Properties

### amount

> **amount**: `bigint`

Defined in: [src/cart.ts:23](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/cart.ts#L23)

Quantity of this product in the cart

***

### category

> **category**: [`ProductCategories`](../enumerations/ProductCategories.md)

Defined in: [src/product.ts:119](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L119)

Product category for organization and filtering

#### Inherited from

`IProduct.category`

***

### description?

> `optional` **description**: `string`

Defined in: [src/product.ts:125](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L125)

Optional detailed description of the product

#### Inherited from

`IProduct.description`

***

### id

> **id**: `string`

Defined in: [src/product.ts:116](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L116)

Unique identifier for the product

#### Inherited from

`IProduct.id`

***

### image?

> `optional` **image**: `string`

Defined in: [src/product.ts:128](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L128)

Optional URL or path to product image

#### Inherited from

`IProduct.image`

***

### name

> **name**: `string`

Defined in: [src/product.ts:122](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L122)

Human-readable product name

#### Inherited from

`IProduct.name`

***

### order?

> `optional` **order**: `object`

Defined in: [src/product.ts:148](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L148)

Order product properties for supplier-managed items

#### current

> **current**: `bigint`

Current number of pre-orders (calculated from pre-order ledger)

#### minimum

> **minimum**: `bigint`

Minimum quantity required to place an order with supplier

#### supplier

> **supplier**: `string`

Name of the supplier providing this product

#### Inherited from

`IProduct.order`

***

### price

> **price**: `bigint`

Defined in: [src/product.ts:131](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L131)

Sale price in smallest currency unit (e.g., cents)

#### Inherited from

`IProduct.price`

***

### stock?

> `optional` **stock**: `bigint`

Defined in: [src/product.ts:160](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L160)

Stock product properties - just the current stock level

#### Inherited from

`IProduct.stock`

***

### total

> **total**: `bigint`

Defined in: [src/cart.ts:25](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/cart.ts#L25)

Total cost for this item (price * amount)

***

### type

> **type**: [`ProductTypes`](../enumerations/ProductTypes.md)

Defined in: [src/product.ts:134](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L134)

Product type determining inventory management strategy

#### Inherited from

`IProduct.type`
