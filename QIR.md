Quantum Intermediate Representation (QIR) is a program representation based on LLVM IR. It is developed by the QIR Alliance at <https://github.com/qir-alliance/qir-spec>

The Q# compiler built as part of this repository can only compile Q# programs to QIR. As not all quantum hardware accepts jobs in QIR format, the tools built from this repository cannot target all hardware.

QIR specifies different [profiles](https://github.com/qir-alliance/qir-spec/blob/main/specification/v0.1/7_Profiles.md) for different hardware capabilities. Currently, this toolset can only generate code for the 'base' profile, which does not allow for things such as mid-circuit measurement, classical computation at runtime, etc. The [adaptive profile](https://github.com/qir-alliance/qir-spec/pull/35) is currently being specified, and we hope to have the compiler in this repo support it soon.
