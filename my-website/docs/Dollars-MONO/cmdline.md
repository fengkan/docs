---
sidebar_position: 52
title: 无界面运行
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 无界面运行

MONO 可在不显示窗口的情况下运行，并会按启动参数完成任务后自动退出，便于集成到脚本或其他工具中。

目前支持批量处理视频文件，处理流程与[文件批处理](./batch.md)一致。

## 启动方式

### 异步运行

命令启动后会立即返回，MONO 将在后台处理任务，并在完成后自动退出。进度和处理结果会分别写入由 `-progress` 和 `-report` 指定的文件。

<Tabs groupId="launcher">
<TabItem value="cmd" label="cmd">

在 MONO 的安装目录中打开命令提示符（cmd），然后运行以下命令：

```bat
Dollars_MONO.exe -batchmode -input "D:\videos\a.mp4" "D:\videos\more" -out "D:\output" -report "D:\output\report.json" -progress "D:\output\progress.txt"
```

</TabItem>
<TabItem value="mac" label="macOS 终端">

在终端中运行以下命令。末尾的 `&` 会让命令立即返回，MONO 在后台继续处理。

```bash
/Applications/Dollars_MONO.app/Contents/MacOS/Dollars_MONO -batchmode -input ~/Movies/a.mp4 -out ~/Documents/out -report ~/Documents/out/report.json -progress ~/Documents/out/progress.txt &
```

</TabItem>
<TabItem value="python" label="Python">

```python
import os
import subprocess
import time

exe = r"C:\Program Files\Dollars MONO\Dollars_MONO.exe"  # 请替换为实际安装路径
progress = r"D:\output\progress.txt"
p = subprocess.Popen([
    exe, "-batchmode",
    "-input", r"D:\videos\a.mp4", r"D:\videos\more",
    "-out", r"D:\output",
    "-report", r"D:\output\report.json",
    "-progress", progress,
])
while p.poll() is None:  # 程序运行中
    if os.path.exists(progress):
        print(open(progress).read())
    time.sleep(1)
print(p.returncode)  # 退出码
```

</TabItem>
</Tabs>

### 同步运行

命令会等待程序结束后再返回，可直接获取[退出码](#退出码)；其中 0 表示全部成功。程序运行期间，也可通过 `-progress` 指定的文件查看进度。

<Tabs groupId="launcher">
<TabItem value="cmd" label="cmd">

在 MONO 的安装目录中打开命令提示符（cmd），依次运行以下两行命令。`start /wait` 会让 cmd 等待程序结束，`echo %errorlevel%` 则会显示退出码。

```bat
start /wait "" Dollars_MONO.exe -batchmode -input "D:\videos\a.mp4" "D:\videos\more" -out "D:\output" -report "D:\output\report.json"
echo %errorlevel%
```

</TabItem>
<TabItem value="mac" label="macOS 终端">

在终端中依次运行以下两行命令。终端会等待程序结束，`echo $?` 则会显示退出码。

```bash
/Applications/Dollars_MONO.app/Contents/MacOS/Dollars_MONO -batchmode -input ~/Movies/a.mp4 -out ~/Documents/out
echo $?
```

</TabItem>
<TabItem value="python" label="Python">

```python
import subprocess

exe = r"C:\Program Files\Dollars MONO\Dollars_MONO.exe"  # 请替换为实际安装路径
result = subprocess.run([
    exe, "-batchmode",
    "-input", r"D:\videos\a.mp4", r"D:\videos\more",
    "-out", r"D:\output",
    "-report", r"D:\output\report.json",
])
print(result.returncode)  # 退出码
```

</TabItem>
</Tabs>

## 使用条件

- 仅限正式授权用户。
- 请先在 MONO 中勾选 **保存登录信息**，并至少登录一次。

## 参数

| 参数 | 可省略 | 说明 |
| --- | --- | --- |
| `-batchmode` | 否 | 指定程序进入无界面模式。 |
| `-input 路径...` | 否 | 一个或多个视频文件或文件夹。对于文件夹，仅读取其第一层中的 mp4、avi、mov、mkv、webm 文件。 |
| `-out 文件夹` | 是 | 导出文件夹。 |
| `-face none\|egao\|nvis` | 是 | 面捕模块。 |
| `-hands on\|off` | 是 | 增强手部。 |
| `-format fbx\|bvh\|bvh_cascadeur\|bvh_vam\|vam_timeline` | 是 | 导出格式。 |
| `-report 文件` | 是 | 结果文件（JSON）。 |
| `-progress 文件` | 是 | 进度文件，每秒更新一次。 |

未指定 `-out`、`-face`、`-hands` 或 `-format` 时，将沿用 MONO 界面中的设置；未指定 `-report` 或 `-progress` 时，不会生成相应文件。

通过参数指定的选项仅在本次运行中生效，不会保存到设置中。

## 处理结果

`-report` 文件的内容示例如下：

```json
{
  "exit_code": 0,
  "error": null,
  "videos": [
    {"input": "D:\\videos\\a.mp4", "status": "completed", "output": "D:\\output\\a.fbx", "face_output": null, "error": null}
  ]
}
```

每个视频的 `status` 为 `completed`（完成）、`failed`（失败）或 `skipped`（跳过）。

`-progress` 文件的内容示例如下：

```
progress=0.420
videos_done=1
video_count=3
```

`progress` 表示整批任务的进度，取值范围为 0 至 1。处理结束后，文件中会追加一行 `exit_code`。

## 退出码

| 退出码 | 说明 |
| --- | --- |
| 0 | 全部成功 |
| 1 | 参数错误，或没有可处理的视频 |
| 2 | 授权不足 |
| 3 | 有视频处理失败 |
