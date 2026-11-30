# ffmpeg 高频硬坑（每一条都炸过）

---

## 输出格式

- **xfade 输出 yuv444p → 手机放不出**，链尾补 `format=yuv420p`。
- **curves / colorchannelmixer 也会把像素抬成 yuv444p**，滤镜链末尾同样补 `format=yuv420p`。
- 交付前固定动作：`ffmpeg -i 成片` 核对 Stream#0:0 的尺寸与 Duration，两项都对上才给。

---

## 裁剪与补帧

- **`-to` 剪掉 `apad`/`tpad`** → 用滤镜内 `trim`/`atrim`。
- 结尾 pad 用 `tpad=stop_mode:clone`（否则结尾静帧会异常）。
- MOV 两步剪：先 `-map` 规整音视频，再前置 `-ss -t`。

---

## 混音链路

- **sidechain 必须 `[bgm][voice]`**，接反 = BGM 消失。
- 人声要 `asplit=2`：一路进 amix，一路做 side 触发；同一路输出不能被消费两次。
- 交片前查句间底电平（P10 0.1s RMS，见 `02_成片终版标准.md`）。

---

## 多段拼接（★ 最坑）

- **concat 滤镜 + 多段 atrim 音频会静音** → 改用**文件级 concat demuxer**：
  1. 切片各自 re-encode
  2. 目录用 ASCII 路径
  3. `segs.txt` 内容写 `file '绝对路径'`
  4. `-f concat -safe 0`
  5. 降噪最后单独叠
- **拼不同帧率 → 视频降速 / 声音领先 / 累积漂移** → 拼接前统一锁 `fps=30000/1001`，交片必查 Stream fps。
- 用户报"声音快过口型"：先量 video/audio Duration 和末帧 PTS，差 <0.3s 且无随总长放大 = 无真漂移，去查非语言音（RMS 扫间隙低能爆发）。

---

## ASS 字幕

- **不写 fontsdir**；颜色 `&HAABBGGRR`。
- `BorderStyle=3` 底衬靠 `Outline`（`Outline=0` = 没框）；框色走 `OutlineColour`。
- **覆写标签必须包 `{}`**（`{\fad(200,200)}`，漏 `{}` 会烧成满屏文字）。
- `subtitles=` 给**相对路径**，绝对路径会被 Git Bash 转义报错。
- 标题跑到下方 → 查 Header 样式的 `MarginV`（距顶用单独的 margin 设定）。

---

## 环境

- ffmpeg 路径：`…/imageio_ffmpeg/binaries/ffmpeg-win-x86_64-v7.1.exe`（**无 ffprobe**，用 `ffmpeg -i` 探测）。
- 复杂滤镜写成 .py 用 subprocess 跑，别在 Git Bash 拼 `python -c`（中文路径会炸）。
- drawtext：字体和 textfile 用相对路径 + 正斜杠，ffmpeg 以 cwd 运行。
- 中文路径会让部分滤镜（如 vidstab）**静默失败**（0 秒退出无报错），先复制到英文路径再跑。

---

## 视频号画幅铁律

- 一律 **竖屏 1080×1920**，横版 = 严重失误。
- iPhone 竖拍的 MOV 存的是 1920×1080（横），靠 `displaymatrix: rotation of 90 degrees` 记录方向。
- 统一参数那步**禁止写死 `scale=1920:1080`**，不指定 scale，让 ffmpeg 的 autorotate 自己转（已验证输出 1080×1920）。
- 字幕/片头坐标随画幅走，横屏与竖屏 y 值完全不同，别复用。
