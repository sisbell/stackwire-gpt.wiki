A ChatGPT plugin server hosts a set of web-based endpoints that ChatGPT can query to obtain information not in its general knowledge base. This may be customer specific or company specific data. The endpoints may return structured data like JSON or XML. Or the endpoints may return text information in a non-structured format.

# Writing Prompts
The Official Plugin documentation states

```
Just like with prompting other language models,you will want to  
test out multiple prompts and descriptions to see what works best.
```

ChatGPT UI will 
use the _description_for_model_ field as a prompt. This instructs ChatGPT on how to use your plugin.
You can also include information such as the max number of tokens, temperature or other parameters. 
These should be considered hints, not strict rules that ChatGPT will follow.


```json
{
    "schema_version": "v1",
    "name_for_human": "TODO Plugin (no auth)",
    "name_for_model": "todo",
    "description_for_human": "Plugin for managing a TODO list, you can add, remove and view your TODOs.",
    "description_for_model": "Plugin for managing a TODO list, you can add, remove and view your TODOs.",
    "auth": {
      "type": "none"
    },
    "api": {
      "type": "openapi",
      "url": "http://localhost:5003/openapi.yaml",
      "is_user_authenticated": false
    },
    "logo_url": "http://localhost:5003/logo.png",
    "contact_email": "legal@example.com",
    "legal_info_url": "http://example.com/legal"
  }
  
```

The other place for a prompt is the OpenAPI file. The documentation states

```
When a query is run in ChatGPT, it will look at the description that is defined 
in the info section to determine if the plugin is relevant for the user query.
```


```yaml
openapi: 3.0.1
info:
  title: TODO Plugin
  description: A plugin that allows the user to create and manage a TODO list using ChatGPT. If you do not...
  version: 'v1'
```

# Plugin Sever
## Starting Server

To start a mocked instance of the plugin server
```
air plugin
```
or to start a specific server add the _serverId_ option

```
air plugin --serverId todo-json
```
A typical startup will display the locations of the manifest, logo and api spec. It will also
give you the mocked registered endpoints.
```
Setting up plugin server: todo-json
http://localhost:5003
http://localhost:5003/.well-known/ai-plugin.json
http://localhost:5003/openapi.yaml
http://localhost:5003/logo.png

Registering endpoints
GET - http://localhost:5003/todos/mike
GET - http://localhost:5003/todos/global
GET - http://localhost:5003/todos/user

Listening on localhost:5003
```

The server will also display the requests that are being made by the ChatGPT UI.

```yaml
2023-05-14 09:11:44.549720 Request: GET - /.well-known/ai-plugin.json
2023-05-14 09:12:01.330307 Request: GET - /openapi.yaml
2023-05-14 09:12:06.046786 Request: GET - /logo.png
2023-05-14 09:12:09.434501 Request: GET - /todos/mike
	Using response file responses/todos-mike.json
```
## Modify Mock Responses
You can modify any of the mocked response data without restarting the server. For example, you could change
_todos-mike.json_

```json
{
  "todos": [
    "Clean out a septic tank",
    "Repair a broken sewer pipe",
    "Collect roadkill for disposal",
    "Assist in bee hive relocation",
    "Service a grease trap at a restaurant"
  ]
}
```
to 
```json
{
  "todos": [
    "Assist in cleaning an old coal mine",
    "Help with bat guano collection for fertilizer production",
    "Participate in the maintenance of sewage pipes",
    "Assist in the demolition and removal of a decommissioned ship",
    "Join a crew for the day to clean and maintain a city landfill site"
  ]
}
```
## Refresh Plugin Configuration
You can also modify the following files without shutting down the server. However,
you will need to refresh the plugin within the ChatGPT UI.
* descriptions.txt
* manifest.prompt
* ai-plugin.json
* openapi.yaml

When you toggle the plugin off then on, you will see that ChatGPT UI re-queries
your plugin manifest. This will allow you to change the prompt without shutting
down your server. Note that ChatGPT did not query for your new _openapi.yaml_ file.

```
2023-05-14 10:32:42.873090 Request: OPTIONS - /.well-known/ai-plugin.json
2023-05-14 10:32:42.889322 Request: GET - /.well-known/ai-plugin.json
```

To refresh the OpenAPI specification, you will need to go to the plugin store and
install a new plugin. You will need to do this anytime you change the API endpoints
or modify descriptions.

```
2023-05-14 10:47:08.654847 Request: OPTIONS - /.well-known/ai-plugin.json
2023-05-14 10:47:08.659211 Request: GET - /.well-known/ai-plugin.json
2023-05-14 10:47:08.668514 Request: OPTIONS - /openapi.yaml
2023-05-14 10:47:08.673227 Request: GET - /openapi.yaml
```




