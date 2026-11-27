> **⚠ 本仓库已归档（read-only）。**
> **This repository is archived (read-only).**
>
> 1.0 起由 **Summerwave** 承接：<https://github.com/SummerwaveOrg/Summerwave>
>
> **对应仓 / Successor：<https://github.com/SummerwaveOrg/Bottle>**
> 1.0 起依赖与软件包同仓（同一个命名空间、同一个发版节奏），不再单独一处。
>
> 归档不影响历史内容：代码、raw 文件、Release 资产与 Pages 站点仍可访问。
> Archiving keeps everything readable: code, raw files, release assets and the Pages site.


# MacWaveOrg/Deps

Summerwave（以及 4.x 的 MacWave）的**依赖产物存放处**。与 `MacWaveOrg/Bottle` 同源同理由，
只是内容不同：Bottle 放用户要装的软件（`jq`、`ollama`……），这里放它们链接的动态库
（`libidn2`、`libidn2` 依赖的 `libunistring`、`openssl`、`ncurses`……）。

> **1.0 有一处根本变化**：产物**不再要求与上游逐字节一致**。重定位与前缀改写都在发布前做完。
> 因此索引里的 `sha256` 描述的是**这里发布的这份字节**，不再等于上游公布的值。
> 完整契约见 [`Bottle` 的 README](https://github.com/MacWaveOrg/Bottle)，本文只写依赖侧的差异。

---

## 一、为什么依赖单独一个仓库

- 依赖比软件包变化慢、体积也大，混在一起会让「上一个包」变成拉一整个仓库的历史；
- 依赖是**共享**的（多个包链到同一份 `libidn2`），单独存放才方便看清谁引用了谁；
- 依赖出问题时影响面更大：一个被替换的 `libssl` 会同时影响所有用到它的包，
  单独一个仓库才好做审查与回滚。

## 二、存放形态：一个依赖一个 Release

```
tag    = 依赖名
资产名 = <依赖名>@<版本>.<os>-<arch><扩展名>
```

```
https://github.com/MacWaveOrg/Deps/releases/download/libidn2/libidn2%402.3.8.macos-arm64.tar.bz2
                                                      └──┬──┘ └────────────┬─────────────┘
                                                        tag             资产名
```

镜像站保留域名之后那段相对路径即可：

```
默认：https://github.com/MacWaveOrg/Deps/releases/download/libidn2/libidn2%402.3.8.macos-arm64.tar.bz2
镜像：https://mirror.example.cn/MacWave/deps/libidn2/libidn2%402.3.8.macos-arm64.tar.bz2
```

`MacWave/` 这一层是为了让一个镜像域名能被多个产品共用。`macos` / `linux` + `arm64` / `amd64`
是封闭词表，由 `config/platforminfo.bottle_tag()` 生成 —— 与 Bottle 共用同一个函数。

**旧名字（`libidn2@2.3.7.arm64.tar.gz`）在过渡期并存**：4.x 客户端的地址是硬拼旧形状的。

## 三、依赖侧特有的约定

### 1. 归档形状：整树，不是单文件

依赖几乎都是库包，**整棵解压目录都要保留**（`lib/` `include/` `share/` …）。归档根是版本目录的
内容，客户端解包后直接落在 `Shore/<依赖名>/<版本>/` —— 与软件包同构，这也是「卸载只看一个根」
的来源。

### 2. 符号链接（soname）必须原样保留

产物里 `libz.1.dylib → libz.1.2.13.dylib` 这类链接**不能丢**：下游引用的是 soname
（`libz.1.dylib`），真实文件名却是带完整版本的。构建端建索引时两者都认，但**打包时链接必须
跟着进归档**，否则下游 `not provided by staging tree`。

### 3. 前缀必须指向安装后的位置

conda 产物里的占位前缀（`info/has_prefix`）会在发布前换成
`<安装根>/Shore/<依赖名>/<版本>`：`lib/pkgconfig/*.pc` 的 `prefix`、`include/` 里的配置、
编译进二进制里的资源目录都属于这一类。**依赖是 `.pc` 文件的主要来源**，这里最容易漏。

### 4. `deps` 边只写在版本记录里

`infosource` 的 `deps/depsinfo/<依赖名>/_<依赖名>@<版本>.<os>-<arch>` 记录里那几行 `deps:`，
声明的是「这个依赖自己还依赖谁」。漏声明的后果是「装上了，但少一层库」，
症状是 `dyld: Library not loaded`，而报错指向的那个名字根本没被下载过。

## 四、铁律（与 Bottle 相同）

**只增不删** —— 旧的依赖版本必须一直可取，否则已装包的重新安装会失败。
**同名不覆盖** —— 需要重建时换版本后缀（`2.3.7-1`）。
**可复现** —— 同一上游、同一 recipe、同一地板，重打的 `sha256` 应当一致。
**发布与回填一起做** —— 上传资产后立刻把新的 `file` / `sha256` 写回索引；两者错位的话
用户下到的字节校验不过，症状是「装到一半失败」，而索引本身看起来完全正常。

## 五、缺域名就报错，不回落

`MACWAVE_DEPS_DOMAIN` 没有值时会直接停下并说明怎么设，**不会回落到上游**。
这是刻意的：静默回落等于把「自建存储」想解决的问题又带回来，而且是以一种没人察觉的方式。

## 六、谁往里放东西

- **重打**：`scripts/prepare_bottle.py --kind deps …`（`--all --kinds deps` 批量、
  `--cache` 复用下载、`--tsv` 输出待回填的 `file`/`sha256`、`--resume` 断点续跑）
- **上传**：`scripts/publish_payloads.py --staging <树> --write`，同名同大小跳过
- **镜像同步**：镜像机上 `scripts/sync_payloads.py --source payload`

## 七、闸门（发布前必过）

| 闸门 | 查什么 |
| --- | --- |
| `prepare_bottle.py` 自带审计 | 重读归档：临时路径、`has_prefix` 占位符残留 |
| `relocate_rpath.py --check` | 每条引用都解析得到（含 soname 符号链接）、每个 Mach-O 都有签名 |
| `Ports/scripts/selfbuilt_check.sh` | 架构、签名、绝对引用、文本里的构建目录、`minos` 地板 |
| `scripts/versions_index_test.sh` | 镜像的 `versions` 清单与实际产物一致 |

完整步骤见 MacWave 仓库的 `docs/MIRROR-SETUP.md` 与 `docs/ADD-PACKAGE-CHECKLIST.md`。
