# Unit Testing in Q#

## Overview

Q# supports a `@Test()` annotation which, when applied to a callable, turns it into a unit test.

## Requirements for a Q# Unit Test

A Q# callable can be a unit test if it takes no parameters -- no type parameters (no generics) and no value parameters. Consider the following example:

```qsharp
function TestCase() : Unit {
    Std.Diagnostics.Fact(2 * 2 == 4, "2*2 should be 4");
}
```

This test case can be turned into a runnable unit test by adding the `@Test()` annotation:

```qsharp
@Test()
function TestCase() : Unit {
    Std.Diagnostics.Fact(2 * 2 == 4, "2*2 should be 4");
}
```

## Running the Unit Test

Upon annotating the callable, a green "run" button will show up next to it:

<img width="226" alt="image" src="https://github.com/user-attachments/assets/34648026-3e42-4128-8d85-05f2653cce45" />


Clicking this button will run the callable and report its results. Additionally, the tests will show up in the VS Code Test Explorer. The Test Explorer can be found in the VS Code Activity Bar, and it looks like a conical flask:

<img width="53" alt="image" src="https://github.com/user-attachments/assets/72bf6233-df13-42fb-bdb5-471a3de1831a" />

The Test Explorer shows all discovered tests for all currently active Q# documents and projects, and provides more ways to run and interact with groups of tests. See the [Test Explorer](https://code.visualstudio.com/docs/editor/testing#_automatic-test-discovery-in-testing-view) docs for more information.

<img width="336" alt="image" src="https://github.com/user-attachments/assets/6b0bf6f6-c739-4bcb-98aa-1a7fc3b483e2" />

