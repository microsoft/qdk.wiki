Quantum Intermediate Representation (QIR) is a program representation based on LLVM IR. It is developed by the QIR Alliance at <https://github.com/qir-alliance/qir-spec>

The Q# compiler built as part of this repository can only compile Q# programs to QIR. As not all quantum hardware accepts jobs in QIR format, the tools built from this repository cannot target all hardware.

QIR specifies different [profiles](https://github.com/qir-alliance/qir-spec/blob/main/specification/v0.1/7_Profiles.md) for different hardware capabilities. Currently, this toolset can only generate code for the 'base' profile, which does not allow for things such as mid-circuit measurement or performing classical computation at runtime. The [adaptive profile](https://github.com/qir-alliance/qir-spec/pull/35) is currently being specified, and we hope to have the compiler in this repo support it soon.

Q# code that runs in the local simulator is not limited to any subset of QIR described in a 'profile'. We refer to this as `Unrestricted`. When developing Q# code, you can set the QIR profile to target via either the "Set the Azure Quantum QIR target profile" command (as shown below) or clicking on the editor status bar which will display the current target profile (either "QIR:Base" or "Unrestricted").

<img width="431" alt="image" src="https://github.com/microsoft/qsharp/assets/993909/f7f8441f-3356-431b-a27e-067bd76b7a7d">

If the current program cannot generate base profile compliant QIR code, you will get errors in the editor when targeting "QIR:Base". If the program is valid, you can view the generated QIR via the "Get QIR for the current Q# program" menu item (also shown in the clipping above).
