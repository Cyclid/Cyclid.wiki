Plugin configs provide a mechanism for Plugins to create & store their own configuration data without having to extend the core database schema, or have any knowledge at all of the underlying schema. Plugin configuration is specific to each organization, and each organization can have its own configuration for any given plugin.

The Plugin configuration also provides an API that can be used to get & set the configuration for each plugin.

## API

The plugin config API provides two endpoints: one to GET the plugin configuration, and one to PUT the plugin configuration. For example:
```
$ curl -u admin http://api.dev.cyclid.io/organizations/test/configs/api/github
{"id":1,"plugin":"github","version":"1.0.0","config":{"repository_tokens":[{"url":"http://github.com/example/Project","token":"abcdefg"},{"url":"http://github.com/example/Other","token":"uvwxyz"}],"hmac_secret":null},"organization_id":2,"schema":[{"name":"repository_tokens","type":"hash-list","description":"Repository OAuth tokens","default":[]},{"name":"hmac_secret","type":"string","description":"Github HMAC signing secret","default":null}]}
```
The data includes some metadata about the plugin, the configuration data itself and a schema.

## Configuration data schema

Because each plugin has its own configuration data, the data is stored as JSON in a single database TEXT column; this means the configuration data itself is effectively schemaless. In order to allow clients to understand the configuration data presented by the plugin, the plugin configuration also includes a schema which describes it. This data can be used by the client E.g. a web UI can use the schema data to generate a form that the user can modify.

```json
"schema" : [
   {
      "type" : "hash-list",
      "default" : [],
      "description" : "Repository OAuth tokens",
      "name" : "repository_tokens"
   },
   {
      "type" : "string",
      "default" : null,
      "name" : "hmac_secret",
      "description" : "Github HMAC signing secret"
   }
]
```
Each item in the schema data describes an entry in the configuration data:

* name : **Required** : The JSON key name.
* type : **Required** : The data type. This is not a direct mapping to the JSON data type (see below).
* description : **Required** : A human readable description of the configuration data.

Currently defined data types are:

* string : A single or multi-line string.
* integer : A whole number.
* boolean : A `true` or `false` value.
* list : A simple list (array) of items.
* hash-list : A list (array) of objects.

Other types may be added over time.