# 王力仓库河南 · wangli-cpp

一个开箱可用的 C++17 项目骨架，构建系统用 CMake，可直接在 VS Code 里打开开发和调试。

> 说明：GitHub 仓库名只支持英文字母、数字和 `-` `_` `.`，中文会被自动替换成 `-`，所以仓库地址用了拼音 `wangli-cpp`，中文名保留在标题和描述里。

## 目录结构

```
wangli-cpp/
├── CMakeLists.txt      # 构建配置（C++17）
├── include/
│   └── utils.h         # 公共头文件
├── src/
│   ├── main.cpp        # 程序入口
│   └── utils.cpp       # 示例实现
└── .gitignore          # 忽略 build、.DS_Store 等
```

## 本地编译运行

```bash
# 生成构建目录
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug

# 编译
cmake --build build -j

# 运行
./build/wangli_cpp
```

预期输出：

```
Hello, 王力仓库河南!
3 + 4 = 7
你好，Wang Li，欢迎来到王力仓库河南！
```

## 在 VS Code 中开发

1. 打开 VS Code，`文件 → 打开文件夹` 选择本项目目录；
2. 安装扩展：**C/C++**（Microsoft）与 **CMake Tools**；
3. 底部状态栏选择编译器（如 Apple clang）与 `Debug` 配置，点 `Build` 即可编译运行；
4. 配置了 `CMAKE_EXPORT_COMPILE_COMMANDS=ON`，C/C++ 扩展能自动补全提示。

## 提交代码

```bash
git add .
git commit -m "描述这次改动"
git push
```
