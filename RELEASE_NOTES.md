## Windows x64 便携版

C++17 + OpenGL 3.3 实现的二维曼德博分形实时渲染器：GPU 双精度深度缩放、五套配色、辉光与自动旋转，内置 CPU 双精度校验。

### 运行方式

1. 解压整个文件夹（**不要只拿 exe**，着色器在 `shaders/` 里）；
2. 双击 `mandelbulb.exe`。

无需安装 Visual C++ 运行库（已静态链接），需要支持 OpenGL 3.3 的显卡驱动。系统要求 Windows 10 / 11 x64。

### 操作

| 输入 | 功能 |
| --- | --- |
| 左键拖动 | 平移复平面 |
| 右键拖动 | 旋转 |
| 滚轮 / 中键上下拖动 | 缩放 |
| `1`–`5` | 五套配色（经典蓝金、冰川、翡翠、紫晶、余烬） |
| `C` | 循环配色 |
| `Q` | 画质：均衡 → 精细 → 节能 |
| `G` | 开关辉光；`↑` / `↓` 调整强度（0–2） |
| `Space` | 自动旋转 |
| `F` | 30 / 60 FPS 上限 |
| `R` | 重置视图 |
| `Esc` | 退出 |

### 命令行

```text
mandelbulb.exe --capture preview.ppm --quality 2 --palette 1
mandelbulb.exe --verify
mandelbulb.exe --help
```

### 从源码构建

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded
cmake --build build --config Release --target mandelbulb
```

推送 `v*` 标签会由 GitHub Actions 自动编译并发布，无需本地打包。
