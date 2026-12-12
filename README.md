# Qt6 bindings for the Lumen programming language.

## C bindings

This Lumen library depends on [qt6c](https://github.com/nomad-software/qt6c).

## Usage

Add to your project's `lumen.toml`:

```toml
[modules]
qt6 = "./modules/lumen-qt6"

[build]
libdirs = ["./libs/qt6c/build-static"]
cflags = ["-Xlinker", "-rpath", "-Xlinker", "./libs/qt6c/build-static"]
libs = ["qt6c_qtwidgets", "qt6c_qtgui", "qt6c_qtcore", "qt6c_rt", "Qt6Widgets", "Qt6Gui", "Qt6Core", "stdc++"]
```

Import individual classes from `qt6.<module>.<class_lower>` and types/enums/upcasts from `qt6.<module>_types`.
