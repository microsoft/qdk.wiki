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

## Passing arguments to Callables

Python literals and variables can be passed directly to Q# callables like any other Python function, and types that support conversion into the equivalent Q# types will work as expected:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/20d18dbc-d322-4e95-a404-c4c4e983641b" />

## Using Callables in `qsharp.run()`

Python wrappers around Q# callables can also be passed to the `qsharp.run()` function to simulate them across multiple shots. Simply pass the relevant Python callable as the first parameter, the number of shots as the second, and any arguments to the callable as additional arguments to `run`:

```python
qsharp.eval(
    'operation Foo(nResults : Int) : Result[] { Repeated(Zero, nResults) }'
)
qsharp.run(qsharp.code.Foo, 3, 2)
```
```text
[[Zero, Zero], [Zero, Zero], [Zero, Zero]]
```

## Resource Estimation with Callables

Callables can also be provided to `qsharp.estimate()` to trigger the Azure Quantum Resource Estimator. Like with `qsharp.run()` above, the first parameter can be a Callable from `qsharp.code` (either explicitly referenced or previously imported). The arguments to the Q# Callable must appear after the estimation parameters and before any named arguments to be picked up as variadic arguments:

```python
qsharp.eval(
    """
    operation Test(nQubits : Int) : Unit {
        use qs = Qubit[nQubits];
        for q in qs {
            T(q);
            M(q);
        }
    }
    """
)
res = qsharp.estimate(qsharp.code.Test, params, 7)
```

## Generating Circuits from Callables

Callables can also be used with `qsharp.circuit()` to generate a circuit description for the given arguments. These can then be displayed with the circuit widget:

<img width="879" alt="image" src="https://github.com/user-attachments/assets/2d8bc226-78b3-4249-a35e-c3cc99b95e05" />


## Compiling QIR from Callables

Python wrappers around Q# callables can also be used with `qsharp.compile()` to generate QIR. The QIR compilation will use the provided arguments from Python, making it easier to iterate over different parameters for different compilations. For example, this code uses a Q# operation with a paramter for the number of qubits and passes that as an argument from Python:

```python
qsharp.init(target_profile=qsharp.TargetProfile.Base)
qsharp.eval(
    "operation Program(nQubits : Int) : Result[] { use qs = Qubit[nQubits]; MResetEachZ(qs) }"
)
qir = qsharp.compile(qsharp.code.Program, 5)
```

## Compatibility

If a Python value cannot be converted into the correct Q# type or the wrong number of arguments are provided, an exception is raised:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/6ec853e4-43a6-4f6c-b465-e3ff6eb22c90" />

Not all Q# types support conversion from/to Python; if a callable has arguments or return values of these types, invoking the function will trigger a runtime exception:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/4bb27953-f4e6-4b41-a0d5-260663fe4ecf" />

Unsupported interop types include Qubits, Ranges, and other callables.

User defined types are supported as long as they have the same shape as the expected Q# type.

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/0f6c1757-89d6-44c9-988c-b19a6b6372de" />

## Projects as Modules

When using projects, Q# callables will be with a module hierarchy matching the namespace hierarchy of the project:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/a2227a5a-0950-4c70-8ba4-f76caedd06fb" />

## Resetting loaded Callables

When `qsharp.init()` is called the current compilation and simulator state is reset, so all callables are removed from the `qsharp.code` module:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/9d782afd-5487-4971-9cc2-4cf2d2a030d9" />

Any functions previously imported from `qsharp.code` are also invalidated:

<img width="1020" alt="image" src="https://github.com/user-attachments/assets/31c98997-4625-4096-b726-761f3e248ebb" />
