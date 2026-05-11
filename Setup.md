# Setup

## Prerequisites

- An NVIDIA GPU and a current driver. Check `nvidia-smi` — the "CUDA Version" column tells you which CUDA major.minor your driver can JIT-link PTX from.
- A CUDA toolkit installed (any 13.x; future majors as they ship). `nvcc` must be reachable: on PATH (Linux) or via `%CUDA_PATH%` (Windows — the CUDA installer sets that env var automatically).
- The .NET 8 SDK.
- On Windows: Visual Studio 2022 with the **Desktop development with C++** workload. The samples drive `nvcc` through `cl.exe` 16.5+ and pass `/Zc:preprocessor` so CUDA's CCCL headers compile cleanly.

## Install the dotnet tool

```
dotnet tool install -g Hybridizer
```

This installs the `hybridizer` CLI globally. Update with:

```
dotnet tool update -g Hybridizer
```

## Build and run a sample

```
git clone https://github.com/hybridizer-io/hybridizer-basic-samples.git
cd hybridizer-basic-samples/src/1.Simple/HelloWorld
dotnet run
```

The build does, in order:
1. `dotnet build` produces the C# assembly under `bin/x64/Debug/net8.0/`.
2. A `DetectCudaVersion` MSBuild target invokes `nvcc -V` to discover the installed CUDA major.minor.
3. The `hybridizer` CLI is invoked: it transpiles the `[EntryPoint]` and `[Kernel]` methods to CUDA C++, JIT-compiles them to PTX via nvrtc (matching the detected CUDA toolkit), and emits a `*_CUDA.dll` host wrapper with the cubin embedded.
4. The .NET sample loads that wrapper via `SatelliteLoader.Load()` and dispatches kernels through a `dynamic wrapped = runner.Wrap(...)` proxy.

## Pinning a specific CUDA toolkit

If you keep several CUDA versions side by side and want to force one (e.g. your driver only supports 13.1 but `nvcc` on PATH is 13.2):

```
dotnet build -p:CUDAVersion=13.1
```

The launcher will resolve nvrtc against `/usr/local/cuda-13.1/lib64/libnvrtc.so.13.1.*` (Linux) or `%CUDA_PATH_V13_1%\bin\x64\nvrtc64_*.dll` (Windows), so the produced PTX is one your driver will JIT-link.
