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

8. Update the Core-Tools.
* Use latest worker release: https://github.com/Azure/azure-functions-core-tools/pull/1066 
* Update to latest Docker image when released: https://github.com/Azure/azure-functions-core-tools/pull/1073

(These can both happen in one PR once the latest Docker image is out)
 
