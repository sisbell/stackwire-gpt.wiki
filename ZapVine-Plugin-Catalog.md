This plugin runs locally on your device and allows you to discover ChatGPT Plugins.

# Install Dart And Stackwire gpt tool
Make sure your have Dart installed. Follow the instructions, in the link below.

https://dart.dev/get-dart

After installation of Dart, you can install the gpt program with the following command

> dart pub global activate gpt

# Create a Plugin Catalog
Next we are going to generate a Plugin Catalog
> air genp

Choose ZapVine Plugin Catalog

<img width="270" alt="arch-plugin" src="https://github.com/sisbell/stackwire-gpt/assets/64116/3068decf-6159-4e78-a74f-a33c80813a9e">

This generates a project with the following structure. This is a complete local ChatGPT Plugin. The default port is 5003. The
_catalog.json_ file is what the local plugin server will deliver to the ChatGPT UI.

<img width="441" alt="plugin-catalog" src="https://github.com/sisbell/stackwire-gpt/assets/64116/623765db-d349-4665-90fe-822348204637">

# Running the ZapVine Plugin Catalog

Make sure you change your directory to the project. And then run

> air plugin

You will see the plugin come up, including the catalog.json

<img width="409" alt="plugin-startup" src="https://github.com/sisbell/stackwire-gpt/assets/64116/30f62a00-aa1c-477f-878f-12ecb868aab8">

# Install the Plugin
Follow the following steps for installation

## Goto Plugin Store
<img width="515" alt="PluginsBeta" src="https://github.com/sisbell/stackwire-gpt/assets/64116/f284e531-c20c-49e0-a732-09f7845cbd29">

## Develop Plugin
Choose "Develop your own plugin"

<img width="1303" alt="DevelopPlugin" src="https://github.com/sisbell/stackwire-gpt/assets/64116/d1e48375-55f5-4a30-8481-cc92f19d1498">

## Find Manifest on Localhost
Since we are running locally, just enter local host with the port

<img width="847" alt="EnterPlugin" src="https://github.com/sisbell/stackwire-gpt/assets/64116/d7db4eaa-eae7-4de1-820a-c5ff1e1e01d1">

## Install Plugin
<img width="923" alt="FoundPlugin" src="https://github.com/sisbell/stackwire-gpt/assets/64116/ae34a12b-6ef8-42ca-80e2-6c49bf86478c">

## Ready to Use Plugin
<img width="812" alt="PluginInstalled" src="https://github.com/sisbell/stackwire-gpt/assets/64116/ce30ca7b-2cb2-42eb-88a3-882ca403b9aa">

