<p align="center">
  <img src="docs/logo.png" alt="dsh-termux" width="200">
</p>

<div align="center">
  <img src="docs/banner.svg" width="720" alt="banner">
</div>

# dsh-termux

**English** · [中文](#中文) · [Русский](#русский)

One-command installer for [DeepSeek's `@deepseek-ai/dsh`](https://www.npmjs.com/package/@deepseek-ai/dsh) CLI on **Termux (Android)**, including the runtime patches needed to actually run it.

## Project Snapshot · 项目速览

| Item | Details |
|---|---|
| One-line intro | One-command installer and compatibility-patch set that makes DeepSeek Harness (`@deepseek-ai/dsh`) run on Termux/Android. |
| 一句话简介 | 在 Termux/Android 上一键安装 DeepSeek Harness（`@deepseek-ai/dsh`），并附带 7 项 Android 兼容性运行时补丁。 |
| Public evidence (2026-12-25) | **33★ · 5 forks · 6 releases · 3 external contributors** with 5 merged PRs from them (grig-teo ×3, HsiuChi ×1, bluesrain ×1) · MIT |
| Screenshots / Demo | Logo and banner in `docs/`; verify with `dsh --version`, `dsh web`, and `dsh --profile headless "hello"` below. |
| Role / 我的职责 | Creator and primary maintainer (`lilyco-42`): wrote `install.sh` and all 7 runtime patches, maintained documentation in English/Chinese/Russian, and handled releases (16 commits on the default branch per GitHub API). |
| External feedback | Issues from outside users `shaplyd`, `asiitiot-blip`, and `clsddy` covering Node binary setup and Termux install failures — all closed. |
| Install / use | See [Install](#install) or [中文安装](#安装); Android 11+ / Termux required. |

## Why this exists

`npm install -g @deepseek-ai/dsh` installs but does not run on Termux. Seven
independent incompatibilities have to be fixed:

| # | Package / feature | Problem | Fix |
|---|---|---|---|
| 1 | `node-pty` | node-gyp copies `process.config.variables.OS = "android"` into `config.gypi`, making gyp reference the undefined `android_ndk_path`. | Patch node-gyp to drop the `OS` variable so gyp infers `linux`. |
| 2 | `koffi` | `base.cc` calls `statx()`, hidden by bionic below API 30; clang targets `android24`. | Compile with `--target=aarch64-unknown-linux-android30`. |
| 3 | `sharp` | No prebuilt binding for `android-arm64`. | Install system `libvips` and build sharp against it. |
| 4 | HMR service | `cordis-plugin-hmr` needs Node `--expose-internals`; `node-addon-require-builtin` has no android prebuild. | Rewrite the `dsh` shebang to `node --expose-internals`. |
| 5 | `session-persistence-jsonl` | Publishes logs with a hard `link()`, forbidden on Android (`EACCES`). | Switch the atomic publish to `rename()`. |
| 6 | `attachment-local` | Fsyncs every ancestor directory up to `/` for crash durability, but the `untrusted_app` SELinux domain cannot `open("/data/data")`; publishing also uses `link()`. | Tolerate unopenable ancestors and fall back to `rename()`. Without this, `read_image` cannot store an image. |
| 7 | `fs-local` / `util-file-operations` | The `write`/`edit` tools publish a **new** file with `link()` (no-replace semantics), which Android also refuses (`EACCES`). | Fall back to `rename()`; the guard still refuses to overwrite an existing file. Without this, every create-file write fails. |

## Install

```bash
pkg install -y git
git clone https://github.com/lilyco-42/dsh-termux.git
cd dsh-termux
bash install.sh
```

Or a single command:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/lilyco-42/dsh-termux/main/install.sh)
```

## Verify

```bash
dsh --version
dsh web            # serves the browser UI
dsh --profile headless "hello"   # one task, prints result, exits
```

You need a DeepSeek API key (`export DEEPSEEK_API_KEY=...`, or set it in the
web UI's Models page).

## Requirements

- Termux (the script installs everything else via `pkg`).
- Android 11 (API 30) or newer — required at runtime because `koffi` is built
  against API 30 (`statx`).
- Node.js 24 or newer. DSH 0.3.0-rc.4 declares `engines.node = ^24.22.3 || >=26.13.1`;
  the installer enforces the 24 baseline and warns after installation when the
  exact range is not met. Termux currently ships Node 26.3.1, so expect that warning.

## What the script does

1. Installs `nodejs`, `build-essential`, `clang`, `cmake`, `ninja`, `python`, `libvips`.
2. Patches node-gyp's `create-config-gypi.js` (idempotent).
3. Installs `@deepseek-ai/dsh` globally with `CFLAGS`/`CXXFLAGS` targeting `android30`.
4. Installs the WebAssembly fallbacks for `sharp` and `LibreOfficeKit`.
5. Patches `session-persistence-jsonl` to use `rename()` instead of `link()`.
6. Patches `attachment-local` (ancestor-fsync tolerance + `link()` fallback).
7. Patches file publication (`fs-local` on older DSH, `util-file-operations` on
   0.3.0+) so new files are published without `link()`.
8. Rewrites the `dsh` shebang to `node --expose-internals`.
9. Prompts you to paste your `DEEPSEEK_API_KEY` (input hidden), saves it to
   `~/.bashrc`, and exports it for the current shell. If you press Enter with
   nothing, it falls back to scanning for an existing key (env, dsh's
   credentials store, shell rc files).

All post-install patches are idempotent, so re-running `install.sh` is safe.

To set the key non-interactively (e.g. when piping the script), pass it in the
environment; interactively, the script just asks you to paste it:

```bash
DEEPSEEK_API_KEY=sk-... bash install.sh
```

---

## Fixes since 2026-11-25

Seven problems above still break the run. The fixes below were made from 2026-11-25 onward; everything above is left as it was.

### Why the upstream fix falls short

`@deepseek-ai/dsh` (`0.2.2-rc.5`, `0.2.3-alpha.2` and `0.3.0-rc.4`) depends on `node-addon-require-builtin@0.1.x`, which on Android/arm64 has no prebuilt `require_builtin.node` (its optionalDependencies cover only darwin, linux and win32) and whose JS fallback, `node-addon-native-custom-loader`, still calls `require()` on that missing binary. `dsh web` therefore dies at startup with:

```
Cannot find module '.../node-addon-require-builtin/build/napi/napi-v9-android-arm64/require_builtin.node'
```

Rewriting the shebang to `node --expose-internals` (what upstream does in step 8) does not help: the failure happens when the native binding is loaded.

The launcher already forces `--expose-internals`, and under that flag `require('internal/...')` resolves Node's internals directly. dsh needs five of them:

```
internal/modules/esm/loader
internal/modules/cjs/loader
internal/modules/helpers
internal/modules/esm/utils
internal/modules/esm/resolve
```

So `node-addon-require-builtin/lib/index.js` becomes a shim where `requireBuiltin(id)` calls `require(id)`. No cross-compilation involved.

### What changed since then

**1. require-builtin shim.** Pure-JS replacement of `lib/index.js`, marked `js-fallback`, backed up as `*.orig.bak`.

**2. flock fallback.** Session persistence locks the session file through `@deepseek-ai/node-addon-system`, which has no android build either; `flock.js` throws `ERR_FLOCK_UNSUPPORTED_PLATFORM` off linux/darwin. The fallback uses a lock file plus a pid liveness check and still raises `EAGAIN` when another process owns the session, so the "already owned" path keeps working. Checked with two processes: the first locks, the second is rejected.

**3. rename import.** The link-to-rename patch replaces the call but not always the import (some versions also import `lstat`, so the line stops matching), which shows up as `rename is not defined`. The installer now checks the import lists in `dsh-session-persistence-jsonl`, `dsh-attachment-local` and `dsh-fs-local` and adds `rename` where missing.

**4. Attachment store writes.** Uploading an image failed twice on Android. The store fsyncs every ancestor directory up to `/` for durability, but `/data` and `/data/data` are unreadable by an app, so the first `open('/data/data')` raised `EACCES: permission denied, open '/data/data'` and aborted the whole upload. It also publishes immutable objects with `link()`, which app-private storage usually denies; only `EEXIST` was treated as recoverable, so `EACCES` destroyed the write. The installer now tolerates permission errors while syncing ancestors (other errors still throw) and falls back from `link()` to an exclusive durable copy in both publish paths. Replaced images and plain files upload again, confirmed on-device with both.
**5. ripgrep shim.** `glob`/`grep` failed with `ripgrep launch failed`: `@vscode/ripgrep` resolves its platform package by `process.platform`, no `@vscode/ripgrep-android-arm64` exists for Termux, and the rejection is cached for the whole process — a system `rg` is never used. The installer now adds that platform package and points `bin/rg` at the system `ripgrep` (installed with the base tools), marked `termux-rg-shim`.

**6. File publication on DSH 0.3.0+.** DSH 0.3.0 moved file publication into `dsh-util-file-operations`. Its `createIfAbsent` path still uses `link()` so a file that appeared concurrently cannot be replaced. Android app-private storage rejects `link()` with `EACCES`, so `write`/`edit` could not create a new file (`FS_IO_ERROR: cannot write ...: EACCES: permission denied, link ...`). The installer now checks that the destination is absent on Android and falls back to `rename()`; `EEXIST` and other failures keep the original `guardedCreateFailure` path. The copy inside `dsh-exec-host`'s daemon is patched the same way.

**7. LibreOfficeKit WASM engine.** `@deepseek-ai/libreoffice-kit` 0.2.5 no longer lists `@deepseek-ai/libreoffice-kit-wasm` as an optional dependency, and Android has no native engine package, so document tools had no engine. The installer reads the required WASM version from the installed kit (`ENGINE_VERSIONS.wasm`) and installs the matching `@deepseek-ai/libreoffice-kit-wasm` into DSH.

All patches are idempotent and reapplied after re-running `install.sh` or reinstalling the package.

### Tested on

REDMI K100 Pro Max (M098FE), Android 17 / HyperOS OS4.0.5.0.XGNCNXM, kernel 6.12.69-android16, aarch64, Termux from F-Droid, Node v26.13.1 (ABI 147), clang 21.1.8, Magisk Alpha 31100. Root is not required.

### Updated by

过氧亚硝基阴离子 (ONOO)

[GitHub](https://github.com/bluesrain) · [dsh-termux](https://github.com/bluesrain/dsh-termux)

---

## 中文

[English](#dsh-termux) · **中文** · [Русский](#русский)

在Termux（Android）上一键安装[DeepSeek的`@deepseek-ai/dsh`](https://www.npmjs.com/package/@deepseek-ai/dsh)CLI，并带上让它真正跑起来所需的运行时补丁。

### 为什么需要这个

`npm install -g @deepseek-ai/dsh`能装上，但在Termux里跑不起来。有七处互不相干的兼容问题要处理：

| # | 包／功能 | 问题 | 修法 |
|---|---|---|---|
| 1 | `node-pty` | node-gyp把`process.config.variables.OS = "android"`抄进config.gypi，让gyp去引用未定义的`android_ndk_path` | 改node-gyp，丢掉`OS`变量，让gyp自己推断成linux |
| 2 | `koffi` | `base.cc`调用`statx()`，bionic在API30以下隐藏了这个符号；而clang的target是`android24` | 用`--target=aarch64-unknown-linux-android30`编译 |
| 3 | `sharp` | android-arm64没有预编译绑定 | 装系统`libvips`，对着它编译sharp |
| 4 | HMR服务 | `cordis-plugin-hmr`需要Node的`--expose-internals`；`node-addon-require-builtin`没有android预编译 | 把`dsh`的shebang改成`node --expose-internals` |
| 5 | `session-persistence-jsonl` | 发布日志用硬链接`link()`，Android禁止（`EACCES`） | 原子发布改成`rename()` |
| 6 | `attachment-local` | 为崩溃一致性逐级fsync到`/`，但`untrusted_app`域打不开`/data/data`；发布也用`link()` | 容忍打不开的父目录，发布退回`rename()`。缺这步`read_image`存不了图 |
| 7 | `fs-local` / `util-file-operations` | `write`/`edit`用`link()`发布**新**文件（不覆盖语义），Android同样拒绝（`EACCES`） | 退回`rename()`，外层判断依旧拒绝覆盖已有文件。缺这步所有新建文件的写入都失败 |

### 安装

```bash
pkg install -y git
git clone https://github.com/lilyco-42/dsh-termux.git
cd dsh-termux
bash install.sh
```

或者一条命令：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/lilyco-42/dsh-termux/main/install.sh)
```

### 验证

```bash
dsh --version
dsh web            # 起浏览器界面
dsh --profile headless "hello"   # 跑一个任务，打印结果后退出
```

需要一个DeepSeek API Key（`export DEEPSEEK_API_KEY=...`，或在Web UI的Models页设置）。

### 环境要求

- Termux（其余依赖由脚本用`pkg`装）
- Android 11（API 30）及以上——运行时要求，因为`koffi`是对着API 30编译的（`statx`）
- Node.js 24及以上。DSH 0.3.0-rc.4 声明`engines.node = ^24.22.3 || >=26.13.1`；脚本要求至少24，并会在安装后当前 Node 不满足该范围时给出警告。Termux 当前的`nodejs`是26.3.1，通常会看到这条警告。

### 脚本做了什么

1. 安装`nodejs`、`build-essential`、`clang`、`cmake`、`ninja`、`python`、`libvips`
2. 改node-gyp的`create-config-gypi.js`（幂等）
3. 用指向`android30`的`CFLAGS`/`CXXFLAGS`全局安装`@deepseek-ai/dsh`
4. 安装`sharp`与`LibreOfficeKit`的WebAssembly兜底
5. 把`session-persistence-jsonl`的`link()`改成`rename()`
6. 修`attachment-local`（容忍父目录fsync失败+`link()`兜底）
7. 修文件发布逻辑（旧版`fs-local`、0.3.0+ 的`util-file-operations`），新文件不用`link()`发布
8. 把`dsh`的shebang改成`node --expose-internals`
9. 提示粘贴`DEEPSEEK_API_KEY`（输入隐藏），写进`~/.bashrc`并导出到当前shell；直接回车则回退为扫描已有Key（环境变量、dsh凭据库、shell rc文件）

安装后的补丁都是幂等的，重跑`install.sh`安全。

要非交互设置Key（比如把脚本管道给bash），用环境变量；交互安装时脚本会直接让你粘贴：

```bash
DEEPSEEK_API_KEY=sk-... bash install.sh
```

### 自2026年11月25日起的修复

上游的install.sh处理了七项，实测还有七处跑不起来。自2026年11月25日起在这之上追加以下修复，上面的原文一字未改。

#### 摘要

基于[lilyco-42/dsh-termux](https://github.com/lilyco-42/dsh-termux)，追加`node-addon-require-builtin`的JS垫片、`flock`兜底、`rename`导入修复、附件上传修复、`ripgrep`平台包垫片、`dsh-util-file-operations`的link兜底与`LibreOfficeKit`的WASM引擎。

#### 修复依据的问题

`@deepseek-ai/dsh`（`0.2.2-rc.5`、`0.2.3-alpha.2` 及 `0.3.0-rc.4`）

依赖`node-addon-require-builtin@0.1.x`

该包在Android/arm64上：

1. **没有预编译的原生二进制**  `require_builtin.node`，其optionalDependencies只覆盖darwin / linux / win32，无android
2. **JS兜底仍强制加载该.node**  `node-addon-native-custom-loader`只会去`require()`原生二进制，没有纯JS回退

于是`dsh web`启动即报：

```
Cannot find module '.../node-addon-require-builtin/build/napi/napi-v9-android-arm64/require_builtin.node'
```

关键点在于dsh的启动包装器本就强制`node --expose-internals`

在此flag下`require('internal/...')`可直接解析Node内部模块

dsh实际只需5个内部模块：

```
internal/modules/esm/loader
internal/modules/cjs/loader
internal/modules/helpers
internal/modules/esm/utils
internal/modules/esm/resolve
```

因此，修复方式是把`node-addon-require-builtin/lib/index.js`替换为纯JS垫片

（`requireBuiltin(id) → require(id)`），等价顶替缺失的原生二进制，无需从源码交叉编译

#### 修复内容（相对上游）

新增幂等步骤

检测`lib/index.js`是否已含`js-fallback`标记

否则备份为`*.orig.bak`后写入JS垫片

重跑脚本或重新`npm i -g`后会自动重新应用，不会复发

#### 用法

```sh
cd dsh-termux
bash install.sh [--skip-upgrade] [--cn]
```

#### 修复记录（追加）

##### flock不支持Android-arm64

现象：`dsh web`跑任务回显`flock不支持Android-arm64`，本轮运行失败

原因：会话持久化`dsh-session-persistence-jsonl`用`@deepseek-ai/node-addon-system`的POSIX flock给会话文件加写锁，该包只预编译darwin与linux，android-arm64无绑定；`flock.js`遇到非linux/darwin平台直接抛`ERR_FLOCK_UNSUPPORTED_PLATFORM`

修复：给`flock.js`加Android兜底，锁文件加pid存活检测；竞争时抛`EAGAIN`，保留“会话已被占用”判定；幂等并备份`*.orig.bak`

验证：单进程加锁通过，第二进程加锁被拒`EAGAIN`

##### rename未定义

现象：运行时报`rename未定义`

原因：link改rename的补丁只替换了调用，import行因版本差异（多出`lstat`）没匹配上

修复：扫`dsh-session-persistence-jsonl`、`dsh-attachment-local`、`dsh-fs-local`三个包，出现`rename(`而import缺`rename`就补上，幂等

验证：补后模块`import`加载正常（MODULE_OK）

##### 上传图片失败（祖先目录EACCES与link被拒）

现象：附件栏里的图片一直停在"重试上传"，发送时报错；接口返回`failed to store file upload: Error: EACCES: permission denied, open '/data/data'`，绕过后又变成`Unable to persist attachment.（ATTACHMENT_WRITE_FAILED）`

原因：`attachment-local`为持久化会把目标目录到文件系统根的每一级祖先目录都`open()`+`fsync()`，而Android上`/data`与`/data/data`对普通应用不可读；它还用`link()`发布不可变对象，应用私有目录通常直接拒绝`link()`，代码只把`EEXIST`当作可恢复错误

修复：祖先目录同步只吞权限类错误（EACCES/EPERM/EBUSY/ENOTSUP/EISDIR/ENOENT），其它错误照抛；`link()`遇到EACCES/EPERM/EXDEV/ENOTSUP/EMLINK时改用`COPYFILE_EXCL`独占复制并fsync，`EEXIST`仍是原来的完整性校验；两处发布点都覆盖，幂等

验证：设备上普通文件与图片上传都返回`ok:true`，界面缩略图正常，不再出现"重试上传"
##### ripgrep平台包缺失

现象：`glob`/`grep`全部报`ripgrep launch failed`，文件搜索不可用

原因：`@vscode/ripgrep`按`process.platform`解析平台包，Android/arm64没有`@vscode/ripgrep-android-arm64`这个可选依赖；解析失败的结果会被缓存到进程退出，所以即使装了系统`rg`也不会被使用

修复：补一个`@vscode/ripgrep-android-arm64`平台包，把`bin/rg`指向系统`ripgrep`（步骤2已安装`ripgrep`），标记`termux-rg-shim`，幂等

验证：`require('@vscode/ripgrep').rgPath`可解析，且该路径`--version`执行正常

##### 新建文件失败（0.3.0+ 的 util-file-operations）

现象：`write`/`edit` 新建文件报 `FS_IO_ERROR: cannot write ...: EACCES: permission denied, link ...`

原因：DSH 0.3.0 把文件发布逻辑从 `dsh-fs-local` 移到 `dsh-util-file-operations`；`createIfAbsent` 为了不覆盖并发文件仍先 `link()`，Android 应用私有目录拒绝 `link()`

修复：Android 上 `link()` 遇到权限/跨挂载错误时，确认目标不存在后改用 `rename()`；`EEXIST` 与其它错误仍走原来的 `guardedCreateFailure`。`dsh-exec-host` 的 daemon 里同一份代码一起补，幂等

验证：`fileOperation` 以 `createIfAbsent` 写新文件成功，第二次同路径写入被 `FS_NOT_OBSERVED` 拒绝

##### LibreOfficeKit WASM 引擎缺失

现象：Office 文档工具没有可用引擎

原因：`@deepseek-ai/libreoffice-kit` 0.2.5 不再把 `@deepseek-ai/libreoffice-kit-wasm` 列为可选依赖，Android 也没有原生引擎包

修复：从已安装的 kit 读取 `ENGINE_VERSIONS.wasm`，安装同版本的 `@deepseek-ai/libreoffice-kit-wasm` 到 DSH，幂等

验证：`discoverRuntime()` 返回 WASM 引擎

#### 验证设备环境

设备：REDMI K100 Pro Max，内部型号M098FE

系统：Android17（SDK 37）/ HyperOS OS4.0.5.0.XGNCNXM（4.0.8降级）

内核：Linux6.12.69-android16（GKI，vendor冻结于api_level202504）

架构：aarch64

Termux：F-Droid

Node：v26.13.1（NODE_MODULE_VERSION 147）

工具：clang21.1.8/ make4.4.1/ python3.14.10

root环境：Magisk Alpha 31100（脚本本身无需root）

验证：`dsh web --help`正常；`dsh web`起服务并监听`http://127.0.0.1:3080`，带token访问Web UI功能正常

#### 更新者

过氧亚硝基阴离子 (ONOO)

[GitHub](https://github.com/bluesrain) · [dsh-termux](https://github.com/bluesrain/dsh-termux)

---

## Русский

[English](#dsh-termux) · [中文](#中文) · **Русский**

Установщик одной командой для CLI [DeepSeek `@deepseek-ai/dsh`](https://www.npmjs.com/package/@deepseek-ai/dsh) под **Termux (Android)**, вместе с патчами, без которых он не запускается.

### Зачем это нужно

`npm install -g @deepseek-ai/dsh` ставится, но в Termux не запускается. Приходится закрывать семь независимых несовместимостей:

| # | Пакет / функция | Проблема | Что делает установщик |
|---|---|---|---|
| 1 | `node-pty` | node-gyp копирует `process.config.variables.OS = "android"` в config.gypi, и gyp ссылается на неопределённый `android_ndk_path` | Патчит node-gyp: убирает переменную `OS`, и gyp сам выводит linux |
| 2 | `koffi` | `base.cc` вызывает `statx()`, а bionic до API 30 этот символ не отдаёт; clang при этом целится в `android24` | Собирает с `--target=aarch64-unknown-linux-android30` |
| 3 | `sharp` | Для android-arm64 нет готовой привязки | Ставит системный `libvips` и собирает sharp под него |
| 4 | Служба HMR | `cordis-plugin-hmr` нужен флаг Node `--expose-internals`; у `node-addon-require-builtin` нет сборки под android | Правка shebang `dsh` на `node --expose-internals` |
| 5 | `session-persistence-jsonl` | Публикует логи жёсткой ссылкой `link()`, а Android её запрещает (`EACCES`) | Атомарная публикация заменена на `rename()` |
| 6 | `attachment-local` | Ради сохранности при сбое делает fsync каждого родительского каталога вплоть до `/`, но домен `untrusted_app` не может открыть `/data/data`; публикация тоже через `link()` | Каталоги, которые не открываются, пропускаются, публикация откатывается на `rename()`. Без этого `read_image` не сохранит картинку |
| 7 | `fs-local` / `util-file-operations` | Инструменты `write`/`edit` публикуют **новый** файл через `link()` (семантика «не перезаписывать»), Android это тоже запрещает (`EACCES`) | Откат на `rename()`; проверка вокруг по-прежнему не даёт перезаписать существующий файл. Без этого не работает ни одна запись нового файла |

### Установка

```bash
pkg install -y git
git clone https://github.com/lilyco-42/dsh-termux.git
cd dsh-termux
bash install.sh
```

Или одной командой:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/lilyco-42/dsh-termux/main/install.sh)
```

### Проверка

```bash
dsh --version
dsh web                          # поднимает интерфейс в браузере
dsh --profile headless "hello"   # одна задача, печатает результат и выходит
```

Нужен ключ DeepSeek API (`export DEEPSEEK_API_KEY=...` или через страницу Models в веб-интерфейсе).

### Требования

- Termux (остальное скрипт ставит сам через `pkg`).
- Android 11 (API 30) или новее — требование времени выполнения, потому что `koffi` собирается под API 30 (`statx`).
- Node.js 24 или новее. DSH 0.3.0-rc.4 объявляет `engines.node = ^24.22.3 || >=26.13.1`; установщик требует базовый 24 и после установки предупреждает, если точный диапазон не выполняется. В текущем Termux пакет `nodejs` — 26.3.1, поэтому предупреждение ожидаемо.

### Что делает скрипт

1. Ставит `nodejs`, `build-essential`, `clang`, `cmake`, `ninja`, `python`, `libvips`.
2. Патчит `create-config-gypi.js` в node-gyp (идемпотентно).
3. Глобально ставит `@deepseek-ai/dsh` с `CFLAGS`/`CXXFLAGS` под `android30`.
4. Ставит WebAssembly-фолбэк для `sharp` и `LibreOfficeKit`.
5. Меняет `link()` на `rename()` в `session-persistence-jsonl`.
6. Патчит `attachment-local` (терпимость к fsync родительских каталогов + откат на `link()`).
7. Патчит публикацию файлов (`fs-local` в старых версиях, `util-file-operations` в 0.3.0+), чтобы новые файлы публиковались без `link()`.
8. Правит shebang `dsh` на `node --expose-internals`.
9. Предлагает вставить `DEEPSEEK_API_KEY` (ввод скрыт), сохраняет в `~/.bashrc` и экспортирует в текущую оболочку. Если нажать Enter без ввода, скрипт ищет уже существующий ключ (переменная окружения, хранилище учётных данных dsh, rc-файлы оболочки).

Все патчи после установки идемпотентны, поэтому повторный запуск `install.sh` безопасен.

Чтобы задать ключ без интерактива (например, когда скрипт подаётся в bash через pipe), используйте переменную окружения; при обычной установке скрипт сам попросит вставить ключ:

```bash
DEEPSEEK_API_KEY=sk-... bash install.sh
```

### Исправления с 25 ноября 2026 года

Апстрим закрывает семь пунктов, но семь по-прежнему ломают запуск. Исправления ниже сделаны с 25 ноября 2026 года; текст выше не тронут.

#### Кратко

Форк [lilyco-42/dsh-termux](https://github.com/lilyco-42/dsh-termux): чистый JS-шим для `node-addon-require-builtin`, запасной путь для `flock`, недостающий импорт `rename`, исправление загрузки вложений, шим платформенного пакета `ripgrep`, исправление публикации новых файлов в `dsh-util-file-operations` и WASM-движок `LibreOfficeKit`.

#### Почему правки апстрима недостаточно

`@deepseek-ai/dsh` (`0.2.2-rc.5`, `0.2.3-alpha.2` и `0.3.0-rc.4`) зависит от `node-addon-require-builtin@0.1.x`. Под Android/arm64 у пакета нет готового `require_builtin.node` (optionalDependencies покрывают только darwin, linux и win32), а его JS-запасной путь `node-addon-native-custom-loader` всё равно вызывает `require()` на отсутствующем бинарнике. Поэтому `dsh web` падает при старте:

```
Cannot find module '.../node-addon-require-builtin/build/napi/napi-v9-android-arm64/require_builtin.node'
```

Правка shebang на `node --expose-internals` (шаг 8 апстрима) не помогает: сбой происходит при загрузке нативной привязки.

Лаунчер и так запускает Node с `--expose-internals`, а при этом флаге `require('internal/...')` напрямую подхватывает внутренние модули. dsh нужны пять:

```
internal/modules/esm/loader
internal/modules/cjs/loader
internal/modules/helpers
internal/modules/esm/utils
internal/modules/esm/resolve
```

Поэтому `node-addon-require-builtin/lib/index.js` заменяется шимом, где `requireBuiltin(id)` вызывает `require(id)`. Кросс-компиляция не нужна.

#### Что именно добавлено

**1. Шим для require-builtin.** Чистый JS вместо `lib/index.js`, с маркером `js-fallback` и резервной копией `*.orig.bak`.

**2. Запасной путь для flock.** Сохранение сессий блокирует файл сессии через `@deepseek-ai/node-addon-system`, а сборки под android там тоже нет: `flock.js` выбрасывает `ERR_FLOCK_UNSUPPORTED_PLATFORM` на всём, кроме linux и darwin. Запасной вариант — файл блокировки плюс проверка живости pid; если сессию держит другой процесс, по-прежнему выдаётся `EAGAIN`, так что обработка «сессия уже занята» сохраняется. Проверено на двух процессах: первый берёт блокировку, второй отклоняется.

**3. Импорт rename.** Патч link-to-rename меняет вызов, но не всегда импорт (в некоторых версиях в строке есть ещё `lstat`, и она перестаёт совпадать) — отсюда `rename is not defined`. Теперь установщик проверяет импорты в `dsh-session-persistence-jsonl`, `dsh-attachment-local` и `dsh-fs-local` и добавляет `rename`, если его нет.

**4. Запись вложений.** Загрузка изображений падала дважды. Хранилище вложений для надёжности делает fsync каждой родительской директории вплоть до `/`, но `/data` и `/data/data` недоступны приложению, поэтому первый же `open('/data/data')` возвращал `EACCES: permission denied, open '/data/data'` и обрывал загрузку. Кроме того, объекты публикуются через `link()`, а приватный каталог приложения обычно запрещает жёсткие ссылки; восстановимым считался только `EEXIST`, поэтому `EACCES` уничтожал запись. Теперь установщик игнорирует ошибки доступа при синхронизации предков (остальные ошибки по-прежнему пробрасываются), а `link()` при отказе заменяется эксклюзивным устойчивым копированием в обоих местах публикации. Загрузка файлов и картинок проверена на устройстве.
**5. Шим для ripgrep.** `glob`/`grep` падали с `ripgrep launch failed`: `@vscode/ripgrep` ищет платформенный пакет по `process.platform`, пакета `@vscode/ripgrep-android-arm64` для Termux нет, а отказ кэшируется на весь процесс — системный `rg` не используется. Установщик добавляет этот платформенный пакет и направляет `bin/rg` на системный `ripgrep` (ставится вместе с базовыми инструментами), с маркером `termux-rg-shim`.

**6. Публикация новых файлов в DSH 0.3.0+.** В 0.3.0 публикация файлов переехала в `dsh-util-file-operations`. Путь `createIfAbsent` по-прежнему использует `link()`, чтобы не заменить файл, который успел появиться; приватный каталог Android отклоняет `link()` с `EACCES`, поэтому `write`/`edit` не могли создать новый файл. Теперь установщик на Android проверяет отсутствие цели и откатывается на `rename()`; `EEXIST` и остальные ошибки по-прежнему идут через `guardedCreateFailure`. Копия в daemon `dsh-exec-host` патчится так же.

**7. WASM-движок LibreOfficeKit.** `@deepseek-ai/libreoffice-kit` 0.2.5 больше не перечисляет `@deepseek-ai/libreoffice-kit-wasm` в optionalDependencies, а нативной сборки под Android нет, поэтому у документных инструментов не было движка. Установщик читает нужную версию из установленного kit (`ENGINE_VERSIONS.wasm`) и ставит соответствующий `@deepseek-ai/libreoffice-kit-wasm` в DSH.

Все патчи идемпотентны и применяются заново после `install.sh` или переустановки пакета.

#### Проверено на

REDMI K100 Pro Max (M098FE), Android 17 / HyperOS OS4.0.5.0.XGNCNXM, ядро 6.12.69-android16, aarch64, Termux из F-Droid, Node v26.13.1 (ABI 147), clang 21.1.8, Magisk Alpha 31100. Root не требуется.

#### Обновил

过氧亚硝基阴离子 (ONOO)

[GitHub](https://github.com/bluesrain) · [dsh-termux](https://github.com/bluesrain/dsh-termux)
