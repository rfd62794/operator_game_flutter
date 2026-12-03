# operator_game_flutter

A Flutter front end for [OperatorGame](https://github.com/rfd62794/OperatorGame), the Rust slime dispatch simulator.

## What it does

The game logic stays in the OperatorGame Rust crate. This app shows it with a Flutter (Material 3) interface and talks to the Rust code through `flutter_rust_bridge` v2. The UI includes a dashboard and slime cards, and sends commands such as staging a slime, equipping a hat, launching a mission and renaming a slime. State is managed with Riverpod.

`CONSTITUTION.md` sets the split between the Rust core and the Flutter shell. `docs/` holds the UI parity spec and the hand-off notes.

## Requirements

- Flutter (Dart SDK 3.10 or newer)
- Rust toolchain
- A checkout of OperatorGame next to this folder: `rust/Cargo.toml` expects it at `../../OperatorGame` relative to the `rust` folder.

## Run

```
flutter pub get
flutter run
```

## Status

Archived on GitHub.

## License

MIT. Copyright (c) Robert Floyd Dugger (RFD IT Services). See `LICENSE`.
