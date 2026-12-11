# <small>`Squirrel.Mac` _but without signature verification_</small>

The Electron updater component for macOS, with signature verification removed.<br>
So that you can auto update your app without having to pAy aPpLe.

You should not use this in production.

<img width="200" src="https://github.com/user-attachments/assets/fc3ed443-04ad-480d-8ba8-9636167077a3"/>

## Just give me the binaries

[`--> Releases <--`](https://github.com/zetaloop/Squirrel.Mac/releases)

## Build my own

- Set up your build environment
  - Xcode
  - `npm install -g @electron/build-tools`

- Get the Squirrel.Mac code
    ```bash
    git clone https://github.com/Squirrel/Squirrel.Mac.git
    cd Squirrel.Mac
    cp standalone.gclient .gclient
    e d gclient sync
    ```

- Apply this patch to remove the signature verification logic
    ```bash
    curl https://raw.githubusercontent.com/zetaloop/Squirrel.Mac/refs/heads/mod/refactor_remove_signature_verification_logic.patch | git am
    ```

- Generate build configs
    ```bash
    buildtools/mac/gn gen out/Release-arm64 --args='is_debug=false target_cpu="arm64" use_lld=false'
    buildtools/mac/gn gen out/Release-x64 --args='is_debug=false target_cpu="x64" use_lld=false'
    ```

- Build
    ```bash
    # arm64
    third_party/ninja/ninja -C out/Release-arm64 squirrel_framework
    rm out/Release-arm64/Squirrel.framework/Headers
    rm -r out/Release-arm64/Squirrel.framework/Versions/A/Headers

    # x64
    third_party/ninja/ninja -C out/Release-x64 squirrel_framework
    rm out/Release-x64/Squirrel.framework/Headers
    rm -r out/Release-x64/Squirrel.framework/Versions/A/Headers

    # Universal
    ditto out/Release-arm64/Squirrel.framework out/Release-universal/Squirrel.framework
    lipo -create out/Release-arm64/Squirrel.framework/Squirrel out/Release-x64/Squirrel.framework/Squirrel -output out/Release-universal/Squirrel.framework/Versions/A/Squirrel
    lipo -create out/Release-arm64/Squirrel.framework/Resources/ShipIt out/Release-x64/Squirrel.framework/Resources/ShipIt -output out/Release-universal/Squirrel.framework/Versions/A/Resources/ShipIt
    ```

- Package
    ```bash
    ditto -c -k -X --norsrc --noqtn --keepParent out/Release-arm64/Squirrel.framework out/Squirrel-arm64.zip
    ditto -c -k -X --norsrc --noqtn --keepParent out/Release-x64/Squirrel.framework out/Squirrel-x64.zip
    ditto -c -k -X --norsrc --noqtn --keepParent out/Release-universal/Squirrel.framework out/Squirrel-universal.zip
    ```
- You'll find these in the `out` directory:

  `Squirrel-arm64.zip`<br>
  `Squirrel-x64.zip`<br>
  `Squirrel-universal.zip`
