The Azure Functions VS Code Extension provides an integrated experience within Visual Studio Code to create function apps, add functions to those apps, run and debug locally, as well as publish to Azure. You can do most things with simple commands or menus.

In order to try the extension, follow the instructions below.

## Prerequisites

Please install the following: 

+ [Azure Functions Extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) version 0.11.0 or later
   
   Enable the following [user setting](https://code.visualstudio.com/docs/getstarted/settings): 
   
   ```VS Code preview
   "azureFunctions.enablePython": true  
   ```

+ [Python Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) version 2018.8.0 or later

+ [Azure Functions Core Tools](https://docs.microsoft.com/en-us/azure/azure-functions/functions-run-local) version 2.0.3 or later

## Get Started

Follow [the instructions here](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code#create-an-azure-functions-project) to start developing. (Note that the article uses `JavaScript` as an example but you can follow the same steps to develop using `Python`.)

For publishing to Azure, you will need to sign up for the linux functions private preview [here](https://github.com/Azure/Azure-Functions/wiki/Azure-Functions-on-Linux-Preview).

## Give Feedback

VS Code developer experience for Python Functions is currently in preview. Please feel free to [file issues or leave comments](https://github.com/Microsoft/vscode-azurefunctions/issues/new) on any of the features and design patterns. We look forward to your feedback. 

	