# Level 1: Basics

We consider a feature done, if
- the GUI editor supports it
- the text editor supports it
- we documented it

## 1 Level 1: Basics

Our tool should support all simple types of JSON schema.

### 1.1 Strings

> The string type is used for strings of text. It may contain Unicode characters.

```JSON
{ "type": "string" }
```

**GUI representation**: A text field

### 1.2 Number

> The number type is used for any numeric type, either integers or floating point numbers.

```JSON
{ "type": "number" }
```

**GUI representation**: A text field that only allows entering floating point numbers. May have buttons to increment and decrement.

### 1.3 Integer

> The integer type is used for integral numbers. JSON does not have distinct types for integers and floating-point values. Therefore, the presence or absence of a decimal point is not enough to distinguish between integers and non-integers. For example, 1 and 1.0 are two ways to represent the same value in JSON. JSON Schema considers that value an integer no matter which representation was used.

```JSON
{ "type": "integer" }
```
**GUI representation**: A text field that only allows entering integers. Should have buttons to increment and decrement.

### 1.4 Boolean

> The boolean type matches only two special values: true and false. Note that values that evaluate to true or false, such as 1 and 0, are not accepted by the schema.

```JSON
{ "type": "boolean" }
```
**GUI representation**: There are several possibilities
- toggle 
- checkbox 
- combobox with true / false

### 1.5 Null

> When a schema specifies a type of null, it has only one acceptable value: null. It’s important to remember that in JSON, null isn’t equivalent to something being absent. See [Required Properties](https://json-schema.org/understanding-json-schema/reference/object.html#required) for an example.
```JSON
{ "type": "null" }
```
**GUI representation**: a non editable text field containing "null"

### 1.6 Absence of values

> By default, the properties defined by the properties keyword are not required.

There is a difference between values being "null" or absent in a JSON document. 

**GUI representation**: It should be recognizable if a value is absent in comparison to it being empty or null. This could be done by putting gray text "*no value*". It should also be possible to remove values in the GUI, e.g., with an `x` button on the right side of the field.

### 1.7 Name of the property

The name of the property is shown in GUI

```JSON
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "email": { "type": "string" },
    "address": { "type": "string" }
  }
}
```

In this example, `name`, `email`, `address` should be used as captions for the input fields.

### 1.8 Display basic JSON schema metadata

```JSON
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.com/product.schema.json",
  "title": "Product",
  "description": "A product in the catalog",
  "type": "object"
}
```

The GUI should display the title and description of the schema.

## Level 2

### 2.1 Arrays of simple types

```JSON
"tags": {
    "description": "Tags for the product",
    "type": "array",
    "items": {
        "type": "string"
    },
    "minItems": 1,
    "uniqueItems": true
}
```
GUI should support arrays of simple types. The simple types are represented with simple text fields so this should be done with a list of simple text fields

### 2.2 Objects

### 2.3 Arrays of any type

### 
