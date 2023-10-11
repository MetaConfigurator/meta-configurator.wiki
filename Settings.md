# Settings

_MetaConfigurator settings_

Type: `object`

<i id="">path: #</i>

&#36;schema: [https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)

This schema <u>does not</u> accept additional properties.

**_Properties_**

 - <b id="#/properties/dataFormat">dataFormat</b>
	 - _The data format to use for the configuration files._
	 - Type: `string`
	 - <i id="/properties/dataFormat">path: #/properties/dataFormat</i>
	 - The value is restricted to the following: 
		 1. _"json"_
		 2. _"yaml"_
	 - Default: _"json"_
 - <b id="#/properties/guiEditorOnRightSide">guiEditorOnRightSide</b>
	 - _If enabled, the GUI editor will be on the right side and the code editor on the left. Otherwise, it will be the opposite way._
	 - Type: `boolean`
	 - <i id="/properties/guiEditorOnRightSide">path: #/properties/guiEditorOnRightSide</i>
	 - Default: _true_
 - <b id="#/properties/codeEditor">codeEditor</b>
	 - _Settings of the code editor._
	 - Type: `object`
	 - <i id="/properties/codeEditor">path: #/properties/codeEditor</i>
	 - **_Properties_**
		 - <b id="#/properties/codeEditor/properties/fontSize">fontSize</b>
			 - _The font size of the code editor._
			 - Type: `integer`
			 - <i id="/properties/codeEditor/properties/fontSize">path: #/properties/codeEditor/properties/fontSize</i>
			 - Default: `14`
			 - Range: between 10 and 40
 - <b id="#/properties/guiEditor">guiEditor</b>
	 - _GUI Editor related settings belong here._
	 - Type: `object`
	 - <i id="/properties/guiEditor">path: #/properties/guiEditor</i>
	 - This schema <u>does not</u> accept additional properties.
	 - **_Properties_**
		 - <b id="#/properties/guiEditor/properties/maximumDepth">maximumDepth</b>
			 - _The maximum depth of the GUI editor. If the depth of the configuration object is higher, the GUI editor will not show the deeper levels, but they can be navigated by clicking on the property name_
			 - Type: `integer`
			 - <i id="/properties/guiEditor/properties/maximumDepth">path: #/properties/guiEditor/properties/maximumDepth</i>
			 - Default: `5`
			 - Range: between 1 and 20
		 - <b id="#/properties/guiEditor/properties/propertySorting">propertySorting</b>
			 - _The sorting of the properties in the GUI editor. If set to 'priorityOrder', the order will be required properties first, then optional properties, then additional and pattern properties and finally deprecated properties. If set to 'dataOrder', the properties will be displayed in the order they are in the configuration object. If set to 'schemaOrder', the properties will be sorted according to the order in the schema._
			 - Type: `string`
			 - <i id="/properties/guiEditor/properties/propertySorting">path: #/properties/guiEditor/properties/propertySorting</i>
			 - The value is restricted to the following: 
				 1. _"priorityOrder"_
				 2. _"schemaOrder"_
				 3. _"dataOrder"_
			 - Default: _"schemaOrder"_
 - <b id="#/properties/debuggingActive">debuggingActive</b>
	 - _If enabled, the internal application state is shown._
	 - Type: `boolean`
	 - <i id="/properties/debuggingActive">path: #/properties/debuggingActive</i>
	 - Default: _false_

_Generated with [json-schema-md-doc](https://brianwendt.github.io/json-schema-md-doc/)_