# Carbon (programming language)

### Description

Carbon is an experimental, statically typed systems programming language started at Google as a possible successor to C++. It aims to offer a more modern and expressive syntax, better tooling and an easier path to memory safety, while staying fully interoperable with existing C++ code so that projects can adopt it gradually.

### Developed by

Carbon was introduced by Chandler Carruth, a principal software engineer at Google, at the CppNorth conference in July 2022. It is an open source project led by a small group of leads, with most development done by engineers at Google and contributions from the wider community.

### Developed in

Carbon was announced in July 2022 and is still experimental. Its toolchain is written in C++ and builds on LLVM and Clang, which it uses for C++ interoperability. The project is open source under the Apache 2.0 licence with LLVM exceptions.

### Sponsored by

Google funds most of Carbon's development by employing many of its core contributors.

### Brief History

Carbon was publicly announced in July 2022 as an experimental language aimed at the complexity and maintenance challenges of large C++ codebases. The first prototype, an interpreter called Carbon Explorer, was used to try out the language design and has since been archived. Work has moved to a real toolchain with a compiler and linker, and in 2025 the project added a concrete memory safety design to its first milestone, version 0.1.

### Advantages

- **Modern syntax**: Carbon has a cleaner, more consistent syntax that is easier to read and parse than C++.
- **C++ interoperability**: Carbon code can call C++ code and be called from it, so codebases can migrate one piece at a time.
- **Path to memory safety**: Carbon plans a memory-safe subset, with tooling to move existing C++ code towards it incrementally.
- **Tooling**: the language is designed from the start to support fast compilation and good tools.

### Use Cases

- **Systems programming**: Carbon is intended for systems-level programming, where performance and low-level memory management are essential.
- **High-performance applications**: like C++, it targets applications such as game engines, real-time systems and scientific computing.
- **Migrating C++ codebases**: Carbon is designed for replacing C++ code incrementally while keeping existing codebases working.

### Future Outlook

Carbon is not ready for real use yet. Its 0.1 milestone, which includes a working toolchain that can be used as a drop-in C++ toolchain and a detailed memory safety design, is targeted for the end of 2026 at the earliest, with a production-ready 1.0 not expected before 2028. Its future depends on whether the C++ community adopts it once it matures.

### How to Learn

- **Official documentation**: the [Carbon Language documentation](https://docs.carbon-lang.dev) covers the language design and goals.
- **Source code**: the [Carbon GitHub repository](https://github.com/carbon-language/carbon-lang) has the toolchain, design documents and community links.
- **Try it in the browser**: Carbon is available on [Compiler Explorer](https://carbon.compiler-explorer.com/), which runs the current toolchain without installing anything.
- **Nightly releases**: very experimental nightly builds are published for recent Linux distributions.
- **Roadmap**: the [roadmap](https://docs.carbon-lang.dev/docs/project/roadmap.html) and [milestones](https://docs.carbon-lang.dev/docs/project/milestones.html) show the project's progress and plans.
- **Announcement talk**: Chandler Carruth's CppNorth 2022 keynote explains the goals and motivation behind Carbon.
