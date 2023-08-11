# Installation

## VS Code

To work with Q# files in VS Code, only the VS Code extension is needed. To install, open the 'Extensions' view in the VS Code sidebar, or press F1 and select "Extensions: Install Extensions" from the quick menu, and search for the "Azure Quantum (QDK)" extension.

## Python and Jupyter

To work with Q# code in a Python environment (including Jupyter Notebooks), use the Python package manager `pip` to install the packages as shown below:

```bash
# Note: You likely want to be in a separate Python environment when installing packages.
# See https://docs.python.org/3/library/venv.html for details.
# (Or if using Conda - https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)
pip install qsharp-preview azure-quantum
```

Note that the `azure-quantum` package is only needed to submit jobs to the Azure Quantum service. If you may want to submit Qiskit jobs to Azure Quantum, also install the `qiskit` and `qiskit-qir` packages. See <https://pypi.org/project/qiskit-qir/>.
