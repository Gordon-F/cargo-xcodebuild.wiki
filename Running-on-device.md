Make sure that your project is [ready to run](https://github.com/Gordon-F/cargo-xcodebuild/wiki/Project-setup).

Running on a connected device required a few manual steps:
1. Connect your device via USB.
2. Make sure you [**trust** your computer](https://support.apple.com/en-us/HT202778).
3. Build project:
    ```shell
    cargo xcodebuild build
    ```
4. Open generated project in xcode:
    ```shell
    cargo xcodebuild open
    ```
5. The first launch must be done through Xcode. Hit the Run button.
6. [Trust your developer certificate](https://support.apple.com/en-us/HT204460).
7. All other launches can be done with a simple command:
    ```shell
    cargo xcodebuild run
    ```

You can specify the target device in Cargo.toml:
```toml
[package.metadata.android]
device_id = "XXXX"
device_type = "device"
```
