# Gleam (programming language)

### Description

Gleam is a friendly, statically typed functional programming language "for building type-safe systems that scale". It compiles to Erlang, so it runs on the Erlang virtual machine (BEAM), and it can also compile to JavaScript to run in browsers and other JavaScript runtimes. Gleam has no null values and no exceptions, and its compiler is known for clear, helpful error messages.

### Developed by

Gleam was created by Louis Pilfold, a developer based in London, who still leads the project. It is developed in the open with many community contributors in the [gleam-lang](https://github.com/gleam-lang) GitHub organisation.

### Developed in

Development began in 2016, and the first numbered release followed in 2019. Gleam reached its first stable release, v1.0, on 4 March 2024. The compiler and all of its tooling are written in Rust and ship as a single binary. As of October 2026 the latest release is v1.19.

### Sponsored by

Gleam is funded through sponsorship from companies and individual supporters. As of October 2026, the Gleam website lists Lambda Class, Atuin, NineFX and n8n as its company sponsors.

### Brief History

Gleam started in 2016 as a way to bring a static type system to the Erlang ecosystem, and went through several redesigns before its first numbered release in 2019. A JavaScript target was added in 2021 (v0.16), so the same language can be used on the backend and the frontend. Version 1.0 in March 2024 marked the language and its core tooling as stable, and regular 1.x releases since then have focused on the language server, performance and developer experience.

### Advantages

- **Type safety**: a static type system with type inference catches mistakes at compile time, with no null values or exceptions to work around.
- **Concurrency**: on the BEAM, Gleam programs use actor-based concurrency with millions of lightweight processes and a garbage collector that never stops the world.
- **Interoperability**: Gleam can use packages written in Erlang and Elixir, and on the JavaScript target it generates TypeScript definitions.
- **Tooling**: the compiler, build tool, package manager, formatter and language server all come in one binary.
- **Simplicity**: the language is deliberately small, which makes it quick to learn and keeps code easy to read.

### Use Cases

- **Web backends and APIs** on the BEAM, benefiting from Erlang's fault tolerance.
- **Frontend web applications** compiled to JavaScript, for example with the Lustre framework.
- **Concurrent and distributed systems** such as chat services, job queues and real-time features.
- **Adding type safety to existing Erlang or Elixir projects** by writing new modules in Gleam.

### Future Outlook

Gleam is stable and growing. New 1.x releases arrive regularly without breaking existing code, and its ecosystem keeps expanding on the shared Erlang and Elixir package registry, Hex. Running on both the BEAM and JavaScript gives it a wide range of places to grow into.

### How to Learn

- **Language tour**: [tour.gleam.run](https://tour.gleam.run/) is an interactive tour that runs in the browser.
- **Documentation**: [gleam.run/documentation](https://gleam.run/documentation/).
- **Playground**: [playground.gleam.run](https://playground.gleam.run) for trying code without installing anything.
- **Packages**: [packages.gleam.run](https://packages.gleam.run) to search Gleam packages.
- **Exercises**: the [Gleam track on Exercism](https://exercism.org/tracks/gleam).
- **Community**: the [Gleam Discord server](https://discord.gg/Fm8Pwmy).
