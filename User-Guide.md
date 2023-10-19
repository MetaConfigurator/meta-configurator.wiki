This user guide provides an basic overview of our tool.

You can check our our web playground at [this link](https://paulbredl.github.io/meta-configurator/)

There you can select a schema of your choice. 
Note that we currently only support schemas using the newest draft 2020-12, but if you use an older draft, you can still try to make it work by just switching the version in the `$schema` field.

<img width="1000" alt="Dialog" src="https://github.com/PaulBredl/config-assistant/assets/129445010/5f40be01-d53b-4cc5-98c8-7a83dc065f3a">

If you want to change your schema at a later point, you can go to the schema editor and click on the folder icon.

<img width="1000" alt="schemeditor Topmenubar" src="https://github.com/PaulBredl/config-assistant/assets/129445010/589dbbb4-55e9-42ad-8078-e2ea9349713c">

Based on the schema you selected, the GUI of the file editor is generated.
For example, if you choose the 'Self-Driving Vehicle' schema from our examples, you will find all the properties defined by the schema in the GUI panel of the file editor.

<img width="1000" alt="Assisting GUI" src="https://github.com/PaulBredl/config-assistant/assets/129445010/19ea4683-c385-41d6-b2ea-064897f29c04">

If you modify data using the GUI panel, you can observe the changes in the file on the left-hand side in the code editor.

<img width="1000" alt="example" src="https://github.com/PaulBredl/config-assistant/assets/129445010/7c066e23-9942-4ccb-bf69-076537f0ed3e">

The GUI panel on the right hand side will ensure that your file is a valid according to the schema you chose.
If any schema violations occur, the errors will be highlighted.

To modify the schema, you can edit or create the schema in the Schema Editor.
Checkout [the JSON schema documentation](https://json-schema.org) to learn about JSON schema and how to use it. 
If you switch back to the File Editor after making changes, you will see those changes reflected in the GUI editor.

<img width="1000" alt="adding prop" src="https://github.com/PaulBredl/config-assistant/assets/129445010/83eac81f-7cb1-41c8-96df-474145c4f738">
<img width="1000" alt="effect" src="https://github.com/PaulBredl/config-assistant/assets/129445010/a8fd6ff0-86fc-4adf-9dfe-c46da4f8ab94">

You can also explore the 'Settings' view to configure preferences, such as data format (JSON or YAML), maximum depth, font size, and more.










