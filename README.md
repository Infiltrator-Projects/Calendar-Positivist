# Positivist Calendar

Auguste Comte’s Positivist calendar commemorates figures in human history. Its thirteen months, beginning with Moses and ending with Bichat, have four weeks each. The numbered era starts in 1789. The two end festivals have a different status from the numbered weekly dates.

The InfiltratorOS calendar resource `positivist` implements the rules in the [Positivist Calendar manual](docs/GUIDE.pdf). The PDF includes the historical convention, calculations, numerical limits, worked examples, vocabulary, public interface, reconstruction procedure and tests.

- [History, cultural use and regional variants](docs/HISTORY.md) · also in the [manual](docs/GUIDE.pdf#page=15) from page 15
- [Source history](SOURCE.md)

## Build and verify

Use a native GNU/Linux C++20 toolchain with Make, Bash and binutils. The public declarations are included. No Common source checkout or third-party development library is required for a normal build or test.

```sh
make -j2
make check
make audit-authorities
make sanitise
```

The portable resource is `build/Positivist Calendar.so`. Use `make deb` in a clean Git checkout for the portable Debian package or `make native-deb` for profile-guided compilation. The existing release workflow retains its source and Common revision identities.

## Model boundary

This is a reform proposal. Historical dates were not automatically issued under it. Passing events through the interface must preserve their absolute order, including across days outside the proposed week.

## Installed files

The portable and native packages install `/System/Libraries/Calendars/Positivist.so` and `/System/Resources/Manuals/Calendars/Positivist.pdf`. The package identifier remains `calendar-positivist`.
