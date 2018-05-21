## Prerequisites: 

- [Python 3.6.4](https://www.python.org/downloads/) or above
- func `>= 2.0.1-beta.26`  (This hasn't been released yet, but you can get a build from [here for your platform](https://ci.appveyor.com/project/appsvc/azure-functions-cli/build/2.0.1.300/artifacts))
- [Docker](https://docs.docker.com/install/) (required for publishing to Azure)

## Work in a virtual environment
It is recommended to use a [virtual environment](https://docs.python.org/3/library/venv.html) for your Python projects. To create and activate a virtual environment, run the following commands in your terminal window or command prompt - 

```bash
# 1. Create a venv to use
python3.6 -m venv func_env

# 2. Activate

## For Bash
source func_env/bin/activate

## For cmd
func_env\bin\activate.bat

## For powershell
.\func_envbin\activate.ps1
```

## Create a local Functions project
When running locally, a Functions project is a directory that has the files [host.json](https://github.com/MicrosoftDocs/azure-docs/blob/master/articles/azure-functions/functions-host-json.md) and [local.settings.json](https://github.com/MicrosoftDocs/azure-docs/blob/master/articles/azure-functions/functions-run-local.md#local-settings-file). This directory is the equivalent of a function app in Azure. To learn more about the Azure Functions folder structure, see the [Azure Functions developers guide](https://github.com/MicrosoftDocs/azure-docs/blob/master/articles/azure-functions/functions-reference.md#folder-structure).

In the terminal window or from a command prompt, run the following command to create the project and local Git repository:

```bash
(func_env) func init MyFunctionProj --worker-runtime python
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
(func_env) cd MyFunctionProj
```

## Create a function

To create a function, run the following command:

```bash
(func_env) func new
```

You'll be prompted to pick a template and enter a name for your function.

## Install and use packages

To use third party modules or Python libraries within your code, `pip install` them to your environment. 
```bash
# Install using pip
(func_env) pip install SomePackage
```

Once the package is installed, you can simply `import` it to use in the Python function.
```Python
# __init__.py
import SomePackage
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
(func_env) func host start
```
`func host start` supports the following options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
|**`--port -p`** | The local port to listen on. Default value: 7071. |
| **`--cors`** | A comma-separated list of CORS origins, with no spaces. |
| **`--debugLevel -d`** | The console trace level (off, verbose, info, warning, or error). Default: Info.|
| **`--timeout -t`** | The timeout for the Functions host to start, in seconds. Default: 20 seconds.|
| **`--useHttps`** | Bind to https://localhost:{port} rather than to http://localhost:{port}. By default, this option creates a trusted certificate on your computer.|

When the Functions host starts, it outputs the URL of HTTP-triggered functions:
```bash
Found the following functions:
Host.Functions.MyHttpTrigger

Job host started
Http Function MyHttpTrigger: http://localhost:7071/api/MyHttpTrigger
```

# Publish to Azure

On Azure, you can publish Python functions to **Linux** Function Apps only. When you're ready to deploy your project, follow the steps below:

1. To ensure that all dependencies are published, generate the requirement file for your project using the command below.
```bash
(func_env) pip freeze > requirements.txt
```

2. Create a **Linux** (not Docker) Function App on Azure. 

> :construction: Pick an arbitrary `Runtime Stack` for your app. Once available in preview, `Python` will be available as an explicit option in the drop-down. :construction:

![](https://user-images.githubusercontent.com/8435148/39961916-ec4ed618-560e-11e8-9263-bc3558da12fe.png)

3. Follow the gif below to set the `FUNCTIONS_WORKER_RUNTIME` app setting to `python`.

> :construction: This is a temporary step and will not be required post-preview. :construction:

![linux-python](https://user-images.githubusercontent.com/8435148/39961897-4fd3b826-560e-11e8-824d-22859143cd62.gif)

4. Follow the gif below to update the docker image for your linux app from `microsoft/azure-functions-runtime:v2.0.0-jessie` to `microsoft/azure-functions-python3.6:dev-nightly`. 

> :construction: This is a temporary step and will not be required post-preview. :construction:

![docker-python](https://user-images.githubusercontent.com/645740/39389948-ae8cdc94-4a42-11e8-9e8e-7a2caa1ac9fb.gif)

5. Function app settings can also be used to set environment variables in Azure. For example, the `AzureWebJobsStorage` connection string for storage bindings.

6. Publish to Azure

```bash
# Log into your Azure account
func azure login

# Set your subscription if you have more than one
func azure subscriptions list
func azure account set <subscription id>

# Publish to the function app created in step 2
# App name can also be obtained from the URL - https://{app name}.azurewebsites.net
func azure functionapp publish <app name>

```
**Note**: If you need `sudo` to run docker commands, you'll need to run the publish command with `sudo` or as whatever user you use for docker.

_Behind the scenes the publish command will pull and run the Python Functions docker image. We'll copy the `requirements.txt` file to the running container and install the required dependencies to a virtual environment. Finally we will package the virtual environment and your functions project together to [ZipDeploy](https://github.com/projectkudu/kudu/wiki/Deploying-from-a-zip-file) as a single artifact._

## Known Issues
- The publish step takes a while to build the dependencies for your Python project before deploying to Azure. We're investigating ways to optimize this.
- Currently, Docker is required for publishing. In the future, we want to expose a docker-free path as well. 
