The `qsharp` Python package makes it easy to call Q# operations and functions from within Python. Each Q# callable defined through calls to `qsharp.eval()` or in a Q# project loaded via `qsharp.init()` is automatically added to the `qsharp.code` module in Python:

```python
import qsharp

qsharp.eval("""
    operation Superposition() : Result {
        use q = Qubit();
        H(q);
        Std.Diagnostics.DumpMachine();
        MResetZ(q)
    }
    """)

qsharp.code.Superposition()
```
```text
STATE:
|0⟩: 0.7071+0.0000𝑖
|1⟩: 0.7071+0.0000𝑖
One
```

The same is true for Q# callables defined in Jupyter notebook using the `%%qsharp` cell magic:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/f1b7c2fa-8390-4a31-aa65-9b5e227254d2" />

These callables can then be invoked as normal Python functions, which will run them in the Q# simulator just as if they were invoked from within a normal Q# context. Any output produced from calls to `Message` or diagnostics like `DumpMachine` will appear as normal and the return from the function marshalled into Python:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/c797f2a5-cb5a-4157-9174-23d8b5638302" />

These callables can also be imported within the Python environment:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/75134177-ea69-4b54-94e8-9d72a112022f" />

Python literals and variables can be passed directly to Q# callables like any other Python function, and types that support conversion into the equivalent Q# types will work as expected:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/20d18dbc-d322-4e95-a404-c4c4e983641b" />

If a Python value cannot be converted into the correct Q# type or the wrong number of arguments are provided, an exception is raised:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/6ec853e4-43a6-4f6c-b465-e3ff6eb22c90" />

Not all Q# types support conversion from/to Python; if a callable has arguments or return values of these types, invoking the function will trigger a runtime exception:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/44ab65c6-71ac-4699-a048-a7002fdb33cc" />

Unsupported interop types include Qubits, structs/user-defined-types, and callables.

When using projects, Q# callables will be with a module hierarchy matching the namespace hierarchy of the project:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/a2227a5a-0950-4c70-8ba4-f76caedd06fb" />

When `qsharp.init()` is called the current compilation and simulator state is reset, so all callables are removed from the `qsharp.code` module:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/9d782afd-5487-4971-9cc2-4cf2d2a030d9" />

Any functions previously imported from `qsharp.code` are also invalidated:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/31c98997-4625-4096-b726-761f3e248ebb" />
