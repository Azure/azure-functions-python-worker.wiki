# Step 01. Install all you need to start

This is the list of requirements you need to install:
* Azure Functions Core Tools 2.x
* Docker

# Step 02. Start a local Functions project

To get started, you first need to create a functions project. This is the equivalent of an application in Azure and can contain multiple functions that share the same local and hosting configuration.
To initiate the project, run the command below in your terminal and pick the desired runtime for your project. 

```bash
> func init MyFunctionProj --worker-runtime python --docker
Writing .gitignore
Writing host.json
Writing local.settings.json
Writing /Users/asavaritayal/MyFunctionProj/.vscode/extensions.json
/Users/asavaritayal/.git
Directory already a git repository.
Writing Dockerfile
`