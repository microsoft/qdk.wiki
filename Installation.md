# Installation

## VS Code

To work with Q# files in VS Code, only the [VS Code extension](https://marketplace.visualstudio.com/items?itemName=quantum.qsharp-lang-vscode) is needed. To install, open the 'Extensions' view in the VS Code sidebar, or press F1 and select "Extensions: Install Extensions" from the quick menu, and search for the "Azure Quantum Developer Kit (QDK)" extension. Currently, only a preview version is available, which requires selecting the dropdown next to "Install" and choosing "Install Pre-Release Version" instead:

![image](https://github.com/microsoft/qsharp/assets/10567287/1859c653-52d9-4b41-a6d2-9f88477e0ad4)

The Q# extension is fully compatible with [vscode.dev](https://code.visualstudio.com/blogs/2021/10/20/vscode-dev) and [github.dev](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor) web-based editors, so you can use it to run, debug, and submit Q# code from your browser all without requiring any local installation.

## Python and Jupyter

To work with Q# code in a Python environment (including Jupyter Notebooks), use the Python package manager `pip` to install the [qsharp-lang](https://pypi.org/project/qsharp-lang/) and [azure-quantum](https://pypi.org/project/azure-quantum/) packages as shown below:

```bash
# Note: You likely want to be in a separate Python environment when installing packages.
# See https://docs.python.org/3/library/venv.html for details.
# (Or if using Conda - https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)
pip install qsharp-lang azure-quantum
```

Note that the `azure-quantum` package is only needed to submit jobs to the Azure Quantum service. If you may want to submit Qiskit jobs to Azure Quantum, also install the `qiskit` and `qiskit-qir` packages. See <https://pypi.org/project/qiskit-qir/>.
