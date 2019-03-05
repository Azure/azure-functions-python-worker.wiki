Release Instructions
====================

Please follow these steps in order to make a release:

1. Ensure that buildbots in the dev branch are green.
2. Increase the version field in `setup.py`.
3. Push the version update to the master branch.
4. Verify that the buildbots are still green.
5. Create a git tag corresponding to the new version and push it.
6. Make a PyPI release:

   ```shell
   $ rm dist/*
   $ python setup.py sdist bdist_wheel
   $ twine upload dist/*
   ```

   [Twine](https://github.com/pypa/twine) is a PyPI upload tool that can be
installed with pip:

   ```shell
   $ pip install twine
   ```

7. Update the Docker image to use the latest release. Example PR: https://github.com/Azure/azure-functions-docker/pull/77.

8. Update the Core-Tools. Example PR: https://github.com/Azure/azure-functions-core-tools/pull/1103
   * Modify .csproj to use the latest Python nuget package.
   * Modify the `PythonWorkerPackages` constant to reflect the latest version in pip.
   * Modify latest Docker image when released: https://github.com/Azure/azure-functions-core-tools/pull/1073

9. If any of the [worker dependencies](https://github.com/Azure/azure-functions-python-worker/blob/0a90a3832f80af9c84494ed4905f847ba23438fe/setup.py#L221), [`worker.py`](https://github.com/Azure/azure-functions-python-worker/blob/dev/python/worker.py) [`worker.config.json`](https://github.com/Azure/azure-functions-python-worker/blob/dev/python/worker.config.json) change, then a NuGet release will need to be made from AzureDevOps to push the latest worker environments to MyGet. 

 
