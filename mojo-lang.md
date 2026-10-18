# Mojo (programming language)

### Description

Mojo is a programming language from Modular for writing high-performance code that runs on CPUs, GPUs and other accelerators. It uses Python-style syntax and can import and call Python libraries, while adding features for systems programming such as static types, compile-time metaprogramming and an ownership model for memory safety. Mojo is also the language behind Modular's MAX platform for AI inference.

### Developed by

Mojo is developed by Modular Inc., a company founded in 2022 by Chris Lattner, the creator of LLVM, Clang and Swift, and Tim Davis, who previously worked on machine learning infrastructure at Google. Qualcomm acquired Modular in July 2026, and Mojo continues as a Modular product.

### Developed in

Mojo was first built inside Modular in 2022 and was announced publicly in May 2023, when it became available in a browser playground. A local SDK followed for Linux in September 2023 and for macOS in October 2023. Mojo 1.0 was released on 11 August 2026, and a week later Modular open sourced the compiler and toolchain under the Apache 2.0 licence with LLVM exceptions. The compiler is built on MLIR, the compiler framework Lattner's team started at Google.

### Sponsored by

Mojo is funded and developed by Modular, which is now part of Qualcomm.

### Brief History

Mojo's history is rooted in the challenges of AI and machine learning programming. While building a unified AI infrastructure, Modular's founders found that existing languages could not target modern chips and accelerators well while staying easy to use, so they created a new one. Early on, Mojo was pitched as a future superset of Python; Modular has since stepped back from full Python compatibility and focused on a Python-like language designed for performance. The standard library was open sourced in March 2024, and the rest of the compiler followed after the 1.0 release in August 2026.

### Advantages

- **Familiar syntax**: Mojo looks like Python and can call existing Python code, which lowers the barrier for Python developers.
- **Performance**: Mojo is compiled and gives low-level control over memory, SIMD and parallelism.
- **Hardware portability**: the same language is used to program CPUs and GPUs from several vendors, without a vendor-specific language such as CUDA.
- **Memory safety**: an ownership and borrowing model, similar in spirit to Rust's, catches many memory errors at compile time.
- **Metaprogramming**: powerful compile-time parameters let libraries generate code specialised for each use.

### Use Cases

- **AI kernels and models**: high-performance kernels for Modular's MAX inference platform are written in Mojo.
- **GPU programming**: writing GPU code in a single language that also runs on the CPU.
- **Speeding up Python**: moving performance-critical parts of a Python program into Mojo.
- **Systems programming**: general low-level code where control over memory and performance matters.

### Future Outlook

With version 1.0, Modular has committed to keeping the 1.x series mostly additive, so existing code should keep working. Outside contributions to the compiler are not accepted yet, but Modular aims to start accepting them by the end of 2026, and native Windows support is in development alongside Linux and macOS. Under Qualcomm, Mojo is positioned as part of a wider push to offer an alternative to NVIDIA's CUDA ecosystem.

### How to Learn

- **Official website**: [mojolang.org](https://mojolang.org/) has installation instructions and documentation. Mojo can be installed as a Python package, for example with `uv pip install mojo`.
- **Manual**: the [Mojo manual](https://mojolang.org/docs/manual/) covers the language from the basics up.
- **Roadmap**: the [Mojo roadmap](https://mojolang.org/docs/roadmap/) shows what is planned next.
- **Source code**: [github.com/modular/modular](https://github.com/modular/modular).
- **Community**: the [Modular forum](https://forum.modular.com/) for questions and discussion.
