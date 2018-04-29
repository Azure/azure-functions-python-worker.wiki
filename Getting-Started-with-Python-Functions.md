### Prerequisites: 

- Python 3.6.*
- func `>= 2.0.1-beta.26`  (This hasn't been released yet, but you can get a build from [here for your platform](https://ci.appveyor.com/project/appsvc/azure-functions-cli/build/2.0.1.294/artifacts))

### Local Setup:

```bash
# Create a venv to use
python3.6 -m venv functions_venv

# activate
## For Bash
source functions_venv/bin/activate

## For cmd
functions_venv\bin\activate.bat

## For powershell
.\functions_venvbin\activate.ps1

# Create project
mkdir python-functions
cd python-functions
func init . --worker-runtime python
func new

# Install whatever custom python packages you need
pip install numpy matplotlib sqlalchemy
pip freeze > requirements.txt

func start
```

### Publishing to Azure:

You should be able to run and test your function locally on your machine. On Azure, you can only publish to Linux Function Apps. 

Once ready to deploy:

1. Create a Linux FunctionApp on Azure 

![peek 2018-04-27 17-41](https://user-images.githubusercontent.com/645740/39389947-ae6d51b2-4a42-11e8-841f-196becee23bf.gif)

2. Update the docker image for your linux app from `microsoft/azure-functions-runtime:v2.0.0-jessie` to `microsoft/azure-functions-python3.6:v2.0.11651-alpha`. This step is temporary until we update the default image used by app service

![peek 2018-04-27 17-43](https://user-images.githubusercontent.com/645740/39389948-ae8cdc94-4a42-11e8-9e8e-7a2caa1ac9fb.gif)

3. Publish to your app using 

```bash
func azure login
# Set your subscription if you have more than one
func azure account set <subscription id>
func azure functionapp publish <app name>
```
**Note**: If you need `sudo` to run docker commands, you'll need to run the publish command with `sudo` or as whatever user you use for docker.

Behind the scenes the publish command will:

1. Pull and run `microsoft/azure-functions-python3.6:v2.0.11651-alpha`
2. Copy your python functions and `requirements.txt` to the running container
3. In the container, create a venv for your project named `worker_venv` under `/home/site/wwwroot`
4. Run `pip install -r requirements.txt` in the container
5. Package up your functions and venv
6. Copy package outside of container
7. [ZipDeploy](https://github.com/projectkudu/kudu/wiki/Deploying-from-a-zip-file) your package.