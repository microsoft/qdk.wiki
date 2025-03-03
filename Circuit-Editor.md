### Draft of Wiki Page: Introduction to the Circuit Editor Feature

#### Introduction
The Circuit Editor is a new feature in the Quantum Development Kit that allows users to create, edit, and visualize quantum circuits directly within their Q# projects. This tool enhances the quantum development experience by providing a graphical interface to design quantum circuits alongside Q# code.

#### Key Functionalities
- **Create and Edit Circuits**: Users can easily create and modify quantum circuits, adding or removing qubits and operations as needed.
- **Interoperability**: The Circuit Editor integrates seamlessly with Q# projects, allowing for a smooth workflow between code and circuit diagrams.
- **Visualization**: Visualize quantum circuits to better understand quantum algorithms.

#### How to Access the Circuit Editor
1. Create or open an exiting Q# project.
2. Add a new circuit file with the extension `.qviz`.
3. Open that file in VS Code. The editor is the default view for `.qviz` files.

#### Advanced Features (Upcoming)
- **Improved UI**: Future updates will include a cleaner and more intuitive user interface.
- **View Generated Q#**: Easily view the Q# that is generated from a circuit in a readonly tab/panel.
- **Conditional Branching and Loops**: Add complex logic to circuits with conditional operations and looping constructs.
- **Custom Gates**: Create and use custom gates, including gates defined in Q#, in circuits for more customizability in designing quantum circuits.
- **Integration with Jupyter Notebooks**: Be able to create and edit circuits in a notebook.
- **Standalone Circuit**: Run circuits on their own, without having to have a Q# project.

#### Example
```typescript
async function showCircuitCommand(
  extensionUri: Uri,
  operation: IOperationInfo | undefined,
) {
  const program = await getActiveProgram();
  const result = await generateCircuit(extensionUri, { program: program.programConfig, operation });
  if (result.result === "success") {
    // Display the circuit
  } else {
    // Handle errors
  }
}
```

#### References
- [Circuit Editor Experience Issue](https://github.com/microsoft/qsharp/issues/2130): Tracking issue for Circuit Editor features and tasks.