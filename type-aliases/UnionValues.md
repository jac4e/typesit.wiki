[**typesit**](../README.md)

***

[typesit](../globals.md) / UnionValues

# Type Alias: UnionValues\<Type\>

> **UnionValues**\<`Type`\> = `Type` *extends* `Type` ? `Type`\[keyof `Type`\] : `never`

Defined in: [src/index.ts:57](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/index.ts#L57)

Extracts all possible values from a union type as a union of value types

## Type Parameters

### Type

`Type`

The union type to extract values from
