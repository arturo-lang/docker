<div align="center">

<h1>Arturo Docker Images</h1>

### Official Docker images for the Arturo programming language

![License](https://img.shields.io/github/license/arturo-lang/docker?style=for-the-badge) [![Docker Pulls](https://img.shields.io/docker/pulls/arturolang/arturo?style=for-the-badge)](https://hub.docker.com/r/arturolang/arturo)

</div>

---

<!--ts-->
   * [Quick Start](#quick-start)
   * [Available Tags](#available-tags)
   * [Usage Examples](#usage-examples)
      * [Interactive REPL](#interactive-repl)
      * [Run a Local Script](#run-a-local-script)
      * [Run Inline Code](#run-inline-code)
      * [Use the UI Variant](#use-the-ui-variant)
      * [Use Nightly Builds](#use-nightly-builds)
   * [Contributing](#contributing)
      * [Build Images](#build-images) 
   * [License](#license)
<!--te-->

---

## Quick Start
```bash
# Run REPL
docker run -it arturolang/arturo

# Run a script
docker run -v $(pwd):/workspace arturolang/arturo script.art

# Run inline code
docker run arturolang/arturo -e "print 'Hello, World!'"
```

## Available Tags

| Tag | Description |
|-----|-------------|
| `latest` | Stable build (default) - fully static, tiny Alpine image |
| `ui` | Stable build with UI support (webview, dialogs, clipboard) |
| `nightly` | Nightly build |
| `nightly-ui` | Nightly build with UI support |

> [!NOTE]
> Not sure which variant to use? The only difference is UI support (`webview`, `dialog`, `popup`, `clipboard`...), which needs GTK & WebKit - and, inside a container, most likely you won't need it 😉

> [!CAUTION]
> **Tag naming clarification:** In Arturo's context, "latest" typically refers to nightly builds. However, following Docker Hub conventions, the `:latest` tag here points to the **stable** release (our recommended default). For nightly builds, use the `:nightly` or `:nightly-ui` tags explicitly.

## Usage Examples

### Interactive REPL
```bash
docker run -it arturolang/arturo
```

### Run a Local Script
```bash
docker run -v $(pwd):/workspace arturolang/arturo script.art
```

### Run Inline Code
```bash
docker run arturolang/arturo -e "print 'Hello from Docker!'"
```

### Use the UI Variant
```bash
docker run -it arturolang/arturo:ui
```

### Use Nightly Builds
```bash
# Nightly
docker run -it arturolang/arturo:nightly

# Nightly, with UI
docker run -it arturolang/arturo:nightly-ui
```

## Contributing

Want to build and test the images locally? That's actually quite straightforward! :)

### Build Images

```bash
# Stable
docker build -f Dockerfile-stable -t arturo:latest .

# Stable, with UI
docker build -f Dockerfile-stable.ui -t arturo:ui .

# Nightly
docker build -f Dockerfile-latest -t arturo:nightly .

# Nightly, with UI
docker build -f Dockerfile-latest.ui -t arturo:nightly-ui .
```

---

## License

MIT License

Copyright (c) 2019-2026 Yanis Zafirópulos (aka Dr.Kameleon)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
