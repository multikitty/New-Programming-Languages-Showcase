# Roc (programming language)

### Description

Roc is a fast, friendly, functional programming language. It is statically typed with full type inference: the compiler can work out the type of every expression in a program, even when there are no type annotations at all. Roc compiles to machine code or WebAssembly.

A distinctive part of Roc is its platform model. Every Roc application runs on exactly one platform, which pairs a Roc API with a "host" written in a lower-level language such as C, Rust or Zig. The platform decides what the application can do (for example run as a command-line tool, a web server or a plugin), while the application itself is written in pure Roc.

### Developed by

Roc was created by Richard Feldman, who is known for his work in the Elm community, and is built by open source contributors in the [roc-lang](https://github.com/roc-lang) GitHub organisation. The project follows a BDFN ("benevolent dictator for now") leadership model.

### Developed in

Work on Roc began around 2019; the [roc-lang/roc](https://github.com/roc-lang/roc) repository dates from January 2019. The original compiler was written in Rust. In 2025 the team started rewriting it from scratch in Zig, and the new compiler reached feature parity with the old one in July 2026.

### Sponsored by

Donations go through the Roc Programming Language Foundation, a US 501(c)(3) nonprofit that funds contributors to work on Roc. As of October 2026, the corporate sponsors listed on the Roc website are Lambda Class, ohne-makler and Martian, alongside many individual sponsors.

### Brief History

Roc describes itself as "a direct descendant of Elm". It keeps Elm's focus on friendliness, helpful compiler errors and pure functional programming, and brings it outside the browser to command-line tools, servers and other native programs. The name refers to the mythical bird, and its origami bird logo is a nod to Elm's tangram logo.

The project spent its first years on a compiler written in Rust. Architectural problems across several compiler phases, along with slow build times, led the team to rewrite the compiler in Zig instead of fixing it piece by piece. After reaching feature parity in July 2026, the team aims to ship Roc's first numbered release, 0.1.0, later in 2026.

### Advantages

- **Type inference**: every type in a program can be inferred, so annotations are optional but are still checked when present.
- **Simple functional design**: a single paradigm with a small number of simple language primitives keeps code predictable and easy to test.
- **Performance**: Roc compiles to native machine code or WebAssembly and is designed to "build fast and run fast".
- **Platforms**: one language can target very different environments, and each application can only do the I/O its platform exposes.
- **Friendliness**: the syntax, compiler messages and bundled tools are all designed with ease of use in mind.

### Use Cases

Roc has not had a numbered release yet, so today it is mostly used for experiments and hobby projects. Its platform model is aimed at:

- command-line tools and scripts;
- web servers;
- embedding Roc in programs written in other languages, for example as a plugin or scripting language;
- WebAssembly, including running the full compiler in the browser without a backend server.

### Future Outlook

The next goal is version 0.1.0, the first numbered release, built on the new Zig compiler. The rewrite also made room for features such as hot code loading and better cross-compilation. Until 0.1.0 ships, the language and its tools can still change between builds.

### How to Learn

- **Official website**: [roc-lang.org](https://www.roc-lang.org) has an overview of the language and a FAQ.
- **Tutorial**: the [mini tutorial for the new compiler](https://github.com/roc-lang/roc/blob/main/docs/mini-tutorial-new-compiler.md) in the Roc repository.
- **Examples**: [roc-lang.org/examples](https://www.roc-lang.org/examples), built and tested with the current compiler.
- **Source code**: [github.com/roc-lang/roc](https://github.com/roc-lang/roc).
- **Community**: the [Roc Zulip chat](https://roc.zulipchat.com) is the most active place to ask questions, and there is a monthly online meetup.
