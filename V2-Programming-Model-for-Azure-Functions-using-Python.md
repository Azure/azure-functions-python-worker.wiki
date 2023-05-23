The v2 programming model is generally available as of Build 2023, and we are excited to have the community try it out!

To use the newly released generally available version, please ensure you are using:
* Core Tools 4.21.1+
* VS Code Azure Functions Extension 1.11.0+

At the time of this announcement, certain development cycles are still ongoing and as a result, please note the dates for when these features will be live in all regions.

* Azure Portal support (create and edit) - Early June
* Retry context - Early July

In addition to these features, we are continuing to iterate and improve the experience. Please [let us know](https://github.com/Azure/azure-functions-python-worker/discussions/1244) your feedback and report [issues](https://github.com/Azure/azure-functions-python-worker/issues) if they arise. Thank you for your ongoing support and patience! :)


***

## Overview

The v2 programming model is designed to provide a development experience that is more familiar to Python developers. Key features include triggers and bindings declared as decorators, importing through blueprints, and support through easy to reference documentation. Note that leveraging the v2 programming model will provide an improved and seamless way to create functions, with the underlying deployment, debugging, and monitoring experience remaining the same.

To get started and create your first function, see the following articles
* [Get started with VS Code](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-vs-code-python?pivots=python-mode-decorators)
* [Get started with command prompt](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-python?pivots=python-mode-decorators&tabs=azure-cli%2Cbash)
* [Blog post](https://techcommunity.microsoft.com/t5/azure-compute-blog/azure-functions-v2-python-programming-model/ba-p/3665168)

To learn more about the model, see the [developer reference guide](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python?tabs=asgi%2Capplication-level&pivots=python-mode-decorators). Known limitations of the v2 model and recommended workarounds can be found in the [troubleshooting guide](https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions?source=recommendations&tabs=vscode%2Cbash&pivots=python-mode-decorators).

Let us know about questions, comments, and feedback by commenting in this [discussion](https://github.com/Azure/azure-functions-python-worker/discussions/1138).