# Third-Party Notices

Cockpit Auto Ambient Light is an independent SimHub plugin by Bruno Silva.

## SimHub

This plugin integrates with SimHub and reuses SimHub functionality exposed to
installed plugins and configured SimHub Ambient Lights devices.

SimHub is third-party software and is not owned by Bruno Silva. SimHub names,
logos, APIs, features, and related materials remain the property of their
respective owners.

This project is not affiliated with, endorsed by, sponsored by, or officially
supported by SimHub unless separately stated by SimHub's owner.

## OpenCvSharp and OpenCV

Cockpit mask refinement uses [OpenCvSharp 4.11.0.20250507](https://github.com/shimat/opencvsharp/tree/4.11.0.20250507)
and its Windows x64 [OpenCV runtime](https://www.nuget.org/packages/OpenCvSharp4.runtime.win/4.11.0.20250507).
Both run only in the plugin's 64-bit helper program. The downloaded native binary
comes from the upstream package. OpenCvSharp and OpenCV are licensed under
the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## ONNX Runtime

Cockpit depth analysis uses [ONNX Runtime 1.22.1](https://github.com/microsoft/onnxruntime/tree/v1.22.1)
by Microsoft. The downloaded Windows x64 native binary comes from the upstream
[NuGet package](https://www.nuget.org/packages/Microsoft.ML.OnnxRuntime/1.22.1).
ONNX Runtime is licensed under the [MIT License](https://github.com/microsoft/onnxruntime/blob/v1.22.1/LICENSE).

## Depth Anything V2 Small

Cockpit depth analysis uses the [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2)
Small model, from the [ONNX Community export](https://huggingface.co/onnx-community/depth-anything-v2-small-ONNX/tree/c3b67641fd837b2368757101311e5d21e511441e/onnx).
The model graph was adapted for CPU inference without retraining or
requantization; the downloaded weights keep the original bytes. The model is
licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## .NET Runtime

The helper program contains parts of the [.NET runtime](https://github.com/dotnet/runtime) by the .NET Foundation and
contributors, licensed under the [MIT License](https://github.com/dotnet/runtime/blob/main/LICENSE.TXT).

## Microsoft Visual C++ Runtime

The helper program comes with unmodified Microsoft Visual C++ 2015-2022 runtime files (Redistributable Code of
Visual Studio), copyright Microsoft Corporation, under the
[Visual Studio license terms](https://visualstudio.microsoft.com/license-terms/).

## Lighting Devices and Services

Philips Hue, Govee, and other supported device or service names are trademarks
or names of their respective owners.

This plugin does not grant any rights to third-party software, hardware,
services, trademarks, or APIs. Use of third-party products may be governed by
their own terms.
