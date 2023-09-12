# Working with Jupyter Notebooks

The `qsharp-lang` pip package provides seamless interoperability between Q# and Python. You can execute Q# code right from your Python script or Jupyter notebook.

## Sample Notebooks

For an overview of what you can do with Q# and Python, you can browse the sample Jupyter notebooks at [pip/samples/sample.ipynb](../blob/main/pip/samples/sample.ipynb) and [pip/samples/azure_submission.ipynb](../blob/main/pip/samples/azure_submission.ipynb).

## Tutorial: Q# in Jupyter Notebooks and VS Code

In this tutorial we will use VS Code, Q#, Python and Jupyter Notebooks to build a quantum random bit generator, simulate the program locally and submit the program to Azure Quantum.

### 1. Install VS Code and extensions

VS Code can be downloaded at: [Visual Studio Code - Code Editing. Redefined](https://code.visualstudio.com/)

You will also need to install the following extensions for VS Code:

- Python: [Python - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
- Jupyter extension pack:  [Jupyter - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)
- Azure Quantum Developer Kit: [Azure Quantum Developer Kit (QDK) Preview - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=quantum.qsharp-lang-vscode-dev)

For more information on getting started with Jupyter Notebooks in VS Code, see the documentation at VS Code: [Working with Jupyter Notebooks in Visual Studio Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks) 

### 2. Create a Jupyter Notebook

From the command palette in VS Code, select "Create: New Jupyter Notebook".

![image](https://github.com/microsoft/qsharp/assets/16928427/4dde85c2-4128-4695-8522-56354185d669)

In the upper right hand corner of the notebook, VS Code will display the version of Python and the virtual Python environment that was selected for the notebook. 

![image](https://github.com/microsoft/qsharp/assets/16928427/bfe8e40a-0562-416a-9f26-d0fcd0fb5ba5)

If VS Code could not find a suitable Python environment, there will be a button instead to select a Jupyter kernel. Click on it and follow the prompts to create or select a Python environment.

### 3. Install `qsharp-lang`

It's time to install the Q# package, `qsharp-lang`.

In your notebook, create a Code cell and type:

```python
%pip install qsharp-lang
```

Click the "play" button to execute the cell. The `qsharp-lang` pip package will be installed.

![image](https://github.com/microsoft/qsharp/assets/16928427/1e34162f-f45e-4eee-912c-14266f7c690f)

In the next cell, you can import the package you just installed by running:

```python
import qsharp
```

![image](https://github.com/microsoft/qsharp/assets/16928427/e719b90d-73f9-48e6-83c9-fd9f55cbc447)

Now you're ready to add a Q# cell to the notebook to implement your quantum program!

### 4. Run Q# in a notebook cell

Importing the `qsharp` module as you did above initializes a Jupyter Notebook cell magic named `%%qsharp`. This allows you to run Q# code right within a Jupyter cell, interleaved with Python code cells if you like.

Create a new code cell and paste the following code into it:

```qsharp
%%qsharp

// This makes the DumpMachine() function available.
open Microsoft.Quantum.Diagnostics;

operation RandomBit() : Result {
    // Qubits are only accesible for the duration of the scope where they
    // are allocated and are automatically released at the end of the scope.
    use qubit = Qubit();

    // Set the qubit in superposition by applying a Hadamard transformation.
    H(qubit);

    DumpMachine();

    // Measure the qubit. There is a 50% probability of measuring either
    // `Zero` or `One`.
    let result = M(qubit);

    Message($"The result of the measurement is {result}.");

    // Reset the qubit so it can be safely released.
    Reset(qubit);
    return result;
}

// Call the operation we defined above.
RandomBit();
```

Run the cell by clicking the "play" button or by pressing ctrl+Enter:

![image](https://github.com/microsoft/qsharp/assets/16928427/ceb596df-d8b0-42a1-8f5c-2115a58538e7)

Here, we created a Q# operation named `RandomBit()` which allocates a qubit, puts it in a superposition state, measures it, and returns the result. We then called the operation we just defined. 

Note a couple of things in the cell output.

Quantum state visualization: The table shown is the output from the `DumpMachine()` call. It displays the internal state of the simulator, including the measurement probabilities of all the qubits currently allocated.

Message: You can use `Message()` function to output a string into the cell output.

These two functions are useful for debugging your Q# programs as you develop them.
### 5. Use Q# operation results from Python

While running Q# in its own notebook cell is a powerful way to develop quantum programs, sometimes you will want to access the results from Q# programs in Python code.

Using `qsharp.eval()`, you can call any Q# operation that you previously defined in a Q# cell.

Create a new code cell and type:

```python
r = qsharp.eval("RandomBit()")

if r == qsharp.Result.One:
    i = 1
else:
    i = 0

print(f"Python: Got integer {i}!")
```

![image](https://github.com/microsoft/qsharp/assets/16928427/6327d52f-740c-425e-a7f4-cdcf012fa02f)

Note how we switched back to Python here. Calling `qsharp.run()` runs the Q# expression passed in and converts the result into a Python value. Since the return value is of type `Result` here, we use the `qsharp.Result` Python enum to compare the result and convert it to an integer we can use.

### 6. Run multiple shots of the simulation

To validate that we *are* in fact generating a random bit, we may want to run the same simulation a number of times, independently. Each independent simulation is called a "shot". Try passing a `shots` parameter to `run()` to run your simulation 1000 times:

```python
results = qsharp.run("RandomBit()", shots=1000)
```

![image](https://github.com/microsoft/qsharp/assets/16928427/6c4e3d60-f39d-4fce-8b12-13cf3d30f910)

Note how the results are aggregated in a Python list. You can now process the results of the Q# simulation using your favorite Python libraries!

### 7. Plot simulation results in a histogram

Now we can use the result list to generate a histogram using Python's handy `matplotlib` library. For the next step, we'll need to install the [`ipympl` package](https://matplotlib.org/ipympl/) so that we can generate interactive widget:

```python
%pip install ipympl
```

Now, paste the following into a new code cell to generate a histogram:

```python
%matplotlib widget

import matplotlib.pyplot as plt
import numpy as np
from collections import Counter

# Sort the results so that the histogram labels appear in the correct order
results.sort()
# Count the number of times each result appears
counts = Counter(results)

(values, counts) = counts.keys(), counts.values()
xlabels = np.arange(len(counts))
plt.title("RandomBit() Results")
plt.bar(xlabels, counts)
plt.xticks(xlabels, values)
plt.show()
```

![image](https://github.com/microsoft/qsharp/assets/16928427/e4962fea-e46c-4e3a-8cad-c14c12eb86f0)

Just as we would expect, the number of occurrences of `One` and `Zero` are about equal.

## Using other editors

This tutorial showed you how to use Q# and Python in our favorite editor, VS Code. If you are an experienced Python developer, you may want to use Q# with your notebook editor of choice, such as JupyterLab. This is certainly possible, as `qsharp-lang` is a pip package without any dependencies that can be invoked from any Python environment.

If you do use JupyterLab, don't forget to install `qsharp-jupyterlab`, our JupyterLab extension that provides syntax highlighting in Q# cells:

```bash
pip install qsharp-jupyterlab
```

If you prefer not to use Jupyter notebooks, `qsharp-lang` works well in Python scripts as well. 

## Further documentation

Now that you've gotten started with Q# and Python, explore the [Q# playground (microsoft.github.io)](https://microsoft.github.io/qsharp/) for more Q# samples and tutorials. All of the code samples found on the playground are runnable in Jupyter notebooks as well.
