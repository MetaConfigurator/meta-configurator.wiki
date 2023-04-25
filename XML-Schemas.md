# XML Schema Definition (XSD)

XML documents always need to be well-formed (e.g. follow the XML syntax and some standards). If, additionally, a XSD is defined, in order to be valid, an XML document needs to adhere to the schema defined by that XSD. Summary of XSD:

- XSD uses XML syntax
- Hierarchical structure
- Elements are either xsd:element (some known base type), complexType (if it contains sub-elements) or of simpleType (a restricted version of a base type)
- complexType has nested elements using either "sequence" (order of entries matters), "all" (order does not matter), "choice" (one of a set of entries), or "repeatable" (contains nested complex entry like sequence, choice, etc. but this time the entries can occur multiple times)
- simpleType allows restricting base types in various complex ways, such as allowing only some patterns of strings or numbers
- XML attributes are supported too and can be defined using the xsd:attribute tag

Note that XSD supports very complex file structures and it might be difficult to support all of that by our GUI.

Note also that one big difference between XML and YAML/JSON is that, while both support tree-like-structures, XML also supports element attributes. If people would define their file SCHEMA in XML but would modify JSON files, the attribute part would become useless. Additionally, YAML easier to read and modify by humans than XML and the format that we choose for our GUI is the schema that our users would also have to work with. Therefore, we should consider choosing some schema format and also language that is easy to work with for users.

According to the concept that we have one single source of truth in our code that contains the user data, and we can just plug in different components, such as a "Raw YAML config view" or a "Quick Edit GUI", it might be an option for us to start with one "Quick Edit GUI" that uses some YAML schema and still add another "Quick Edit GUI" component that uses XML schema later. 

# Document Type Definitions (DTD)

Is an older format and has been replaced by XSD. Not of interest for us but mentioned here for the sake of completeness.