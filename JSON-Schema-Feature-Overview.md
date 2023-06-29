# JSON schema feature overview

## Table with features

| Level            | Feature                    | Difficulty | Priority | GUI component    | type        | Other requirements                                 | 
|:-----------------|----------------------------|------------|----------|------------------|-------------|----------------------------------------------------|
| 1 Simple         | 1.1 String                 | Easy       | High     | text field       | string      |                                                    |
|                  | 1.2 Number                 | Easy       | High     | numeric field    | number      |                                                    |
|                  | 1.3 Integer                | Easy       | High     | numeric field    | integer     |                                                    |
|                  | 1.4 Boolean                | Easy       | High     | toggle/checkbox  | boolean     |                                                    |
|                  | 1.5 Null                   | Easy       | High     | constant field   | null        |                                                    |
|   [x]               | 1.6 Name                   | Easy       | High     | all              | all         | name of properties is shown                        |
|                  | 1.7 Metadata               | Easy       | Medium   | top of gui       |             | metadata like schema description is shown          |
|                  | 1.8 Descriptions           | Medium     | High     | all              | all         | property descriptions are shown                    |
| 2 Basic          | 2.1 Absence                | Medium     | Medium   | all              | all         | absence of value is visible, values can be removed |
|                  | 2.2 Objects                | Medium     | High     | sub table        | object      |                                                    |
|                  | 2.3 Arrays                 | Medium     | High     | list of fields   | array       | array of objects is supported                      |
|                  | 2.4 const                  | Easy       | Medium   | constant field   | all         |                                                    |
|                  | 2.5 enum                   | Easy       | High     | combobox         | all         |                                                    |
|                  | 2.6 examples               | Easy       | High     | placeholder      | all         | use examples for autocomplete and in new files     |
|                  | 2.7 default                | Easy       | High     | tooltip          | all         | default value is displayed in some way             |
|                  | 2.8 union types            | Hard       | High     | combobox (?)     | all         |                                                    |
|                  | 2.9 deprecated             | Easy       | Low      | tooltip          | all         | deprecated fields should be hidden by default      |
| 3 Constraints    | 3.1 string length          | Easy       | High     | text field       | string      |                                                    |
|                  | 3.2 pattern                | Easy       | High     | text field       | string      | Required pattern is shown and validated            |
|                  | 3.3 number range           | Easy       | High     | numeric field    | number, int | Number field is limited by the range               |
|                  | 3.4 multiple of            | Easy       | Medium   | numeric field    | number, int | numeric field in-/decrements with the multiple     |
|                  | 3.5 required properties    | Medium     | High     | sub table        | object      | marked with *                                      |
|                  | 3.6 array size             | Easy       | High     | list of fields   | array       | adding/removing items is limited                   |
|                  | 3.7 unique items           | Easy       | Low      | list of fields   | array       | Duplicates are marked as errors                    |
|                  | 3.8 contains               | Medium     | Low      | list of fields   | array       |                                                    |
|                  | 3.9 additional properties  | Medium     | High     | sub table        | object      | additional key/value pairs is possible             |
|                  | 3.10 object size           | Medium     | Low      | sub table        | object      | adding/removing items is limited                   |
| 4 String formats | 4.1 date-time              | Easy       | High     | date-time picker | string      |                                                    |
|                  | 4.2 time                   | Easy       | Medium   | time picker      | string      |                                                    |
|                  | 4.3 date                   | Easy       | Medium   | date picker      | string      |                                                    |
|                  | 4.4 duration               | Medium     | Low      | duration picker  | string      |                                                    |
|                  | 4.5 email/idn-email        | Easy       | Medium   | email field      | string      | Error on invalid email                             |
|                  | 4.6 URIs                   | Easy       | Medium   | text field       | string      | Error on invalid URI                               |
|                  | 4.7 other string formats   | Medium     | Low      | text field       | string      | error if does not match format                     |
| 5 Composition    | 5.1 allOf                  | Medium     | High     | sub table (?)    | all         |                                                    |
|                  | 5.2 anyOf                  | Hard       | High     | checkboxes       | all         |                                                    |
|                  | 5.3 oneOf                  | Hard       | High     | radio buttons    | all         |                                                    |
|                  | 5.4 not                    | Medium     | Low      | not possible     | ?           |                                                    |
|                  | 5.5 if/then/else           | Hard       | Medium   | none             | all         |                                                    |
| 6 References     | 6.1 $ref                   | Hard       | High     | none             | all         | References to other schemas work                   |
| 7 Advanced       | 7.1 dependent schemas      | Hard       | Low      | none             | all         |                                                    |
|                  | 7.2 content/media encoding | Easy       | Low      | none             | all         | Displayed as meta information                      |
|                  | 7.3 content/media type     | Easy       | Low      | none             | all         | Displayed as meta information                      |
|                  | 7.4 unevaluated properties | Medium     | Low      | sub table        | object      | useful for "inheritance"                           |
|                  | 7.5 unevaluated items      | Medium     | Low      | list of fields   | array       |                                                    |
|                  | 7.6 property names         | Easy       | Low      | sub table        | object      |                                                    |
|                  | 7.7 pattern properties     | Hard       | Low      | sub table        | object      |                                                    |
|                  | 7.8 prefix items           | Medium     | Low      | list of fields   | array       | tuples                                             |
|                  | 7.9 anchors                | Hard       | Medium   | none             | all         |                                                    |

## Level 1: Basics

Our tool should support all simple types of JSON schema.

### 1.1 Strings

> The string type is used for strings of text. It may contain Unicode characters.

```JSON
{
  "type": "string"
}
```

**GUI representation**: A text field

### 1.2 Number

> The number type is used for any numeric type, either integers or floating point numbers.

```JSON
{
  "type": "number"
}
```

**GUI representation**: A text field that only allows entering floating point numbers. May have buttons to increment and
decrement.

### 1.3 Integer

> The integer type is used for integral numbers. JSON does not have distinct types for integers and floating-point
> values. Therefore, the presence or absence of a decimal point is not enough to distinguish between integers and
> non-integers. For example, 1 and 1.0 are two ways to represent the same value in JSON. JSON Schema considers that value
> an integer no matter which representation was used.

```JSON
{
  "type": "integer"
}
```

**GUI representation**: A text field that only allows entering integers. Should have buttons to increment and decrement.

### 1.4 Boolean

> The boolean type matches only two special values: true and false. Note that values that evaluate to true or false,
> such as 1 and 0, are not accepted by the schema.

```JSON
{
  "type": "boolean"
}
```

**GUI representation**: There are several possibilities

- toggle
- checkbox
- combobox with true / false

### 1.5 Null

> When a schema specifies a type of null, it has only one acceptable value: null. It’s important to remember that in
> JSON, null isn’t equivalent to something being absent.
> See [Required Properties](https://json-schema.org/understanding-json-schema/reference/object.html#required) for an
> example.

```JSON
{
  "type": "null"
}
```

This type is usually used in combination with other types, e.g. `{"type": ["string", "null"]}` to allow a field to be
nullable.
**GUI representation**: a non-editable text field containing "null"

### 1.6 Name of the property

The name of the property is shown in GUI

```JSON
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "email": {
      "type": "string"
    },
    "address": {
      "type": "string"
    }
  }
}
```

In this example, `name`, `email`, `address` should be used as captions for the input fields.

### 1.7 Display basic JSON schema metadata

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

### 1.8 Descriptions

> The description can be used to decorate a user interface with information about the data produced by this user
> interface. A title will preferably be short, whereas a description will provide explanation about the purpose of the
> instance described by this schema.

```JSON
{
  "type": "string",
  "description": "The unique identifier for a product",
  "title": "Product identifier"
}
```

If title is given, it should be used as caption for the input field instead of the property name.
If description is given, it should be shown as a tooltip.

## Level 2

### 2.1 Absence of values

> By default, the properties defined by the properties keyword are not required.

There is a difference between values being "null" or an empty string or absent in a JSON document.
If a value is absent, it should be shown differently in the GUI. For example, the field should be grayed out.
There should be a way to set a value to absent in the GUI, for example by having a small x button next to the field.

```JSON
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "email": {
      "type": "string"
    },
    "address": {
      "type": "string"
    }
  }
}
```

In this example,

```JSON
{
  "name": "John Doe"
}
```

would be a valid document for this schema. The `email` and `address` properties are absent.

### 2.2 Objects

> The object type is used for objects in JSON. An object consists of an unordered collection of zero or more name/value
> pairs.

```JSON
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "email": {
      "type": "string"
    },
    "address": {
      "type": "string"
    }
  }
}
```

Objects should be shown in the GUI as tables for the key value pairs. Sub-objects should be shown as nested tables,
which are collapsed by default.
When it is collapsed, it should show a summary of the sub-object, e.g. the number of properties.

### 2.3 Arrays

> Arrays are used for ordered elements. In JSON, each element in an array may be of a different type.

```JSON
{
  "tags": {
    "description": "Tags for the product",
    "type": "array",
    "items": {
      "type": "string"
    }
  }
}
```

Arrays of simple types should be shown as a list of input fields. They should be collapsed by default.
When it is collapsed, it should show the array in default JSON notation, e.g. `["tag1", "tag2"]`.
When it is expanded, it should show the array as a list of input fields.
You should be able to add and remove elements from the array.

Arrays of objects and arrays are more complex. The existing elements should be collapsed and a summary should be
shown. Below should be a template of the complex type for adding new elements.
When clicking on an existing element, it should be expanded and editable.

### 2.4 const

> The const keyword is used to restrict a value to a single value.

```JSON
{
  "properties": {
    "country": {
      "const": "United States of America"
    }
  }
}
```

In this example, the `country` property should be shown as a non-editable text field containing "United States of
America".
However, if the property is not required, it should be possible to set it to absent.

### 2.5 enum

> The enum keyword is used to restrict a value to a fixed set of values. It must be an array with at least one element,
> where each element is unique.

```JSON
{
  "properties": {
    "country": {
      "enum": [
        "United States of America",
        "Canada",
        "Netherlands"
      ]
    }
  }
}
```

In this example, the `country` property should be shown as a combobox with the three options.
Enums are not limited to strings. They can also be any other type. For simple types, the combobox should be used.
For complex types, a list of radio buttons should be used. However, this is of lower priority.

### 2.6 examples

> The examples keyword is a place to provide an array of examples that validate against the schema.
> This isn’t used for validation, but may help with explaining the effect and purpose of the schema to a reader.
> Each entry should validate against the schema in which it resides, but that isn’t strictly required.
> There is no need to duplicate the default value in the examples array, since default will be treated as another
> example.

```JSON
{
  "type": "string",
  "examples": [
    "hello world",
    "foo bar"
  ]
}
```

The examples should be used for placeholders or autocomplete suggestions in input fields of simple types.
Examples can also be used for generating a starting point for a new document for the user.
Additionally, we could have an "info" button next to the input field, which popups a dialog with all the
metadata of the schema, including the examples.

### 2.7 default

> The default keyword specifies a default value.
> This value is not used to fill in missing values during the validation process.
> Non-validation tools such as documentation generators or form generators may use this value to give hints to users
> about how to use a value.
> However, default is typically used to express that if a value is missing, then the value is semantically the same as
> if the value was present with the default value.
> The value of default should validate against the schema in which it resides, but that isn’t required.

```JSON
{
  "type": "boolean",
  "default": true
}
```

The default can be treated as an example if no examples are given.
The information about the default value should be shown in the GUI in some way.
One way would be the metadata dialog mentioned in the previous section.

### 2.8 union types

A schema can have multiple types. For example, a property can be a string or an integer.

```JSON
{
  "type": [
    "string",
    "integer"
  ]
}
```

A way to handle this would be to have a combobox besides the text field where you can select the type you want.
There are some special cases that we should consider:

#### 2.8.1 null

```JSON
{
  "type": [
    "string",
    "null"
  ]
}
```

This means a property can be a string or null. We can consider representing this in a special way in the GUI.

#### 2.8.2 array

```JSON
{
  "type": [
    "string",
    "array"
  ],
  "items": {
    "type": "string"
  }
}
```

This means a property can be a string or an array of strings.
Here we might have the default text field for entering the property but also a button to add an items below it,
so it becomes an array of strings.

#### 2.8.3 No type

```JSON
{
  "properties": {
    "someProperty": {
      "description": "Some property that can be of any type",
      "examples": [
        "hello world",
        42,
        true,
        null,
        {
          "foo": "bar"
        },
        [
          "foo",
          "bar"
        ]
      ]
    }
  }
}
```

A remark about the JSON schema specification: the `type` keyword not a required keyword.
If it is not given, the property can be of any type, i.e., a union of all types.

### 2.9 deprecated

> The deprecated keyword is a boolean that indicates that the instance value the keyword applies to should not be used and may be removed in the future.

```JSON
{
  "type": "string",
  "deprecated": true
}
```

The text field not be shown if the deprecated field is not given in the data (and it is not required).
If the deprecated field is given, the text field should be shown but marked as deprecated (e.g., grayed out).

## Level 3

### 3.1 string length

> The length of a string can be constrained using the minLength and maxLength keywords. For both keywords, the value
> must be a non-negative number.

```JSON
{
  "type": "string",
  "minLength": 2,
  "maxLength": 10
}
```

The text field should be marked as an error (red) when the length of the string is not within the given range.
We can also consider limiting the number of characters that can be entered in the text field, this might be unintuitive
though.

### 3.2 string pattern

> The pattern keyword is used to restrict a string to a particular regular expression

```JSON
{
  "type": "string",
  "pattern": "^[a-zA-Z0-9]+$"
}
```

The text field should be marked as an error (red) when the string does not match the given pattern.

### 3.3 number range

> Ranges of numbers are specified using a combination of the `minimum` and `maximum` keywords,
> (or `exclusiveMinimum` and `exclusiveMaximum` for expressing exclusive range).

```JSON
{
  "type": "number",
  "minimum": 0,
  "maximum": 100
}
```

The input field should be marked as an error (red) when the number is not within the given range.
If we have buttons to increase and decrease the number, they should be disabled when the number is at the minimum or
maximum.
We can consider switching to slider when both minimum and maximum are given and the range is not too large.
This, however, might be unintuitive.

Note: In older versions of the JSON schema specification, the `exclusiveMinimum` and `exclusiveMaximum` work
differently.
There they are boolean values, that indicate whether minimum and maximum are exclusive of the value.
We might want to support this as well, as it is still used in some schemas.

### 3.4 number multiple

> Numbers can be restricted to a multiple of a given number, using the multipleOf keyword. It may be set to any positive
> number.

```JSON
{
  "type": "number",
  "multipleOf": 2
}
```

The input field should be marked as an error (red) when the number is not a multiple of the given number.
If we have buttons to increase and decrease the number, they should increase or decrease by the given number
or to the closest multiple of the given input.

### 3.5 required properties

> By default, the properties defined by the properties keyword are not required.
> However, one can provide a list of required properties using the required keyword.
> The required keyword takes an array of zero or more strings. Each of these strings must be unique.

```JSON
{
  "type": "object",
  "properties": {
    "foo": {
      "type": "string"
    },
    "bar": {
      "type": "number"
    }
  },
  "required": [
    "foo"
  ]
}
```

The properties that are required should be marked as required in the GUI, e.g., by adding a red asterisk next to the
property name.
Absent required properties should be marked as an error (red).

In the schema configurator GUI, this handling of required properties is not very intuitive.
We might consider having a checkbox next to each property, which indicates whether it is required or not.

### 3.6 array size

> The length of the array can be specified using the minItems and maxItems keywords.
> The value of each keyword must be a non-negative number.
> These keywords work whether doing list validation or Tuple validation.

```JSON
{
  "type": "array",
  "items": {
    "type": "string"
  },
  "minItems": 1,
  "maxItems": 10
}
```

The array should be marked as an error (red) when the length of the array is not within the given range.
If `maxItems` is given, the button to add items should be disabled when the maximum number of items is reached.
Ìf `minItems` is given, the button to remove items should be disabled when the minimum number of items is reached.

### 3.7 unique items

> A schema can ensure that each of the items in an array is unique. Simply set the uniqueItems keyword to true.

```JSON
{
  "type": "array",
  "items": {
    "type": "string"
  },
  "uniqueItems": true
}
```

The double items should be marked as an error (red).

### 3.8 contains

> While the `items` schema must be valid for every item in the array, the `contains` schema only needs to validate
> against one or more items in the array.

```JSON
{
  "type": "array",
  "items": {
    "type": "string"
  },
  "contains": {
    "type": "string",
    "pattern": "^[a-zA-Z0-9]+$"
  }
}
```

In this example, the array must contain at least one string that only contains alphanumeric characters with a length of
at least 1.

The array should be marked as an error (red) when it does not contain an item that matches the given schema.

### 3.9 additional properties

> The additionalProperties keyword is used to control the handling of extra stuff, that is, properties whose names
> are not listed in the properties keyword or match any of the regular expressions in the patternProperties keyword.
> By default any additional properties are allowed.

```JSON
{
  "type": "object",
  "properties": {
    "foo": {
      "type": "string"
    }
  },
  "additionalProperties": false
}
```

In this example, it is not allowed to add additional properties to the object.

If `additionalProperties` is true, we should have a button at the bottom of the object to add additional properties.
If `additionalProperties` is false, we should not have this button.
If `additionalProperties` is an object, we should have a button at the bottom of the object to add additional
properties.
For the additional properties we generate the GUI elements in the same way as for the properties in the `properties`
object.

```JSON
{
  "type": "object",
  "additionalProperties": {
    "type": "number"
  }
}
```

This basically represents a dictionary with string keys and number values.

### 3.10 object (dictionary) size

> The number of properties on an object can be restricted using the minProperties and maxProperties keywords.
> Each of these must be a non-negative integer.

```JSON
{
  "type": "object",
  "minProperties": 1,
  "maxProperties": 10
}
```

The object should be marked as an error (red) when the number of properties is not within the given range.
If `maxProperties` is given, the button to add properties should be disabled when the maximum number of properties is
reached.
Ìf `minProperties` is given, the button to remove properties should be disabled when the minimum number of properties is
reached.

## Level 4: String formats

### 4.1 date-time

> Date and time together, for example, 2018-11-13T20:20:39+00:00

```JSON
{
  "type": "string",
  "format": "date-time",
  "examples": [
    "2018-11-13T20:20:39+00:00"
  ]
}
```

The input field should be a date-time picker.

### 4.2 time

> A time for example, 20:20:39+00:00

```JSON
{
  "type": "string",
  "format": "time",
  "examples": [
    "20:20:39+00:00"
  ]
}
```

The input field should be a time picker.

### 4.3 date

> A date for example, 2018-11-13

```JSON
{
  "type": "string",
  "format": "date",
  "examples": [
    "2018-11-13"
  ]
}
```

The input field should be a date picker.

### 4.4 duration

> A duration as defined by the ISO 8601 ABNF for “duration”. For example, P3D expresses a duration of 3 days.

```JSON
{
"type": "string",
  "format": "duration",
  "examples": [
    "P3D",
    "P3DT12H30M5S"
  ]
}
```

The input field should be a duration picker.

### 4.5 email

There exist two email formats: `email` and `idn-email`. For both exist regular expressions to validate against,
so we treat this the same as having a pattern property.

### 4.6 URIs

There exist several URI formats: `uri`, `uri-reference`, `iri`, `iri-reference`, `uri-template`, `uuid`.

For all of these exist regular expressions to validate against, so we treat this the same as having a pattern property.

### 4.7 other formats

There are several other string formats, e.g., `hostname`, `ipv4`, `ipv6`, `json-pointer`, `relative-json-pointer`,
`regex`. 
For all of them we just show errors in red, if the string does not match the format.





## Level 5: Composition and conditional sub-schemas

### 5.1 allOf

> To validate against allOf, the given data must be valid against all of the given subschemas.

This is usually used with references to other schemas.

```JSON
{
  "allOf": [
    {
      "$ref": "#/definitions/foo"
    },
    {
      "$ref": "#/definitions/bar"
    }
  ]
}
```

In the GUI we simply show the GUI elements for all the referenced schemas.

### 5.2 anyOf

> To validate against anyOf, the given data must be valid against any (one or more) of the given subschemas.

```JSON
{
  "anyOf": [
    {
      "type": "string",
      "maxLength": 5
    },
    {
      "type": "number",
      "minimum": 0
    }
  ]
}
```

This is very complex to implement in the GUI. 
The most generic way would be to add checkboxes for each of the sub-schemas. 
This might not be very user-friendly, especially if the sub-schemas don't have a title or description.
If the sub-schemas have a title or description, we could use these as labels for the checkboxes.
Otherwise, we have to generate a title or description from the schema itself.

For both `oneOf` and `anyOf` we should [factor out the common properties](https://json-schema.org/understanding-json-schema/reference/combining.html#factoring-schemas).
Also, we might differentiate whether `anyOf` and `oneOf` are used on a simple type (e.g., `string`) or on an object.
For simple types we might treat it similar like union types.

### 5.3 oneOf

> To validate against oneOf, the given data must be valid against exactly one of the given subschemas.

```JSON
{
  "oneOf": [
    {
      "type": "number",
      "multipleOf": 5
    },
    {
      "type": "number",
      "multipleOf": 3
    }
  ]
}
```

This is also very complex to implement in the GUI.
Similar to `anyOf`, but we use radio buttons instead of checkboxes.

### 5.4 not

> The not keyword declares that an instance validates if it doesn’t validate against the given subschema.

```JSON
{
  "not": {
    "type": "string",
    "maxLength": 5
  }
}
```

This is basically impossible to implement in the GUI. We just show errors if the data is not valid.


### 5.5 if-then-else

>The if, then and else keywords allow the application of a subschema based on the outcome of another schema, much like 
> the if/then/else constructs you’ve probably seen in traditional programming languages.
> If `if` is valid, `then` must also be valid (and `else` is ignored.) If `if` is invalid, `else` must also be valid (and `then` is ignored).

```JSON
{
  "if": {
    "properties": {
      "foo": {
        "const": "foo"
      }
    },
    "required": [
      "foo"
    ]
  },
  "then": {
    "properties": {
      "bar": {
        "type": "string"
      }
    }
  },
  "else": {
    "properties": {
      "bar": {
        "const": "bar"
      }
    }
  }
}
```

This is also quite complex to implement in the GUI.
We need to calculate the effective, current schema depending on the data.
Then we need to show the GUI elements for the effective schema.


## Level 6: References

Json schema supports references to other schemas. This way, you can reuse schemas and compose them together.
References can lead to other schemas in the same file, or in other files.
This way you can define reusable types.

```json
{
  "definitions": {
    "address": {
      "type": "object",
      "properties": {
        "street_address": {
          "type": "string"
        },
        "city": {
          "type": "string"
        },
        "state": {
          "type": "string"
        }
      },
      "required": [
        "street_address",
        "city",
        "state"
      ]
    }
  },
  "type": "object",
  "properties": {
    "billing_address": {
      "$ref": "#/definitions/address"
    },
    "shipping_address": {
      "$ref": "#/definitions/address"
    }
  }
}
```

### Dynamic references

References can be dynamic. This is useful to build schemas from other schemas.

The JSON schema meta schema uses this. An explanation can be found [here](https://stackoverflow.com/questions/69728686/explanation-of-dynamicref-dynamicanchor-in-json-schema-as-opposed-to-ref-and)

This does not influence the GUI, but we still need to support it.

## Level 7: Advanced features

There are several advanced features in JSON schema, which I suggest we should only support if we have the time
and if we see a need for it. This includes:

- Tuples, i.e., arrays with a fixed number of elements. Uses the `prefixItems` property.
- Pattern properties, i.e., properties with a name that matches a regular expression. Uses the `patternProperties` property.
- Dependent required properties, i.e., properties that are required if another property is present. Uses the `dependentRequired` property.
- Dependent schemas, i.e., schemas that are used if another property is present. Uses the `dependentSchemas` property.
  - Dependent required properties and dependent schemas can also be done with `if-then-else`.
- Additional meta information like `readOnly`, `writeOnly`, `contentEncoding`, `contentMediaType`, `contentSchema`. Mostly used in API context.

## Example with all features

Here is an example of a JSON schema using many of the features:

```json
{
  "$schema": "http://json-schema.org/draft-2020-12/schema",
  "$id": "https://example.com/person.schema.json",
  "title": "Person",
  "description": "A person",
  "type": "object",
  "properties": {
    "name": {
      "description": "Name of the person",
      "type": "string",
      "examples": [
        "John Doe"
      ]
    },
    "age": {
      "type": "integer",
      "minimum": 0,
      "description": "Age in years",
      "examples": [
        42
      ]
    },
    "email": {
      "type": "string",
      "format": "email",
      "description": "Email address",
      "examples": [
        "john@gmail.com"
      ]
    },
    "address": {
      "$ref": "https://example.com/address.schema.json"
    },
    "phoneNumbers": {
      "type": "array",
      "items": {
        "type": "string",
        "pattern": "^[+][0-9]{1,3} [0-9]{3} [0-9]{6,}$"
      },
      "contains": {
        "type": "string",
        "pattern": "^[+]49 [0-9]{3} [0-9]{6,}$",
        "description": "Contains at least one German phone number"
      },
      "minItems": 1,
      "uniqueItems": true,
      "description": "List of phone numbers",
      "examples": [
        [
          "+49 123 456789",
          "+49 987 654321"
        ]
      ]
    },
    "favoriteColor": {
      "type": "string",
      "enum": [
        "red",
        "green",
        "blue"
      ],
      "description": "Favorite color",
      "examples": [
        "red"
      ]
    },
    "tShirtSize": {
      "description": "T-shirt size",
      "oneOf": [
        {
          "type": "string",
          "description": "T-shirt size in letters",
          "enum": [
            "S",
            "M",
            "L",
            "XL"
          ]
        },
        {
          "type": "number",
          "description": "T-shirt size in numbers",
          "minimum": 0,
          "maximum": 100
        }
      ],
      "examples": [
        "M",
        42
      ]
    },
    "passPortNumber": {
      "type": "string",
      "pattern": "^[A-Z]{2}[0-9]{7}$",
      "description": "Passport number",
      "examples": [
        "DE1234567"
      ]
    },
    "animals": {
      "type": "object",
      "description": "Animals",
      "$comment": "This is a dictionary of animals",
      "additionalProperties": {
        "type": "string",
        "enum": [
          "dog",
          "cat",
          "bird"
        ]
      },
      "maxProperties": 10,
      "examples": [
        {
          "Fido": "dog",
          "Felix": "cat"
        }
      ]
    }
  },
  "required": [
    "name",
    "age",
    "phoneNumbers"
  ],
  "additionalProperties": false,
  "if": {
    "properties": {
      "age": {
        "minimum": 18
      }
    },
    "required": [
      "age"
    ]
  },
  "then": {
    "required": [
      "passPortNumber"
    ]
  },
  "else": {
    "required": [
      "favoriteColor"
    ]
  }
}
```
