# 媒体库

本地媒体索引 + 网页浏览。C++17 / Win32，单 exe，无第三方运行时依赖；用 ffmpeg 读取视频信息并生成封面缩略图，`ffprobe.exe` 可选（没有时自动退回 ffmpeg 探测）。

## 快速开始

双击 `run.bat` 打开 <http://127.0.0.1:8099/>（精简包已带编译好的 exe，无需编译）。

需要结束后台时双击 `stop.bat`，或执行 `taskkill /IM media_server.exe /F`。

精简包只包含运行所需文件：`bin\media_server.exe`、`bin\ffmpeg.exe`、`web\`、`run.bat`、`stop.bat`、`README.md`；不含 `ffprobe.exe`、测试素材、CSV、缓存和源码。需要重新编译时使用完整源码包。

手动方式（有源码时）：

```bat
build.bat
bin\media_server.exe --open
```

每次启动会在网页里先选择索引方式：

- **后缀索引**：选择文件夹，按目录递归扫描图片/视频，标签取文件名 `~-~` 之后。
- **哈希索引**：先选择 CSV 文件，再选择文件夹；只读取该 CSV 中位于所选文件夹内的记录，其他路径的行不加载。

选择后点“重新扫描”会沿用当前来源，不会再次询问。再次双击 `run.bat` 会复用已运行的服务并直接打开网页，不会因端口占用失败。需要换方式时点侧栏底部“切换索引方式”。

## 两种索引方式

- **后缀索引**：按目录递归扫描，适合没有 CSV 的普通媒体文件夹。
- **哈希索引**：读取 `tags.csv` 的路径/哈希/标签，不扫描目录；只加载所选文件夹内的行。加载后可按哈希查找缺失文件、补齐哈希、清除“已找过”标记。

## 运行环境

Windows 10 x64（1809 及以上）或 Windows 11 x64。
程序使用 /MT 静态链接，不需要安装 VC++ 运行库。
不需要 .NET、DirectX、Java。
ffmpeg.exe 已随包提供，不依赖系统安装的 ffmpeg。
网页播放使用系统 Edge/Chrome 自带解码器。
【可选：仅在报错缺少 DLL 时安装】

官方 VC++ 2015–2022 x64 运行库： https://aka.ms/vs/17/release/vc_redist.x64.exe

PowerShell 下载并静默安装：

powershell
Invoke-WebRequest -Uri "https://aka.ms/vs/17/release/vc_redist.x64.exe" -OutFile "$env:TEMP\vc_redist.x64.exe"
Start-Process "$env:TEMP\vc_redist.x64.exe" -ArgumentList "/install","/quiet","/norestart" -Wait
CMD 下载并静默安装：

bat
curl.exe -L "https://aka.ms/vs/17/release/vc_redist.x64.exe" -o "%TEMP%\vc_redist.x64.exe"
"%TEMP%\vc_redist.x64.exe" /install /quiet /norestart

## 功能

- 启动时在网页中选择“后缀索引/哈希索引”；后缀索引直接选文件夹，哈希索引先选 CSV 再选文件夹。重新扫描沿用当前来源，侧栏可随时切换方式。
- 扫描目录，跳过空文件、损坏文件、非媒体扩展名、隐藏/系统文件及缓存目录。
- 用 ffprobe 校验视频（精简包没有 ffprobe 时自动改用 ffmpeg）；优先读内嵌封面，没有封面时按视频时长抽帧（10%，限制在 0.3–3 秒）。
- 图片/视频统一裁成 3:4、600×800 WebP 缩略图，quality 82。
- 内存索引 + `cache\index.json` + `cache\thumbs\<id>.webp`；按 `相对路径 + 大小 + mtime` 复用，文件改动自动重做。缓存、日志、缩略图只写在应用目录内。
- 左侧标签栏：标签数量、可滚动、单选/多选、多选时“任一/全部”匹配；上方按文件名搜索。
- 网页内查看原图、播放视频；视频接口支持 HTTP Range，可拖进度条。
- 缩略图并发生成（默认 CPU 核数，最多 8），扫描不阻塞网页请求。
- 单实例：重复启动时探测 8099 上是否已有本程序，有则直接打开网页。

## 标签规则

只取文件名中**最后一个 `~-~` 之后**的部分，按 `_` 分割成标签；之前的 `#标题` 不算标签。随后自动追加两个标签：

- 媒体类型：`图片` 或 `视频`；
- 文件格式：小写扩展名，如 `jpg`、`png`、`mp4`、`mov`。

标签去重、去纯数字、长度上限 64。



## 哈希索引（CSV）

`tags.csv` 的第三列是 `hash`（SHA-256，小写 64 位十六进制），其余列保留。文件以 UTF-8 BOM 保存，用 Excel/WPS 直接打开中文不会乱码：

```text
id,file,hash,frames,tag_count,tags,top,descriptions
```

- `file` 为绝对路径；第三列为空时，进入哈希索引会自动在后台计算并写回。
- 启动时选择“哈希索引”后，**只加载位于所选文件夹内的行**；范围外的行不显示、不计缺失，也不会被补哈希/查找。命令行 `--csv` 配合 `--root` 时同样按根目录过滤；只给 `--csv` 时加载全部行。
- `tags` 的格式是 `标签:分数 | 标签:分数`；`top` 是空格分隔的标签摘要。侧栏优先使用 `top` 的每个标签，旧文件没有 `top` 时取 `tags` 中每组标签的第一个名称；别名不会单独占用标签栏。
- **有路径的行先加载、先显示缩略图**，不等哈希写完；哈希补齐和缺失路径查找在后台同步进行，单行出错就跳过，不影响其他行。
- 进入哈希索引时，所选文件夹内“有路径但第三列为空”的行会自动计算 SHA-256 并写回；卡片显示“处理中”，完成后状态变为“CSV 哈希已补齐”。
- 侧栏“CSV 索引”卡片显示“本文件夹已加载/总行数”、缺路径、缺哈希、已找过数量，提供“重载”“清除已找过”“补齐哈希”“按哈希查找”。
- 决策规则：
  - 有哈希、有路径：直接按路径加载。
  - 有哈希、无路径：打开哈希索引时自动在选定根目录递归查找；找到后写回路径、加载该行，**不打标记**；找不到时在 CSV 的 `tags` 中加 `已找过`。全部路径找到后自动加载完成，可点“重载”刷新。
  - 无哈希、有路径：进入哈希索引时自动在后台计算 SHA-256 并写入第三列；也可手动点“补齐哈希”。
  - 无哈希、无路径：跳过。
- “清除已找过”会从 CSV 的 `tags` 和侧栏标签中移除 `已找过`，不改动媒体文件。
- 哈希按需计算，不阻塞网页；后台写完会原子替换 CSV。若 CSV 正被 Excel/WPS 占用，结果会另存为 `tags.csv.new.csv`，关闭表格后可手动替换；状态栏会提示。
- 首次加载 304 行、约 49 GB 的素材时，缩略图生成需要十几秒到几分钟，取决于磁盘速度；按哈希查找会边扫描边在状态栏显示已扫描数量，全部命中后会提前结束。

## 命令行

```text
media_server.exe [选项]
  --csv <文件>        CSV 索引文件（配合 --root 时只加载该目录内的行）
  --root <目录>       直接指定媒体根目录；也可跳过启动时的目录选择
  --port <端口>       HTTP 端口（默认 8099）
  --cache <目录>      缓存目录（默认程序目录\cache）
  --ffmpeg <路径>     ffmpeg.exe（默认 bin\ffmpeg.exe）
  --ffprobe <路径>    ffprobe.exe（默认 bin\ffprobe.exe）
  --workers <数量>    并行探测数（默认 CPU 核心数，最多 8）
  --scan-sec <秒>     自动轮巡间隔（默认 30，最小 5）
  --open              启动后打开浏览器
```

## HTTP 接口

- `GET /api/items?q=&tag=标签&mode=any|all`：返回媒体列表、标签计数、扫描状态。
- `GET /api/status`：扫描进度、当前目录。
- `GET /api/browse?path=`：列出磁盘/子目录，供网页目录选择器使用。
- `POST /api/root?path=`：切换媒体目录并重新索引。
- `GET /api/csv`：CSV 状态（行数/已加载/缺路径/缺哈希/已找过/忙闲）。
- `POST /api/csv/load?path=&root=`：载入 CSV；`root` 限定只加载该文件夹内的行；有路径的行立即返回，哈希/查找在后台进行。
- `POST /api/reset`：清空当前索引，回到“选择索引方式”。
- `POST /api/csv/clear`：清除 `已找过` 标记。
- `POST /api/csv/hash`：后台补齐缺失的 SHA-256。
- `POST /api/csv/locate?path=`：按哈希在指定根目录查找缺失路径；找到不打标，找不到写 `已找过`。
- `POST /api/rescan`：按当前来源立即重新轮巡。
- `GET /thumb/<id>.webp`：缩略图。
- `GET /media/<id>`：原文件，支持 `Range`。
- `GET /`：网页。

## 目录

```text
src\             C++ 源码
web\             前端页面
bin\             media_server.exe / ffmpeg / ffprobe
cache\           索引与缩略图（可删除，重建）
tags.csv         CSV 索引（第三列为 SHA-256）
tags.original.csv 原时长版备份（不参与索引）
01\              测试素材
stop.bat         结束 media_server.exe
```

## 说明

- 只监听 `127.0.0.1`，不对外网开放。
- 缓存损坏或想强制重建时，删除 `cache\index.json`、`cache\csv_cache.json` 与 `cache\thumbs\` 后重启。
- 静态 JS/CSS 使用 `no-cache`，改前端后刷新即可生效；缩略图/原视频 URL 带 `mtime` 版本参数并长期缓存。
