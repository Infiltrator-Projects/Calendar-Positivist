# Positivist Calendar source history

The C++20 implementation replaces the engine at [1eea062a8703](https://github.com/Infiltrator-Projects/Calendar-Positivist/tree/1eea062a870316f4a864402dde30f7dea55ad52c). That revision supplies the compatibility target, calendar conventions, published data, label vocabulary and regression vectors. Historical audits and the packaged guide describe that lineage.

Common 1.19.98 provides ABI declarations and the external fixture checker. See [the manifest](SOURCE-MANIFEST.json) for the exact revision and compiled inputs. Packaging and ABI test infrastructure follow the World Calendar C++20 project.

Run `bash tools/refresh.sh` after changing tracked build inputs, then run `make check` and `make sanitise`. Generated objects and build directories are disposable.
