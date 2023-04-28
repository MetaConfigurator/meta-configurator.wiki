# JSON schema

JSON Schema is a vocabulary that allows you to validate, annotate, and manipulate JSON documents. It is used to define the structure, content, and semantics of a JSON document, and it provides a way to validate that a given JSON document is valid against a given schema. JSON Schema is also a powerful tool for data modeling, enabling developers to define the structure of their data and ensure that it is consistent and valid.

[JSON Schema](https://json-schema.org/)

In depth tutorial can be found here: 

[Understanding JSON Schema — Understanding JSON Schema 2020-12 documentation](https://json-schema.org/understanding-json-schema/)

## Why JSON Schema for YAML?

JSON is a subset of YAML, meaning that **all JSON documents are valid YAML documents**, and any valid YAML document can be converted into a valid JSON document. This means that any JSON Schema can be used to validate a YAML document, providing a flexible and powerful way to ensure that a YAML document is valid and conforms to a given set of rules. Additionally, using JSON Schema for YAML provides an easy way to map JSON objects to YAML objects, allowing developers to use the same schemas for both formats.

## So how does it work?

Example JSON schema for a pet configuration, written in YAML:

```yaml
title: Pet configuration
description: An example model for pets

# this is a link to the meta model (so the model, that defines json schema)
# could be replaced if we want to create a modified metamodel
$schema: 'https://json-schema.org/draft/2020-12/schema' 

# unique identifier for the schema 
# useful to identify schemas and could be used if we implement a kind of schema sharing
$id: 'https://example.com/product.schema.yml' 

type: object 
properties:
  name:
    type: string
  age:
    type: number
  breed:
    type: string
  color:
    type: string
required: # which properties cannot be ommitted?
  - name
  - age
```

An example pet instance that is valid according to the above model:

```yaml
name: Fluffy
age: 4
breed: Labrador
color: Brown
```



## Pros of Using JSON Schema for YAML

- It is very powerful, has a lot of features
    - Even conditions
- The basics are quite simple
- It is pretty established (it seems like)
  - A lot of tools provide a json schema file for their config files
- There are libraries
    - There many UI generators already, see
    
    [https://json-schema.org/implementations.html#web-ui-generation](https://json-schema.org/implementations.html#web-ui-generation)
    

## Cons of Using JSON Schema for YAML

- It is very powerful, so
    - Can be difficult to learn and understand.
    - Can be difficult to implement all features (we might omit some of them)
- There are some yaml feature that cannot be expressed:
    - For example flow or block style of arrays
    - Failsafe tags
    
    ```yaml
    someProperty: !!str 2020-02-01 # !!str means that it should not be parsed as a date 
    ```
- We probably will have to setup a meta schema ourselves (the official one doesn't really fit our purpose)   
- It can take time to set up and configure a valid JSON Schema for a YAML document. (but that holds for every schema)

## Extensions

- There is an extension specifically for YAML:
    
    [YAML Schema — ASDF Standard 1.5.0 documentation](https://asdf-standard.readthedocs.io/en/1.5.0/schemas/yaml_schema.html)
    
    I don’t know if we need that, seems only nice to have
    
- We could build our own extension if necessary.
- The OpenAPI schema definition is an extension of JSON schema
    - Allows to define if a number is a long, float, etc.
    - Allows to define how xml representation should look like
    - Some more features
    - Uses an old version of json schema, doesn’t support many of the features
    - **Markdown support** which would be nice for our GUI

# Type Schema

# Apache Avro
**A data serialization system**

Avro is an open source project that provides data serialization and data exchange services for Apache Hadoop.With the serialization service, programs can efficiently serialize data into files or into messages.Avro handles schema changes like missing fields, added fields and changed fields; as a result, old programs can read new data and new programs can read old data. 

Apache Avro is a compact binary data serialization format providing varied data structures. Avro uses JSON notation schemas to serialize/deserialize data. Avro data is stored in a container file (an .avro file) and its schema (the .avsc file) is stored with the data file.

### Avro Schemas

Avro depends heavily on its schema. It allows every data to be written with no prior knowledge of the schema. It serializes fast and the resulting serialized data is lesser in size. Schema is stored along with the Avro data in a file for any further processing.

These schemas describe the following details −
- type of file (record by default)
- location of record
- name of the record
- fields in the record with their corresponding data types

### General Working of Avro
- **Step 1** − Create schemas. Here you need to design Avro schema according to your data.
- **Step 2** − Read the schemas into your program. It is done in two ways −
  - [By Generating a Class Corresponding to Schema](https://www.tutorialspoint.com/avro/serialization_by_generating_class.htm) − Compile the schema using Avro. This generates a class file corresponding to the schema
  - [By Using Parsers Library](https://www.tutorialspoint.com/avro/serialization_using_parsers.htm) − You can directly read the schema using parsers library.
- **Step 3** − Serialize the data using the serialization API provided for Avro, which is found in the package org.apache.avro.specific.
- **Step 4** − Deserialize the data using deserialization API provided for Avro, which is found in the package org.apache.avro.specific.

 ### Creating Avro Schemas
The Avro schema is created in JavaScript Object Notation (JSON) document format.It is created in one of the following ways −
- A JSON string
- A JSON object
- A JSON array

**Example − The following example shows a schema**

```json
{
   "type" : "record",
   "namespace" : "Uni_Stuttgart",
   "name" : "Student",
   "fields" : [
      { "name" : "Name" , "type" : "string" },
      { "name" : "Age" , "type" : "int" }
   ]
}
```
### Data Types of Avro: 

**Primitive Data Types.**       
- null                      
- integer
- long
- float
- double
- bytes
- string

**Complex Data Types.**
- Records 
- Enums 
- Arrays 
- Maps 
- Unions
- Fixed



### Pros of Apache Avro

- The data storage is compact and efficient. Avro stores both the data definition and the data together in one message or file.
- Avro is robust support for data schemas that change over time — often called schema evolution.
- Avro store serialized values in binary format using less space. These values are stored without any metadata.
- Remote procedure call (RPC).

### Cons of Apache Avro
- Potentially slower serialization.
- In order to read/write data, need a schema.

### Some Research Papers:

- [Apache Avro](https://link.springer.com/chapter/10.1007/978-1-4842-2199-0_7)
- [Performance evaluation of object serialization libraries in XML, JSON and binary formats](https://ieeexplore.ieee.org/abstract/document/6215346)

