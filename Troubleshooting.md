# Troubleshooting

File an issue at <https://github.com/hybridizer-io/hybridizer-basic-samples/issues> if none of the below apply.

## `cuLinkAddData (222)` — "the provided PTX was compiled with an unsupported toolchain"

The driver is older than the nvrtc that produced the PTX. Two ways to fix:

1. **Update the NVIDIA driver.** Match or exceed the CUDA toolkit you're using. Check `nvidia-smi`'s "CUDA Version" — that is the highest CUDA the driver can JIT-link.
2. **Pin to an older CUDA toolkit** that your driver supports:
   ```
   dotnet build -p:CUDAVersion=<driver-supported-major.minor>
   ```
   Requires that CUDA toolkit to actually be installed (e.g. `/usr/local/cuda-13.1/` on Linux, `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.1\` on Windows).

## `MSVC/cl.exe with traditional preprocessor` (Windows, CUDA 12.x / 13.x)

CCCL — the C++ Core Libraries shipped with modern CUDA toolkits — requires MSVC's standard-conforming preprocessor. The samples already pass `-Xcompiler /Zc:preprocessor` to `nvcc`. If you adapted the build outside `Directory.Build.targets`, add that option. Don't define `CCCL_IGNORE_MSVC_TRADITIONAL_PREPROCESSOR_WARNING` — it silences the warning but the underlying macro-expansion bugs still hit.

## `Failed to detect CUDA version from nvcc -V`

`nvcc` isn't reachable from the MSBuild process. Verify:
- Linux: `which nvcc` returns a path. The samples probe `/usr/local/cuda/bin/nvcc` (canonical symlink) — if your install isn't there, set `CUDAVersion` explicitly.
- Windows: `%CUDA_PATH%` is set (open a fresh shell after the CUDA installer runs). The samples probe `"%CUDA_PATH%\bin\nvcc"`.

## `HYB_NVRTC_PATH not set` / nvrtc resolution errors

Means the C# launcher could not locate an nvrtc matching `--jit-cuda-version`. Install the CUDA toolkit for the version you asked for, or pass a `--jit-cuda-version` matching an installed one. The probe order:
- Linux: `/usr/local/cuda-{X.Y}/lib64/libnvrtc.so.{X}.{Y}.*` then `/usr/local/cuda/lib64`.
- Windows: `%CUDA_PATH_V{X}_{Y}%\bin\x64\nvrtc64_*.dll` then `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v{X.Y}\bin\x64`.

## `dotNet_Reactor` / obfuscation warnings at runtime

Hybridizer's own assemblies are obfuscated. If your environment blocks anti-tamper / anti-debug instrumentation (rare — usually corporate EDR), the tool may refuse to start. There is no flag to bypass; allow-list the install location.

## Removing the tool

```
dotnet tool uninstall -g Hybridizer
```

To also clear any cached package version:

```
dotnet nuget locals all --clear
```
