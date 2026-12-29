# ext-onnxruntime-stubs

IDE and static-analysis stubs for the `onnxruntime` PHP extension (`OnnxRuntime\` namespace).

These declarations give PhpStorm / VS Code / PHPStan / Psalm the class, method,
parameter and return-type signatures for the objects exposed by the extension.
The method bodies throw `Error` on purpose: this package is for static analysis
and IDE completion only, not runtime use.

## Install

```bash
composer require --dev zydbkqf/ext-onnxruntime-stubs
```

The stubs track the [ext-onnxruntime](https://github.com/zydbkqf/ext-onnxruntime)
release they are generated against; install the stub version matching your
installed extension version.

## Contents

`OnnxRuntime\` classes: `Runtime`, `Session`, `SessionOptions`, `Tensor`,
`DeviceTensor`, `OrtValue`, `EpDevice`, `IoBinding`, `Task`, `Exception`,
`ConversionException`.

## License

MIT. See [LICENSE](LICENSE).
