# 交件检查

时长 06:13，每秒 30 帧。两份文件均已完整解码，首尾与八章边界对齐。章节时间表与 VTT 一致。

| 文件 | 分辨率 | 总帧数 | 字幕 | 整体响度 | 真峰值 | 文件大小 |
| --- | --- | --- | --- | --- | --- | --- |
| guizhou-field-film-v3.mp4 | 1920 × 1080 | 11,190 | 100 | -16.5 LUFS | -1.5 dBTP | 701,758,898 字节 |
| guizhou-field-film-v3-review-720p.mp4 | 1280 × 720 | 11,190 | 100 | -16.5 LUFS | -1.5 dBTP | 86,377,902 字节 |

## 影像与声音

逐章检查解码后的主镜头、字幕帧与章节边界。全片检查没有发现连续 0.09 秒以上的黑场。成片声音与混音文件在 17 个采样位置核对时序，包含五处原声及结尾。编码为 H.264 画面和 48 kHz 双声道 AAC。

镜头表按 80 个连续时段编号，时长只加总一次。局部、数字标注与并排照片另记图层。双栏的盘沿画面和鱼灯对照都在成片中出现。

## 工程与校验

HyperFrames 工程压缩包共 212 个文件，包含八章、54 份入选拍摄原件、46 段旁白、8 段配乐和 5 段现场声。压缩包已通过 CRC 检查。入选原件的 SHA-256 保存在工程的 evidence/originals.json。

| 文件 | SHA-256 |
| --- | --- |
| guizhou-field-film-v3.mp4 | af8bde1948b4ffcf47dcc12e5c59f4ab830e2136de665afd729a0070eee7e565 |
| guizhou-field-film-v3-review-720p.mp4 | 708d92b7fdfbbf7d464692c82c6642d06aa543c4c50c415477c9e3d24e8ca9be |
| guizhou-field-film-v3.srt | f73fd0a5280c248ccc3e0df58c445392760ad71a86fd12ac15b58c2dc1791966 |
| guizhou-chapters-v3.vtt | 9b3eb1eee2c561f68ccc1f3b3566a5c4b20207cb57fbfd405113d0e539c4a4f6 |
| guizhou-field-film-v3-HyperFrames.zip | da773ca9c09151ec5251effbadce70a32407afac0cfaeea9034ca83d6eb5d08a |
