# WorkBuddy 5.12.2 官方安装包存档

Windows 64 位用户版（win32-x64-user）完整 NSIS 安装包，腾讯官方数字签名有效。

## 文件

```
WorkBuddy-5.12.2.7z.001  ~ 90 MB
WorkBuddy-5.12.2.7z.002  ~ 90 MB
WorkBuddy-5.12.2.7z.003  ~ 90 MB
WorkBuddy-5.12.2.7z.004  ~ 90 MB
WorkBuddy-5.12.2.7z.005  ~ 88 MB
```

7-Zip 分卷压缩（90 MB/卷，存储模式）。分卷是因为 GitHub 单文件上限 100 MB。
解出的原始文件：`WorkBuddy-win32-x64-user-5.12.2.45342917-0e4e9c68.exe`，469181816 字节（448 MiB）。

| 项 | 值 |
| --- | --- |
| 版本 | 5.12.2 (build 45342917, commit 0e4e9c68) |
| SHA256 | `79c7375eba54a286e4517182f63cfe2b5545cf76b115f29b6df0a9ea18c32cab` |
| 官方直链 | `https://download.codebuddy.cn/workbuddy/saas/win32-x64-user/WorkBuddy-win32-x64-user-5.12.2.45342917-0e4e9c68.exe` |

## 还原方法

**方法 A（推荐）**：装 [7-Zip](https://www.7-zip.org/)，把这 5 个分卷放在同一目录，直接右键 `WorkBuddy-5.12.2.7z.001` → 解压。7-Zip 会自动按顺序读取全部分卷。

**方法 B（命令行合并）**：

```bat
copy /b WorkBuddy-5.12.2.7z.001 + WorkBuddy-5.12.2.7z.002 + WorkBuddy-5.12.2.7z.003 + WorkBuddy-5.12.2.7z.004 + WorkBuddy-5.12.2.7z.005 WorkBuddy-5.12.2.7z
7z x WorkBuddy-5.12.2.7z
```

校验：`certutil -hashfile WorkBuddy-win32-x64-user-5.12.2.45342917-0e4e9c68.exe SHA256`，应与上表一致。

## 用于版本回退（免安装）

安装包是 NSIS，内含 `$PLUGINSDIR\app-64.7z`，解开即得完整安装根目录，其中 `versions\5.12.2` 可直接复制到客户端安装目录的 `versions\` 下：

```bat
7z x -onsis WorkBuddy-win32-x64-user-5.12.2.45342917-0e4e9c68.exe
7z x -oapp5122 "nsis\$PLUGINSDIR\app-64.7z"
xcopy /E /I /Y app5122\versions\5.12.2 D:\workbuddy\versions\5.12.2
```

然后把 `D:\workbuddy\activation.record` 第 4 行改成 `5.12.2`，彻底退出客户端后重启即生效。

注意：官方更新服务会把版本推回最新版。要长期锁在 5.12.2，需清掉
`%LOCALAPPDATA%\Temp\workbuddy-update-x64-workbuddy\versioned-x64\` 里的更新包缓存，
并把 `%USERPROFILE%\.workbuddy\cache\update-endpoint.json` 指向不可用地址，
否则每次启动都会重新 stage 更新包并静默翻回版本指针。
