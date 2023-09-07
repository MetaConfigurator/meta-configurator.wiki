ConfigAssistant supports JSON schema version 2020-12, altough our GUI editor does not fully support all keywords of this draft. 
This table shows the support status for all keywords.
Not that we use ajv for schema validation, so for the validation part, all keywords are fully supported.

| Keyword              | Support status | Remarks                                            |
|----------------------|----------------|----------------------------------------------------|
| $ref                 | partial        | no support for references to URLs or local files   |
| $anchor              | not supported  |                                                    |
| $dynamicRef          | not supported  |                                                    |
| $dynamicAnchor       | not supported  |                                                    |
| $comment             | full           | part of the tooltip                                |
| prefixItems          | not supported  |                                                    |
| items                | full           |                                                    |
| contains             | full           | only relevant for schema validation                |
| additionalProperties | full           |                                                    |
| properties           | full           |                                                    |
| patternProperties    | full           |                                                    |
| dependentSchemas     | full           |                                                    | 
| propertyNames        | full           | only used in schema validation                     |
| if                   | full           |                                                    |
| then                 | full           |                                                    |
| else                 | full           |                                                    |
| allOf                | partial        | merging allfs is limited to some keywords          |
| anyOf                |                |                                                    |
| oneOf                |                |                                                    |
| not                  | not supported  |                                                    |  
| unevaluatedItems     | not supported  |                                                    |
| unevaluatedProperties | not supported |                                                    |
| type                 | full           |                                                    |
| const                | full           |                                                    |
| enum                 | full           |                                                    |
| multipleOf           | full           |                                                    |
| maximum              | full           |                                                    |
| exclusiveMaximum     | full           |                                                    |
| minimum              | full           |                                                    |
| exclusiveMinimum     | full           |                                                    |
| maxLength            | full           |                                                    |
| minLength            | full           |                                                    |
| pattern              | full           |                                                    |
| maxItems             | full           |                                                    |
| minItems             | full           | only relevant for schema validation                |
| uniqueItems          | full           | only relevant for schema validation                |
| maxContains          | full           | only relevant for schema validation                |     
| minContains          | full           | only relevant for schema validation                |
| maxProperties        | full           |                                                    |
| minProperties        | full           | only relevant for schema validation                |
| required             | full           |                                                    |
| dependentRequired    | full           |                                                    |
| title                | full           |                                                    |
| description          | full           |                                                    |
| default              | full           |                                                    |
| deprecated           | full           |                                                    |
| readOnly             | not supported  | usually not relevant for editing files             |
| writeOnly            | not supported  | usually not relevant for editing files             |
| examples             | full           |                                                    |
| format               | partial        | no format specific gui elements                    |
| contentEncoding      | not supported  |                                                    |
| contentMediaType     | not supported  | only schema validation                             |
| contentSchema        | not supported  | only schema validation                             |
| dependencies         | not supported  | deprecated in draft 2020-12, will not be supported |
| $recursiveAnchor     | not supported  | deprecated in draft 2020-12, will not be supported |
| $recursiveRef        | not supported  | deprecated in draft 2020-12, will not be supported |
