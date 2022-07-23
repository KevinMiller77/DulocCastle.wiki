# Swift Types and Structures to ASN.1 Map

## Preface

This library supports Swift Encoding and Decoding into/from ASN.1 binary objects.

Below is the map of ASN.1 tag types to native Swift types

## Primitive Types
| ASN.1 Type | Swift Type |
| ---------- | ---------- |
| EOC | EOC struct * |
| Null | nil |
| Boolean | Bool |
| Int | Int32 |
| Enum | Int32 |
| Real | Float|

\* Custom type defined by our library collapsible to Swift "Encodable & Decodable"

## Constructed Structures