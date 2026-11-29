# bRPC 本地开发编译指南

在 Ubuntu 上，可以用 CMake 将 bRPC 编译到仓库根目录的 `build/`，安装到 `build/install/`，再单独编译 Echo 示例来观察 RPC 调用。修改库代码后，可以只构建并运行相关的单元测试。

## 安装编译依赖

项目要求 CMake 3.16 或更高版本。Ubuntu 可通过 APT 安装基础依赖。

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake git libssl-dev libgflags-dev \
  libprotobuf-dev libprotoc-dev protobuf-compiler libleveldb-dev zlib1g-dev
```

## 编译并安装 bRPC

以下命令从仓库根目录配置、构建并安装 bRPC。

```bash
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
  -DBUILD_SHARED_LIBS=ON \
  -DCMAKE_INSTALL_PREFIX="$PWD/build/install"

cmake --build build --parallel 6
cmake --install build
```

- `Debug` 提供源码调试信息并保留 `DCHECK`。仓库的公共编译选项仍包含 `-O2`，因此 GDB 单步时可能跳行，部分变量也可能被优化掉。
- `CMAKE_EXPORT_COMPILE_COMMANDS=ON` 生成 `build/compile_commands.json`。编辑器可以让 clangd 从 `build/` 读取它，获取编译参数和头文件路径。
- `BUILD_SHARED_LIBS=ON` 同时生成 `libbrpc.a` 和 `libbrpc.so`。默认构建 `rpc_press` 等工具，并使用 bRPC 自带的日志实现。需要接入 Google 的 glog 时，安装 glog 开发包并设置 `-DWITH_GLOG=ON`。

`cmake --build build` 将库编译到 `build/output/lib/`。随后 `cmake --install build` 把库和头文件分别放入 `build/install/lib/` 和 `build/install/include/`。安装到仓库自己的目录可以用当前用户执行。首次配置时省略 `CMAKE_INSTALL_PREFIX`，Ubuntu 上的默认安装位置通常是 `/usr/local`。

如果已经配置过 `build/`，可以用这条命令更新安装前缀。CMake 会沿用缓存中的其余设置。

```bash
cmake -S . -B build -DCMAKE_INSTALL_PREFIX="$PWD/build/install"
```

## 构建并运行 Echo

Echo 是独立的 CMake 项目，依赖上一步安装好的 bRPC。下面的命令从仓库根目录进入示例目录，再配置和构建 Echo。

```bash
cd example/echo_c++
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
  -DLINK_SO=ON \
  -DCMAKE_PREFIX_PATH="$PWD/../../build/install"
cmake --build build --parallel 6
```

`CMAKE_PREFIX_PATH` 指向本地安装目录，`LINK_SO=ON` 选择共享库。如果 Echo 的 CMake 缓存已指向另一份 bRPC，在配置命令末尾加上 `-U BRPC_INCLUDE_PATH -U BRPC_LIB`，让 CMake 重新查找。

在两个终端分别运行服务端和客户端。两个终端的工作目录都是 `example/echo_c++`。

```bash
./build/echo_server -listen_addr=127.0.0.1:8000
```

```bash
./build/echo_client -server=127.0.0.1:8000
```

客户端会打印包含 `hello world` 的响应。验证后可以用 `Ctrl+C` 停止两个进程。

在 `example/echo_c++` 目录下检查客户端的动态库依赖和实际库路径。

```bash
readelf -d build/echo_client
ldd build/echo_client
```

`readelf -d` 的 `NEEDED` 条目应包含 `libbrpc.so`。`ldd` 会给出实际解析的路径，它应指向仓库根目录下的 `build/install/lib/libbrpc.so`。

只修改 Echo 源码时，在示例目录重新构建即可。修改 bRPC 的内部实现且保持二进制兼容时，重新编译并安装 bRPC，再重启 Echo 进程即可观察改动。

## 按需运行单元测试

测试源码位于 `test/`。例如，`test/base64_unittest.cc` 检查 Base64 编解码结果。CMake 默认关闭测试构建，首次开启时会联网下载仓库指定版本的 GoogleTest。

以下命令从仓库根目录启用测试构建，再编译并运行 Base64 测试。

```bash
sudo apt-get install -y libgoogle-perftools-dev
cmake -S . -B build -DBUILD_UNIT_TESTS=ON
cmake --build build --target test_butil --parallel 6
./build/test/test_butil --gtest_filter='Base64Test.*'
```

如果使用 CMake 4 并遇到旧版依赖的策略兼容性报错，在配置命令中加上 `-DCMAKE_POLICY_VERSION_MINIMUM=3.5`。`--gtest_filter` 只运行 `test_butil` 中名称以 `Base64Test.` 开头的用例。
