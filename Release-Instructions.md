Release Instructions
====================

### Flow
[Python Library](https://github.com/Azure/azure-functions-python-library/wiki/Release-Instructions) -> [Python Worker](https://github.com/Azure/azure-functions-python-worker) -> [Function Host](https://github.com/Azure/azure-functions-host) -> [Functions Docker](https://github.com/Azure/azure-functions-docker) -> [Toolings](https://github.com/Azure/azure-functions-core-tools)

### Please follow these steps in order to make a release

1. Ensure that buildbots in the dev branch are green.
2. Increase the version field in `setup.py`.
3. Update `setup.py` to include latest host binaries when available for the current sprint (https://github.com/Azure/azure-functions-host/releases) and, if needed, update corresponding dotnet version in `azure-pipelines.yml`.
4. Push the version and host binary updates to the master branch.
5. Verify that the buildbots are still green.
6. Create a git tag on the master branch with the GitHub release note and correspond it to the new version.
7. Make a PyPI release:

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

8. NuGet release from Azure DevOps to push the latest Python worker to MyGet.
    - Go to Azure DevOps -> Release -> Latest Master Build -> Deploy (Push to MyGet)

9. Update the Function Host.
    - Example PR: https://github.com/Azure/azure-functions-host/pull/5192/files

[Deprecated] 10. Update the Docker Image.
    - Example PR: https://github.com/Azure/azure-functions-docker/pull/153/files

11. Update the Core-Tools.
    - Example PR: https://github.com/Azure/azure-functions-core-tools/pull/1640/files

### Checks before release
- [ ] Update the version field in setup.py
- [ ] Update the packages field in setup.py if you're including a new module
- [ ] Inspect the build pipeline artifact and make sure everything you want is in there
- [ ] Tag the master branch
- [ ] Make a release note on GitHub