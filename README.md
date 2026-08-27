# `material_ui` pana WebAssembly reproduction

This minimal Flutter package imports `package:material_ui/material_ui.dart`.

Flutter successfully compiles it to WebAssembly:

```console
flutter pub get
flutter build web --wasm
```

The included GitHub Actions workflow runs the same package through pana 0.23.18 and 0.23.5, prints their tags, and
requires `is:wasm-ready`. The 0.23.5 job succeeds, while the 0.23.18 job fails because the tag is missing:

```console
dart pub global activate pana 0.23.18
dart pub global run pana:pana --json --no-warning --no-dartdoc . | tee pana.json
jq -e '.tags | any(. == "is:wasm-ready")' pana.json
```

This version is pinned because pana 0.23.5 reports `is:wasm-ready`, while the pdfrx Linux CI using pana 0.23.18 does
not. On Windows, pana 0.23.18 currently fails earlier because of an unrelated sandbox-path validation error, so the
tag comparison must be run on Linux.

The suspected input difference is the direct `dart:io` import in `material_ui/lib/src/about.dart`. The application
does not use `AboutDialog` or any other API from that source file.
