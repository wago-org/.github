<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/wago-org/.github/raw/main/profile/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/wago-org/.github/raw/main/profile/banner-light.svg">
    <img src="https://github.com/wago-org/.github/raw/main/profile/banner-light.svg" alt="wago" width="100%">
  </picture>
</h1>

<p align="center">
  <a href="https://wago.sh">website</a> ·
  <a href="https://docs.wago.sh">docs</a> ·
  <a href="https://plugins.wago.sh">plugins</a> ·
  <a href="https://wago.sh/#performance">benchmarks</a> ·
  <a href="https://wago.sh/discord">discord</a> ·
  <a href="https://github.com/sponsors/JairusSW">sponsor</a>
</p>

Hi there! We build [Wago](https://github.com/wago-org/wago), a wonderfully quick, compact, and extensible WebAssembly runtime for Go. It compiles Wasm straight to native machine code, in pure Go, no CGO.

Wago is still in beta. If you'd like a hand in where it goes next, come say hi on [Discord](https://wago.sh/discord).

**Principles**

- **Fast and light** A few kilobytes of RAM, 5x quicker compiles and 1.9x faster execution than wazero.
- **Pure Go** Embed it without CGO and keep plain `go build` and cross-compilation.
- **Correct** We pass the [official WebAssembly test suite](https://github.com/WebAssembly/testsuite), millions of fuzzes, and real-world corpora.
- **Small core** WASI, the Component Model, networking and other host capabilities live outside the runtime as plugins.

**Projects**

- **[wago](https://github.com/wago-org/wago)** The runtime, CLI, and standalone-executable compiler
- **[wasi](https://github.com/wago-org/wasi)** WASI capabilities for Wago
- **[component-model](https://github.com/wago-org/component-model)** Component Model plugin
- **[net](https://github.com/wago-org/net)** Bounded, capability-gated networking: TCP, UDP, DNS, TLS and more
- **[workers](https://github.com/wago-org/workers)** Bounded, composable worker primitives for plugins
- **[plugins](https://github.com/wago-org/plugins)** Our attempt to make Wago infinitely extendable, driven by you

**Get started**

```sh
curl -fsSL https://install.wago.sh/unix | sh
```

Then follow [getting started](https://docs.wago.sh/getting-started), or [embed Wago in Go](https://docs.wago.sh/guides/embed-wago).

**Get involved**

- **Found something off?** [File an issue](https://github.com/wago-org/wago/issues)
- **Want to build a plugin?** Browse [plugins.wago.sh](https://plugins.wago.sh) and the [docs](https://docs.wago.sh)
- **Find it useful?** Wago is built free of charge. [Sponsoring](https://github.com/sponsors/JairusSW) keeps it moving.

<p align="center">
  <sub>Pronounced wag-oh.</sub>
</p>
