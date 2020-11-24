Release Instructions
====================

### Try out the new release pipeline here
https://azfunc.visualstudio.com/Azure%20Functions%20Python/_release?definitionId=4&view=mine&_a=releases
1. Create a new release pipeline
2. Fill in **NewWorkerVersion** parameter, for example, 1.1.8
3. Deploy each step and go through instructions in manual intervention steps

### Flow
[Python Library](https://github.com/Azure/azure-functions-python-library/wiki/Release-Instructions) -> [Python Worker](https://github.com/Azure/azure-functions-python-worker) -> [Function Host](https://github.com/Azure/azure-functions-host) -> [Functions Docker](https://github.com/Azure/azure-functions-docker) -> [Toolings](https://github.com/Azure/azure-functions-core-tools)

### Please follow these steps in order to make a release

1. Ensure that build bots in the dev branch are green.
2. Create a new release branch - `release/X.Y.Z` and checkout.
    * We use a version of [GitHub flow](https://guides.github.com/introduction/flow/) for release - creating a branch for release.
    * Use command `git flow release start <major>.<minor>.<patch>` to create a new local release branch.
3. Increase the version field in `setup.py`.
4. Update `setup.py` to include the latest host binaries when available for the current sprint (https://github.com/Azure/azure-functions-host/releases) and, if needed, update the corresponding dotnet version in `azure-pipelines.yml`.
    * Replacing the `WEBHOST_URL` to the latest host release.
4. Push the commit with the new version to the `release/X.Y.Z` branch.
    * Use command `git flow release publish <major>.<minor>.<patch>` to push the branch into remote repository.
    * If the above command fails (either due to origin not set correctly or unavailable), please use `git push <remote-alias-pointing-to-azure>` to push the release branch to Azure.
_Push the version and host binary updates to the master branch._
5. Verify that the build bots are still green. Check the following pipelines:
    * [E2E CI pipeline](https://github.com/Azure/azure-functions-python-worker/actions?query=workflow%3A%22CI+E2E+tests%22)
    * [Unittests CI pipeline](https://github.com/Azure/azure-functions-python-worker/actions?query=workflow%3A%22CI+Unit+tests%22)
    * [Lint Codebase pipeline](https://github.com/Azure/azure-functions-python-worker/actions?query=workflow%3A%22Lint+Code+Base%22)
6. Create a Git tag (e.g. 1.1.2) on the dev branch with the GitHub release note and correspond it to the new version.
7. Make a PyPi release:

   ```shell
   $ rm dist/*
   $ python setup.py sdist bdist_wheel
   $ twine upload dist/*
   ```

   [Twine](https://github.com/pypa/twine) is a PyPI upload tool that can be
installed with pip
   
   [Wheel](https://github.com/pypa/wheel) is used for generating bdist_wheel on packaging
   ```shell
   $ pip install twine wheel
   ```

8. Release the NuGet artifact to MyGet
    - Push a new branch with the name `release/2.X.Y.Z` and `release/3.X.Y.Z` in the repository.
    - Wait for the build success
    - **Azure DevOps** -> **Releases** -> `release/x.X.Y.Z` branch -> **Publish Worker Environment NuGet** -> **Deploy**

9. Update Python Worker artifact version in Azure Functions Host
    - For v2 release: in branch **v2.x**, [build/python.props](https://github.com/Azure/azure-functions-host/blob/v2.x/build/python.props) and [test/WebJobs.Script.Tests/WebJobs.Script.Tests.csproj](https://github.com/Azure/azure-functions-host/blob/v2.x/test/WebJobs.Script.Tests/WebJobs.Script.Tests.csproj)
    - For v3 release: in branch **dev**, [build/python.props](https://github.com/Azure/azure-functions-host/blob/dev/build/python.props) and [test/WebJobs.Script.Tests/WebJobs.Script.Tests.csproj](https://github.com/Azure/azure-functions-host/blob/dev/test/WebJobs.Script.Tests/WebJobs.Script.Tests.csproj)

10. Update Python Worker artifact version in Azure Functions Core Tools
    - For v2 release: in branch **dev**, [src/Azure.Functions.Cli/Azure.Functions.Cli.csproj](https://github.com/Azure/azure-functions-core-tools/blob/dev/src/Azure.Functions.Cli/Azure.Functions.Cli.csproj#L116)
    - For v3 release: in branch **v3.x**, [src/Azure.Functions.Cli/Azure.Functions.Cli.csproj](https://github.com/Azure/azure-functions-core-tools/blob/v3.x/src/Azure.Functions.Cli/Azure.Functions.Cli.csproj#L130)

### Checks before release
- [ ] Update the version field in setup.py
- [ ] Update the packages field in setup.py if you're including a new module
- [ ] Inspect the build pipeline artifact and make sure everything you want is in there
- [ ] Tag the master branch
- [ ] Make a release note on GitHub

### Checks when releasing to Azure Functions Host & Azure Functions Core Tools
- [ ] Push a `release/2.x.xxxxx` and `release/3.x.xxxxx` branches in repository
- [ ] Update the artifact version in Azure Functions Host
- [ ] Update the artifact version in Azure Functions Core Tools