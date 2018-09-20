# Create your first Python function in Azure (preview)

> [!NOTE]
> Python for Azure Functions is currently in preview. To receive important updates, subscribe to the [Azure App Service announcements](https://github.com/Azure/app-service-announcements/issues) repository on GitHub.  

The following steps are supported on a Mac, Windows, or Linux computer.

## Prerequisites

To build and test locally, you will need:

+ Install [Python 3.6](https://www.python.org/downloads/)

+ Install [Azure Core Tools](functions-run-local.md#v2) version 2.0.1.39 or later

## Create and activate a virtual environment

To create a Functions project, it is required that you work in a Python 3.6 virtual environment. Run the following commands to create and activate a virtual environment named `env`.

```bash
# In Bash
python3.6 -m venv env
source env/bin/activate

# In PowerShell
py -3.6 -m venv env
env\scripts\activate
```

## Create a local Functions project

You can now create a local Functions project. This directory is the equivalent of a Function App in Azure. It can contain multiple functions that share the same local and hosting configuration.

In the terminal window or from a command prompt, run the following command:

```bash
func init MyFunctionProj --worker-runtime python
```

You will see something like the following output.

```output
Installing wheel package
Installing azure-functions package
Installing azure-functions-worker package
Running pip freeze
Writing .gitignore
Writing host.json
Writing local.settings.json
Writing /MyFunctionProj/.vscode/extensions.json
```

A new folder named _MyFunctionProj_ is created. To continue, change directory to this folder.

```bash
cd MyFunctionProj
```

## Create a function

To create a function, run the following command:

```bash
func new
```

Pick `HTTP Trigger` as the desired template and enter a **function name** of `HttpTrigger`.

```output
Select a template:
1. Blob trigger
2. Cosmos DB trigger
3. Event Grid trigger
4. Event Hub trigger
5. HTTP trigger
6. Queue trigger
7. Service Bus Queue trigger
8. Service Bus Topic trigger
9. Timer trigger

Choose option: 5
Function name: HttpTrigger
```

You will see something like the following output.

```output
Writing /MyFunctionProj/HttpTrigger/sample.dat
Writing /MyFunctionProj/HttpTrigger/__init__.py
Writing /MyFunctionProj/HttpTrigger/function.json
The function "HttpTrigger" was created successfully from the "HTTP trigger" template.
```

A sub-folder named _HttpTrigger_ is created. This contains `__init__.py` which is the primary script file and `function.json` file which describes the trigger and bindings used by the function. To learn more about the programming model, you can refer to the [Azure Functions Python developer guide](functions-reference-python.md).

## Run the function locally

Use the following command to run the Functions host locally.

```bash
func host start
```

When the Functions host starts, it outputs the URL of your HTTP-triggered function. 
(Note that the entire output has been  truncated for readability.)

```output

                  %%%%%%
                 %%%%%%
            @   %%%%%%    @
          @@   %%%%%%      @@
       @@@    %%%%%%%%%%%    @@@
     @@      %%%%%%%%%%        @@
       @@         %%%%       @@
         @@      %%%       @@
           @@    %%      @@
                %%
                %
...
Now listening on: http://0.0.0.0:7071
Application started. Press Ctrl+C to shut down.
...

Http Functions:

        HttpTrigger: http://localhost:7071/api/HttpTrigger
```

Copy the URL of your function from the output and paste it into your browser's address bar. Append the query string `?name=<yourname>` to this URL and execute the request.

    http://localhost:7071/api/HttpTrigger?name=<yourname>

The following screenshot shows the response from the function, when it is triggered from the browser:

![](https://user-images.githubusercontent.com/8435148/45800913-31ebf200-bc67-11e8-9e4e-de1e0bb18d69.png)

You are now ready to publish your local functions project to the Function App in Azure.

## Deploy the function app project to Azure

Using the Azure Functions Core Tools, run the following command. Replace `<app_name>` with the name of your app from the previous step.

```bash
func azure functionapp publish <app_name>
```

You will see something like the following output, which has been truncated for readability.

```output
Getting site publishing info...

...

Preparing archive...
Uploading content...
Upload completed successfully.
Deployment completed successfully.
Syncing triggers...
```

## <a name="test"></a>Test the function

Use cURL to test the deployed function on a Mac or Linux computer or using Bash on Windows. Execute the following cURL command, replacing the `<app_name>` placeholder with the name of your function app. Append the query string `&name=<yourname>` to the URL.

```bash
curl http://<app_name>.azurewebsites.net/api/HttpTriggerPython?name=<yourname>
```  

![Function response shown in a browser.](./media/functions-test-function-code/functions-azure-cli-function-test-curl.png)  

If you don't have cURL available in your command line, enter the same URL in the address of your web browser. Again, replace the `<app_name>` placeholder with the name of your function app, and append the query string `&name=<yourname>` to the URL and execute the request. 

    http://<app_name>.azurewebsites.net/api/HttpTrigger?name=<yourname>
   
![Function response shown in a browser.](./media/functions-test-function-code/functions-azure-cli-function-test-browser.png)  


## Next steps

Learn more about developing Azure Functions using Python.

> [Azure Functions Python developer guide](functions-reference-python.md)
