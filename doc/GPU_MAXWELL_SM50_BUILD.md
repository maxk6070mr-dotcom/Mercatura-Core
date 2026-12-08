# Mercatura Core GPU Mining — GeForce 840M (Maxwell, sm_50)

این مستند راهنمای ساخت، configure و اجرای نسخه آزمایشی Mercatura Core v1.0.3
برای کارت گرافیک NVIDIA GeForce 840M با معماری Maxwell و CUDA Compute Capability 5.0 (sm_50) است.

## 1. پیش‌نیازهای سخت‌افزاری

| Composant |حداقل|توصیه شده|
|-----------|-----|----------|
| GPU | NVIDIA GeForce 840M (Maxwell GM108) | GeForce 840M یا بالاتر Maxwell/Pascal |
| Compute Capability | sm_50 | sm_50 |
| VRAM | 2 GiB (DDR3) | 2 GiB+ |
| Host CPU | x86_64 | x86_64 |
| RAM | 8 GiB | 16 GiB+ |

> **هشدار:** GeForce 840M معمولاً ۱۲۸ MiB Scratchpad V1 (MercaHash V1) را می‌پذیoudre، اما برای Throttling و حرارت به MercaHash V2 (۱۶ MiB Scratchpad) اولویت بدهید.

## 2. پیش‌نیازهای نرم‌افزاری (Windows)

| Komponente | نسخه | نکته |
|------------|------|------|
| Visual Studio 2022 | 17.0+ | workload C++ Desktop |
| MSVC toolset | v143 (14.40) | **الزامی برای CUDA 12.8** |
| CUDA Toolkit | **12.8.1** | CUDA 13+ sm_50 را پشتیبانی نمی‌کند |
| CMake | 3.22+ | Ninja Multi-Config |
| Ninja | 1.11+ | برای CMake Presets |
| Git | 2.x+ | برای کلون sporadic |

### نصب CUDA 12.8.1 (Windows)
Installer: `cuda_12.8.1_572.61_windows.exe`
اجزای مورد نیاز:
- `nvcc_12.8` (کامپایلر CUDA)
- `cudart_12.8` (CUDA Runtime)
- `visual_studio_integration_12.8` (اتصال به MSVC)

بعد از نصب متغیرهای محیطی زیر را تنظیم کنید:
```
CUDA_PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.8
CUDA_PATH_V12_8=%CUDA_PATH%
CudaToolkitDir=%CUDA_PATH%\bin\
```

## 3.Configure و ساخت

از دایرکتوری ریشه ریپازیتوری (`source/`):

```powershell
# Configure با Preset sm_50
cmake --preset vs2022-gpu-sm50-static

# Build همه targetها
cmake --build build --preset vs2022-gpu-sm50-build
```

یا دستی:

```powershell
cmake -B build -G "Ninja Multi-Config" `
  -DCMAKE_BUILD_TYPE=Release `
  -DBUILD_GUI=ON -DBUILD_TESTS=ON -DBUILD_DAEMON=ON -DBUILD_CLI=ON `
  -DENABLE_IPC=OFF -DWITH_ZMQ=OFF -DWITH_DBUS=OFF -DWITH_QRENCODE=OFF `
  -DWITH_CUDA_MINING=ON -DWITH_OPENCL_MINING=OFF `
  -DCMAKE_CUDA_ARCHITECTURES=50-real;50-virtual `
  -DCMAKE_CUDA_RUNTIME_LIBRARY=Static

cmake --build build --config Release --parallel 4 `
  --target mercaturad mercatura-cli mercatura-qt test_bitcoin test_cuda_backend_host mercatura-gpu-check
```

### نکات مهم CMake
- `CMAKE_CUDA_ARCHITECTURES=50-real;50-virtual`: تولید cubin واقعی برای sm_50 و PTX forward-compatible.
- `CUDA_RUNTIME_LIBRARY=Static`:ランтайم CUDA را استاتیک.link می‌کند (برای بسته ZIP مستقل).
- `WITH_CUDA_MINING=ON`: فعال‌سازی بک‌ند CUDA.
- `ENABLE_IPC=OFF` در Windows: IPC به صورت پیش‌فرض غیرفعال است.

## 4. اجرای تست‌های نرم‌افزاری (بدون سخت‌افزار CUDA)

टेस्टهای host-side (بدون نیاز به GPU فیزیکی):

```powershell
# تست‌های GPU/ماینینگ
.\build\bin\Release\test_bitcoin.exe `
  --run_test=worker_limits_tests,cpu_miner_tests,mining_statistics_tests,gpu_miner_tests,`
  mercahash_gpu_tests,mercahash_gpu_sync_tests,mercahash_v2_tests,cuda_binding_tests,`
  gpu_capacity_tests,gpu_scheduling_tests

# تست CUDA backend host (mock CUDA runtime)
.\build\bin\Release\test_cuda_backend_host.exe

# بررسی وجود دستگاه CUDA (برای runner بدون GPU کد خروج ۷۷ برگرداند)
.\build\bin\Release\mercatura-gpu-check.exe --list
```

> **نتیجه mong东道主 بدون GPU:** `mercatura-gpu-check --list` کد خروج `77` برمی‌گرداند (هاتفزار CUDA در دسترس نیست). این انتظار دارد و خطا نیست.

### تست‌های PoW (`pow_tests.cpp`)

```powershell
.\build\bin\Release\test_bitcoin.exe `
  --run_test=mercahash_genesis_vectors,mercahash_development_genesis_miner,`
  mercahash_genesis_pow,dgw_parameters,dgw_startup_holds_launch_difficulty,`
  min_difficulty_delay_rule,min_difficulty_timeout_removal_activation
```

## 5. بسته‌بندی ZIP مستقل (Windows CUDA sm_50)

```powershell
$stage = "build/package-sm50"
New-Item -ItemType Directory -Force -Path $stage | Out-Null

# EXE chính
Copy-Item "build\bin\Release\mercatura-qt.exe" $stage

# windeployqt (از vcpkg installé)
$installed = "build\vcpkg_installed\x64-windows"
$qtDeploy = Get-ChildItem (Join-Path $installed 'tools') -Filter 'windeployqt.exe' -Recurse | Select-Object -First 1
$env:PATH = "$(Join-Path $installed 'bin');$env:PATH"
& $qtDeploy.FullName --release --compiler-runtime --no-translations --dir $stage "$stage\mercatura-qt.exe"

# کپی DLLهایrun-time
Get-ChildItem "$installed\bin" -Filter '*.dll' -File | Copy-Item -Destination $stage -Force
Get-ChildItem "build\bin\Release" -Filter '*.dll' -File | Copy-Item -Destination $stage -Force

# اسناد و مجوز
Copy-Item COPYING, README.md, 'doc/native-cpu-mining.md' $stage

# ZIP
Compress-Archive -Path (Join-Path $stage '*') -DestinationPath "mercatura-v1.0.3-windows-x64-cuda-sm50.zip" -Force
```

محتوا ZIP تولید شده:
- `mercatura-qt.exe` (GUI)
- Qt6 DLLها (Core, Gui, Widgets, Network)
- `sqlite3.dll`, `zlib1.dll`, `libpng16.dll`, `pcre2-16.dll`, `qrencode.dll`
- `vc_redist.x64.exe` (Visual C++ Redistributable)
- پلاگین‌های Qt (platforms, imageformats, styles, tls)

## 6. محدودیت‌های GeForce 840M

| محدودیت | توضیح | راه‌حل |
|----------|-------|--------|
| VRAM ~2 GiB | Scratchpad V1 (۱۲۸ MiB) presque تمام VRAM را اشغال می‌کند | از **MercaHash V2** (۱۶ MiB) استفاده کنید |
| Maxwell sm_50 | CUDA 13+ sm_50 را حذف کرده است | حتماً **CUDA 12.8** استفاده شود |
| دمای لپ‌تاپ | 840M در لپ‌تاپ‌ها داغ می‌شود | محدود کردن تعداد contextها و throttle |
| بدون monitor | mining headless ممکن است با TDR مواجه شود | WDDM TDR delay را افزایش دهید |

## 7. مسیر جایگزین CPU

اگر CUDA در دسترس نباشد، Mercatura به صورت خودکار به CPU mining بازمی‌گردد:
- `-gpu=0` یا حذف `--gpu` برای CPU-only
- `mercahash_cpu_batch.cpp` بک‌ند CPU با AVX2 (در Release -O3)

## 8. معیار پایان کار

- [ ] کد بدون خطای کامپایل (با CUDA 12.8 + MSVC v143)
- [ ] `test_bitcoin` تست‌های GPU/ماینینگ موفق
- [ ] `test_cuda_backend_host` موفق (mock CUDA)
- [ ] `mercatura-gpu-check --list` کد خروج ۷۷ (بدون سخت‌افزار CUDA)
- [ ] ZIP مستقل تولید شده
- [ ] اجرای واقعی روی GeForce 840M نیازمند self-hosted runner با GPU فیزیکی است

## 9. مواردی که به دلیل نبود سخت‌افزار قابل آزمایش نیست

- اجرای kernel CUDA روی GeForce 840M واقعی
- اندازه‌گیری نرخ هش (hashrate) روی 840M
- تست ثبات حرارتی و تریگر TDR
- تست انش 올리에 (overclocking/underclocking)

این موارد باید در محیط هدف (لپ‌تاپ با GeForce 840M) به صورت무直接 آزمایش شوند.
