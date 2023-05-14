A ChatGPT plugin server hosts a set of web-based endpoints that ChatGPT can query to obtain information not in its general knowledge base. This may be customer specific or company specific data. The endpoints may return structured data like JSON or XML. Or the endpoints may return text information in a non-structured format.

# Project Structure

The project.yaml file (see below) shows the configuration for two different plugin servers. The first server is called todo-json. It returns responses in JSON format. 

The mocked requests are configured with
* **path**: the relative path of the request.
* **method**: the HTTP method for the mocked response. This can be get, post, put or delete.
* **response**: this points to a file containing the mocked content. It will read this file from the filesystem and return to ChatGPT
* **contentType**: the content-type header returned to the caller. By default, this is "application/json". Use this field if you need to change the default.

```yaml
---
projectName: plugin-quickstart
projectVersion: '1.0'
projectType: plugin
pluginServers:
  - serverId: todo-json
    # mocked requests
    requests:
      - path: "/todos/mike"
        method: get
        response: responses/todos-mike.json # returns the content of this file
      - path: "/todos/global"
        method: get
        response: responses/todos-global.json
      - path: "/todos/user"
        method: get
        response: responses/todos-global.json
    resources:
      logo: resources/logo.png
      api: resources/openapi.yaml
      manifest: resources/ai-plugin.json
    configuration:
      manifestPrompt: manifest.prompt # The prompt for plugin manifest
      apiDescription: description.txt # The openapi description

  # Changes content type to text, adds a different user for testing
  - serverId: todo-text
    requests:
      - path: "/todos/kaleb"
        method: get
        contentType: text/plain
        response: responses/todos-kaleb.text
      - path: "/todos/global"
        contentType: text/plain
        method: get
        response: responses/todos-global.text
      - path: "/todos/user"
        contentType: text/plain
        method: get
        response: responses/todos-global.text
    resources:
      logo: resources/logo.png
      api: resources/openapi.yaml
      manifest: resources/ai-plugin.json
    configuration:
      prompt: manifest.prompt
      apiDescription: description.txt
      showHttpHeaders: true # Show http headers in logs

```

# Prompts and Descriptions
The Official Plugin documentation states

```
Just like with prompting other language models,you will want to  
test out multiple prompts and descriptions to see what works best.
```

This tool is designed to allow rapid prototyping and testing of prompts and descriptions. 

First, let look at the  _project.yaml_ file. It configures the _manifestPrompt_ field to be the contents of the _manifest.prompt_ file and the the _apiDescription_ to be the contents of the _description.txt_ file.

```yaml
---
projectName: plugin-quickstart
projectVersion: '1.0'
pluginServers:
  - serverId: todo-json
    configuration:
      manifestPrompt: manifest.prompt # The prompt for plugin manifest
      apiDescription: description.txt # The openapi description
```

## Plugin Prompt
Let's take a look at how prompts work. Prompts are contained in the _description_for_model_ field of the plugin manifest. ChatGPT UI will 
use the _description_for_model_ field as a prompt. This instructs ChatGPT on how to use your plugin.
You can also include information such as the max number of tokens, temperature or other parameters. These should be considered hints, not strict rules that ChatGPT will follow.

Given the potentially large size of a prompt, it's not convenient to modify the manifest. It's better to use a variable ${manifestPrompt} as the value for the _description_for_model_ field. This also has an advantage of being able to reuse the plugin manifest file, while merely configuring the project to use a different prompt file.

```
{
    "schema_version": "v1",
    "name_for_human": "TODO Plugin (no auth)",
    "name_for_model": "todo",
    "description_for_human": "Plugin for managing a TODO list, you can add, remove and view your TODOs.",
    "description_for_model": "${manifestPrompt}",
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

If the content of our prompt file is

```
A plugin that allows the user to create and manage a TODO list using ChatGPT.
If you do not know the user's username, ask them first before making queries to the plugin.
Otherwise, use the username global
```
then at runtime, it will return to ChatGPT as

```json
{
    "schema_version": "v1",
    "name_for_human": "TODO Plugin (no auth)",
    "name_for_model": "todo",
    "description_for_human": "Plugin for managing a TODO list, you can add, remove and view your TODOs.",
    "description_for_model": "A plugin that allows the user to create and manage a TODO list using ChatGPT. If you do not know the user's username, ask them first before making queries to the plugin. Otherwise, use the username global",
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
## Plugin Description
The OpenAPI spec file contains the descriptions of the plugin and of all its endpoints. This file is how ChatGPT learns how to use your API.
The documentation states

```
When a query is run in ChatGPT, it will look at the description that is defined 
in the info section to determine if the plugin is relevant for the user query.
```

The plugin description looks like the following. Note that during the server runtime _${apiDescription}_ will include the contents of
the  _description.txt_ file. 

```yaml
openapi: 3.0.1
info:
  title: TODO Plugin
  description: ${apiDescription}
  version: 'v1'
```

The default _description.txt_ file content is:
```
A plugin that allows the user to create and manage a TODO list using ChatGPT.
```
During runtime when ChatGPT queries your plugin the spec file will look like:

```yaml
openapi: 3.0.1
info:
  title: TODO Plugin
  description: A plugin that allows the user to create and manage a TODO list using ChatGPT.
  version: 'v1'

```
If you want to change the description just modify the _description.txt_ file

# Plugin Sever
## Starting Local Server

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
You can also modify the following files without shutting down the server. To refresh, just create a new Chat. ChatGPT UI will query your
your plugin manifest again

* manifest.prompt
* ai-plugin.json

```
2023-05-14 10:32:42.873090 Request: OPTIONS - /.well-known/ai-plugin.json
2023-05-14 10:32:42.889322 Request: GET - /.well-known/ai-plugin.json
```

To refresh the OpenAPI specification, you will need to go to the plugin store and
install a new plugin. You will need to do this anytime you change the API endpoints, 
specifically anytime you change the following files:

* openapi.yaml
* descriptions.txt

You will see the following sequence of calls to your local plugin server.
```
2023-05-14 10:47:08.654847 Request: OPTIONS - /.well-known/ai-plugin.json
2023-05-14 10:47:08.659211 Request: GET - /.well-known/ai-plugin.json
2023-05-14 10:47:08.668514 Request: OPTIONS - /openapi.yaml
2023-05-14 10:47:08.673227 Request: GET - /openapi.yaml
```

# Installing a ChatGPT Plugin
Go to your ChatGPT UI and start a new chat. You will see that no plugins are installed.

<img width="535" alt="no-plugins" src="https://github.com/sisbell/stackwire-gpt/assets/64116/56d71806-483f-4fc2-86ab-d9a7cb840458">

Now click on "No plugins enabled" drop down. You will see a UI element to take you to the "Plugin Store". Press it.

<img width="672" alt="goto-plugin-store" src="https://github.com/sisbell/stackwire-gpt/assets/64116/be0bdd13-fbb4-4824-b26e-333dfdcbfbf7">

Click "Develop your own plugin"

<img width="1351" alt="plugin-store" src="https://github.com/sisbell/stackwire-gpt/assets/64116/9c711217-91e5-4709-806b-f63de1a133cd">

Enter the domain and port that is specified in your plugin manifest. Now press "Find manifest file"

<img width="776" alt="enter-website" src="https://github.com/sisbell/stackwire-gpt/assets/64116/a83aa9a8-2b35-4b0e-bb18-79b582a7f707">

If everything is ok, you should process to "found plugin" step (see below). Note the checkmarks next to "Validated manifest" and "Validated OpenAPI specs". If you were to receive a failure during this step it could be due to any of the following.
1. Failure of manifest or specs validation
2. Server is not running
3. CORS is not enabled on your server

<img width="828" alt="found-plugin" src="https://github.com/sisbell/stackwire-gpt/assets/64116/0d2d11eb-1446-4971-a2e5-4538bda54e5f">
 
After installing, you will be re-directed back to the main ChatGPT UI with a notice that the plugin is now enabled.
<img width="1102" alt="plugin-installed" src="https://github.com/sisbell/stackwire-gpt/assets/64116/dc0c459f-928e-46e4-83ac-14f3f81cf0d2">

# Using the Plugin
Remember in the configuration we specified mike's todo list. So I just tell ChatGPT than I'm mike and it will pull the correct list.

<img width="589" alt="mike-todo-expanded" src="https://github.com/sisbell/stackwire-gpt/assets/64116/031f90ab-5dc5-47a9-b9e9-6b0d33f18f67">


