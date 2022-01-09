Make sure that your project is [ready to run](https://github.com/Gordon-F/cargo-xcodebuild/wiki/Project-setup).

We need to boot a simulator device first. We can get a list of available simulator devices with `cargo xcodebuild`:

```shell
cargo xcodebuild boot

Simulator device id is required. List of avaliable devices:
SimulatorDevice { udid: "4F57337E-1AF2-4D30-9726-87040063C016", name: "iPhone 8", state: Shutdown }
....
```

Run a simulator:
```shell
cargo xcodebuild boot 4F57337E-1AF2-4D30-9726-87040063C016
```

You can specify the target simulator in Cargo.toml:
```toml
[package.metadata.android]
device_id = "4F57337E-1AF2-4D30-9726-87040063C016"
device_type = "simulator"
```
