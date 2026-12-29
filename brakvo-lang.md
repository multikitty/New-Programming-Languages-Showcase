# Brakvo (programming language)

### Description
Brakvo is a new programming language created in Juncos, Puerto Rico, with security by design. Programs run in a sandbox by default, with no access to a shell, the network, environment variables, or files, and there is no `eval`. File, network, database, and user-interface capabilities are off by default and must be enabled explicitly. Brakvo can be written in Spanish (with a `// brakvo:es` header) or in English, and it supports functions, closures, gradual typing, typed structures, pattern-style `segun`/`match`, error handling, and built-in tests.

### Developed by
Israel Requena Arzuaga ([shaseypr](https://github.com/shaseypr)), of Juncos, Puerto Rico.

### Developed in
Brakvo was created in 2026 in Juncos, Puerto Rico. Its own lexer, parser, and interpreter are written in Go. The current development version documented in the official repository is 0.4.0-dev.1. It can compile to native executables for Linux, Windows, macOS, and Android/ARM, as well as to WebAssembly (WASI and browser), by transpiling to Go.

### Sponsored by
No external sponsor is listed. Brakvo is free for individuals, including the playground and official binaries; Brakvo Cloud is paid by use. The Brakvo source code is under its owner's proprietary licence, while programs you write with Brakvo can be run and sold.

### Brief History
Brakvo began in 2026 as a new, independent language from Puerto Rico, designed so that Spanish speakers can program in Spanish while also supporting English syntax, with safety as a central goal: dangerous capabilities are denied by default and granted only through explicit flags.

### Advantages
- Secure by default: sandboxed programs, explicit capability flags, anti-SSRF network protections, and confined file access.
- Bilingual syntax: write in Spanish or English, with error messages in either language.
- Gradual typing and typed structures, checked when types are known.
- Native and WebAssembly compilation through Go, plus a free browser playground.
- Batteries included for files, HTTP, an embedded key-value database, and local user interfaces, all opt-in.

### Use Cases
Learning to program in Spanish or English, small tools and scripts, games, local web interfaces, and programs that need a safe, capability-based runtime.

### Future Outlook
Brakvo is in active early development (0.4 series). Its published roadmap includes items such as a real SQLite adapter; it does not yet have a package manager or imports between files.

### How to Learn
- Official website and playground: https://brakvo.pages.dev/
- Learn for free: https://brakvo.pages.dev/aprende.html
- Official repository: https://github.com/shaseypr/Brakvo
- Quick guide: https://github.com/shaseypr/Brakvo/blob/main/docs/guia.md
- Community: https://brakvo.pages.dev/comunidad.html
