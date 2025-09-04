[**typesit**](../README.md)

***

[typesit](../globals.md) / UnionKeys

# Type Alias: UnionKeys\<Type\>

> **UnionKeys**\<`Type`\> = `Type` *extends* `Type` ? keyof `Type` : `never`

Defined in: [src/index.ts:51](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/index.ts#L51)

Extracts all possible keys from a union type as a union of key types

## Type Parameters

### Type

`Type`

The union type to extract keys from
