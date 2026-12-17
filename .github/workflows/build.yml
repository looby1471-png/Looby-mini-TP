name: Build LOOBY MiniTP

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: windows-2022
    timeout-minutes: 45

    steps:
      - uses: actions/checkout@v4

      - name: Extract source
        run: Expand-Archive -Path "LOOBY_MiniTP_v0.1_Windows_Build_Kit.zip" -DestinationPath source

      - name: Configure
        run: cmake -S source -B build -G "Visual Studio 17 2022" -A x64

      - name: Compile VST3
        run: cmake --build build --config Release --target MiniTPTest LoobyMiniTP_VST3

      - name: Test
        run: ctest --test-dir build -C Release --output-on-failure

      - name: Upload plugin
        uses: actions/upload-artifact@v4
        with:
          name: LOOBY-MiniTP-Windows
          path: build/LoobyMiniTP_artefacts/Release/VST3/
          if-no-files-found: error
          retention-days: 14
