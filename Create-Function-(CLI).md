## Prerequisites 

- [Python 3.6](https://www.python.org/downloads/)
- [Azure Functions Core Tools](https://github.com/Azure/azure-functions-core-tools#installing)

## Work in a virtual environment
We require you to use a [virtual environment](https://docs.python.org/3/library/venv.html) for your Python Function App. To create and activate a virtual environment, run the following commands in your terminal window or command prompt - 

```bash
# 1. Create a venv to use
python3.6 -m venv env

# 2. Activate

## For Bash
source env/bin/activate

## For cmd
env\Scripts\activate.bat

## For powershell
.\env\Scripts\activate.ps1
```

## Create a local Functions project
When running locally, a Functions project is a directory that has the files [host.json](https://github.com/MicrosoftDocs/azure-docs/blob/master/articles/azure-functions/functions-host-json.md) and [local.settings.json](https://github.com/MicrosoftDocs/azure-docs/blob/master/articles/azure-functions/functions-run-local.md#local-settings-file). This directory is the equivalent of a function app in Azure. To learn more about the Azure Functions folder structure, see the [Azure Functions developers guide](https://github.com/MicrosoftDocs/azure-docs/blob/master/articles/azure-functions/functions-reference.md#folder-structure).

In the terminal window or from a command prompt, run the following command to create the project and local Git repository:

```bash
(env) func init MyFunctionProj --worker-runtime python
```
The output looks like the following example:
```bash
Installing wheel package
Installing azure-functions (dev) package
Running pip freeze
Writing .gitignore
Writing host.json
Writing local.settings.json
Writing /Users/asavaritayal/MyFunctionProj/.vscode/extensions.json
Initialized empty Git repository in /Users/asavaritayal/MyFunctionProj/.git/
```

To create the project without a local Git repository, use the `--no-source-control [-n]` option.

Now, change directory to your functions project folder. 
```bash
(env) cd MyFunctionProj
```

## Create a function

To create a function, run the following command:

```bash
(env) func new
```

You'll be prompted to pick a template and enter a name for your function.

## Install and use packages

To use third party modules or Python libraries within your code, `pip install` them to your environment. Example - 
```bash
# Install using pip
(env) pip install requests
```

Once the package is installed, you can simply `import` it to use in the Python function.
```Python
# __init__.py
import requests
```

## Use bindings

- HTTP and Webhook triggers don't require any additional setup. 

- Blob, Timer and Queue bindings require a storage account. To connect your storage account, obtain the connection string and use it to set the value of `AzureWebJobsStorage` as an environment variable. 

- To use the Cosmos DB binding, install the extension using the command below:
  ```bash
  func extensions install --package Microsoft.Azure.WebJobs.Extensions.CosmosDB --version 3.0.0-beta7
  ```

## Run functions locally

To run a Functions project, run the Functions host. The host enables triggers for all functions in the project:
```bash
(env) func host start
```

When the Functions host starts, it outputs the URL of HTTP-triggered functions:
```bash
Found the following functions:
Host.Functions.MyHttpTrigger

Job host started
Http Function MyHttpTrigger: http://localhost:7071/api/MyHttpTrigger
```
