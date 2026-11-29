# mai-charts

舞萌DX 自制谱 feed 仓库，由`tools\Push-FeedToGitHub.ps1` 自动推送。

机台通过 jsDelivr 拉取（GitHub 直连在机台上不通）：

```
https://gcore.jsdelivr.net/gh/mikusuihe/mai-charts@main
```

- `manifest.json`      谱面清单
- `assignments.json`   songId 账本
- `charts/`            谱面包 `<sha前12位>_<songId>_<曲名>.zip`

不要手工改这些文件，改了下一次推送会被覆盖。