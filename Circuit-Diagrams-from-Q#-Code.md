# Circuit Diagrams from Q# Code

The QDK VS Code extension and `qsharp` Python package both provide the ability to synthesize circuit diagrams from Q# code.

These diagrams capture the quantum operations (gates) that have been applied during the execution of the program.

## VS Code

### Circuit diagram for a Q# program

You can use the "Circuit" code lens to synthesize a circuit diagram for a Q# program.

![image](https://github.com/microsoft/qsharp/assets/16928427/d9fe15f0-fc80-48aa-a316-5f9dcd6923e4)

Clicking on this code lens will cause a panel titled "Q# Circuit" to open up.

![image](https://github.com/microsoft/qsharp/assets/16928427/c61cb9f1-596d-432c-9654-4681901a9214)

### Circuit diagrams for operations

In addition to showing the circuit for the whole program, you can also synthesize circuits for individual operations that are declared in your code.

As long as the operation only takes parameters of type `Qubit` or `Qubit[]`, a circuit can be generated for it. 

In the editor, look for a Circuit code lens above the operation. 

![image](https://github.com/microsoft/qsharp/assets/16928427/0ec9a480-504e-49b8-ace6-067d263feaf6)

Clicking on this code lens will show the circuit diagram for only that operation.

![image](https://github.com/microsoft/qsharp/assets/16928427/d49f6d6a-8a8e-4847-bbe3-1ad3ab4e32d3)

Note that this operation takes an array of qubits (`Qubit[]`). Circuit synthesis will assume a length of 2 for qubit array arguments.

### Circuit diagrams while debugging

You can also view circuit diagrams during step-by-step debugging of Q# programs.

Click the "Debug" code lens (or invoke the "Debug Q# File" command) to start stepping through the Q# source code.

![image](https://github.com/microsoft/qsharp/assets/16928427/70123df2-5c2c-4b59-a7ee-d7e808558dc3)

In the Run and Debug view, expand "Quantum Circuit" under the Variables pane.

![image](https://github.com/microsoft/qsharp/assets/16928427/6d24e42c-96a8-42cd-8e97-3b2f6371ffea)

The current quantum circuit will be shown in the Q# Circuit pane.

![image](https://github.com/microsoft/qsharp/assets/16928427/3631c24e-8841-43bd-80b4-ef5e9a757f90)

This circuit diagram represents the _current_ state of the simulator, i.e. the gates that have been applied up until the current point of execution.

## Python

Refer to [circuits.ipynb](../blob/main/samples/notebooks/circuits.ipynb) for a walkthrough of circuit diagrams in Python. (Note that the GitHub web viewer does not display the circuit images in this notebook. Open the notebook in VS Code or Jupyter to display the circuits).

## Conditions that affect circuit synthesis

### Measurement result comparisons

### Target profile

The currently selected target profile (set using `qsharp.init()` in Python, and the status bar icon in VS Code) influences how the circuit is synthesized. 

Specifically, gate decompositions are applied that would make the resulting circuit compatible with the capabilities of the target hardware. These are the same decompositions that would get applied during code (QIR) generation and submission to Azure Quantum.

As an example, take the [Measurement.qs](../blob/main/samples/algorithms/Measurement.qs) sample. When target profile is set to "Unrestricted", the gates displayed on the circuit correspond exactly to the quantum operations that are invoked in the Q# program.

![image](https://github.com/microsoft/qsharp/assets/16928427/e52ba518-f3b3-49ac-baff-a55caaa8c735)

When the target profile is "QIR: Base", the circuit looks different.

![image](https://github.com/microsoft/qsharp/assets/16928427/cabb17c4-cd79-45cb-80ce-62b5856412d0)

Since Base Profile targets do not allow qubit reuse after measurement, the measurement is now performed on an entangled qubit instead. Since Reset is not a supported gate in Base Profile, it's dropped. The resulting circuit matches what would be run on hardware if this program was submitted to Azure Quantum with this target profile.

## Troubleshooting

### I'm getting different circuit diagrams for the same program.

1. Target profile
2. Measurement results, simulator

### I don't see the Circuit code lens for an operation in my code.

1. Needs to take qubit arguments
2. Cannot be internal

### Circuit synthesis for a specific operation fails

When an operation takes a `Qubit[]` argument, circuit synthesis assumes an array length of 2. It's possible that a specific operation makes assumptions about array length that simply doesn't work in this scenario. (e.g. ``Fact(Length(logicalQubit) == 3, "`logicalQubit` must be length 3");``) Circuits can't be generated for such operations.

As an alternative, you can call this operation from your entry point with the appropriate array length, and synthesize a circuit for the whole program, or in Python, you can declare an operation that calls this one with the appropriate register width, and synthesize a circuit for that operation instead.