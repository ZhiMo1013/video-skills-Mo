# 03 · ffmpeg 速查

## 探测

```bash
ffprobe -v error -show_entries format=duration,size,bit_rate -show_entries stream=codec_name,width,height,r_frame_rate,sample_rate,channels -of json in.mp4
```

**注意**：`r_frame_rate` 返回字符串 `"30/1"`，PowerShell 里不能用 `[double]` 强转，直接当字符串用或读 `-of json` 自己解。

## 抽帧

```bash
# 单帧
ffmpeg -y -ss 12.5 -i in.mp4 -frames:v 1 out.png

# 每 N 秒一帧
ffmpeg -y -i in.mp4 -vf "fps=1/10" frames/%04d.png

# 缩略图拼版（注意 tile 参数：4x5 = 20 格）
ffmpeg -y -i in.mp4 -vf "fps=1/10,scale=480:-1,tile=4x5" sheet.jpg

# 按时间点列表抽帧（多帧一次出）
ffmpeg -y -i in.mp4 -vf "select='eq(n\,0)+eq(n\,300)+eq(n\,900)',scale=480:-1,tile=3x1" sheet.jpg
```

**大字幕/文字帧抓取**：先 `tile` 粗看，再对可疑帧用 `-ss` 单抽 `-frames:v 1` 放大看。

## 切片

```bash
# 精确切（重编码，帧准，慢）
ffmpeg -y -ss 00:01:23.5 -to 00:01:31.2 -i in.mp4 -c:v libx264 -crf 18 -preset slow -c:a aac -b:a 192k out.mp4

# 快速切（不重编码，关键帧对齐，快但可能偏几帧）
ffmpeg -y -ss 83.5 -to 91.2 -i in.mp4 -c copy out.mp4
```

**注意顺序**：`-ss` 在 `-i` **前面**是快速 seek（准到关键帧），在 `-i` **后面**是解码后精确切（慢但准）。要帧准就放后面。

## 拼片

```bash
# 同参数直接拼（最快，要求编码参数完全一致）
# list.txt 每行：file 'path/to/clip.mp4'
ffmpeg -y -f concat -safe 0 -i list.txt -c copy out.mp4

# 参数不一致要重编码
ffmpeg -y -i a.mp4 -i b.mp4 -filter_complex "[0:v][1:v]concat=n=2:v=1:a=0[v];[0:a][1:a]concat=n=2:v=0:a=1[a]" -map "[v]" -map "[a]" out.mp4
```

## 音视频

```bash
# 抽音频
ffmpeg -y -i in.mp4 -vn -c:a aac -b:a 192k out.m4a

# 抽裸 PCM（给 ASR / numpy 用）
ffmpeg -y -i in.mp4 -vn -ac 1 -ar 16000 -f f32le out.raw

# 合片（视频流复制，只换音轨）
ffmpeg -y -i video.mp4 -i audio.wav -c:v copy -c:a aac -b:a 192k -shortest out.mp4

# 替换音轨（保留原视频）
ffmpeg -y -i video.mp4 -i newaudio.m4a -map 0:v -map 1:a -c:v copy -c:a aac -shortest out.mp4
```

## 响度

```bash
# 测量
ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=11:print_format=json -f null -

# 应用（两遍法，把测出来的值填进去）
ffmpeg -y -i in.mp4 -c:v copy -af "loudnorm=I=-14:TP=-1.2:LRA=11:measured_I=-18.2:measured_TP=-3.1:measured_LRA=8.4:measured_thresh=-28.5:offset=0.3" out.mp4
```

## 调色 / 滤镜

```bash
# LUT
ffmpeg -y -i in.mp4 -vf "lut3d=file=look.cube" -c:a copy out.mp4

# 基础调色（亮度/对比/饱和）
ffmpeg -y -i in.mp4 -vf "eq=brightness=0.02:contrast=1.08:saturation=0.92" -c:a copy out.mp4

# 降噪
ffmpeg -y -i in.mp4 -vf "hqdn3d=1.5:1.5:6:6" -c:a copy out.mp4

# 锐化
ffmpeg -y -i in.mp4 -vf "unsharp=5:5:0.8:3:3:0.4" -c:a copy out.mp4

# 缩放（高质量）
ffmpeg -y -i in.mp4 -vf "scale=1920:1080:flags=lanczos" -c:a copy out.mp4
```

## 变速

```bash
# 丢帧变速（快，音调会变）
ffmpeg -y -i in.mp4 -vf "setpts=0.5*PTS" -af "atempo=2.0" out.mp4

# 光流插帧变慢（质量高，慢）
ffmpeg -y -i in.mp4 -vf "minterpolate=fps=60:mi_mode=mci" out.mp4
```

## 检测

```bash
# 黑帧检测
ffmpeg -i in.mp4 -vf "blackdetect=d=0.1:pix_th=0.10" -f null - 2>&1 | grep blackdetect

# 静止帧检测
ffmpeg -i in.mp4 -vf "freezedetect=n=0.003:d=1" -f null - 2>&1 | grep freeze

# 音轨断崖（10ms 窗 RMS 找 |ΔdB| > 12）
# 需要 python：抽裸音频后 numpy 算
ffmpeg -i in.mp4 -vn -ac 1 -ar 16000 -f f32le a.raw
```

## 本机路径

| 工具 | 路径 |
|---|---|
| ffmpeg / ffprobe | `C:\Users\<用户>\AppData\Local\Microsoft\WinGet\Packages\Gyan.FFmpeg_*\ffmpeg-*\bin\` |
| python | `C:\Users\<用户>\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe` |
| ImageMagick | `C:\Program Files\ImageMagick-7.1.2-Q16-HDRI\magick.exe` |

## 常见报错

| 报错 | 原因 | 修法 |
|---|---|---|
| `Error opening input file ...` | 路径不对（相对路径按 cwd 解析） | 用绝对路径 |
| `Fontconfig error: Cannot load default config file` | 系统缺 fontconfig 配置 | 无害，但 `tile`/`drawtext` 可能失败；改用 ImageMagick 拼图 |
| `Unknown encoder 'libx264'` | ffmpeg 构建不含该编码器 | 换 build（Gyan full 通常有） |
| `Invalid argument` + 中文路径 | Windows 编码问题 | 路径别带中文，或改用短路径 |
| `moov atom not found` | 文件损坏/下载不完整 | 重下 |
