We maintain a curated list of known Q# libraries. It provides a convenient way to reference these libraries in your project via `Add Q# project reference` command as described in [Q# External Dependencies](https://github.com/microsoft/qsharp/wiki/Q%23-External-Dependencies-(Libraries)). When invoked in VS Code UI the list looks like this:

![ExternalPackages](https://github.com/user-attachments/assets/caa5fbde-f993-4b9f-919e-493a54101d08)

This list is stored in JSON format and is located [here](https://github.com/microsoft/qsharp/blob/main/vscode/src/registry.json). The following information is provided for each library:

* Name: The short name of the library
* Description: Description of the functionality this library provides.
* Dependency: Information on where the library is located (on GitHub), who is the owner, and the appropriate git [refspec](https://git-scm.com/book/en/v2/Git-Internals-The-Refspec).

The current list from the repository gets embedded into VS Code extension every time it is released.
