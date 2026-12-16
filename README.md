# iptv-live

自用直播源，2026-12-16 逐条实测后整理，只保留当场能出流的地址。

## 拉取地址

- 播放列表（m3u）：`https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/live.m3u8`
- TVBox 订阅（json）：`https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/tvbox.json`
- GitHub 抽风时用镜像：把 `https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/` 换成 `https://cdn.jsdelivr.net/gh/deshicunxinzhi/iptv-live@main/`

## 内容

共 250 个频道，分五组：

| 分组 | 数量 | 内容 |
|---|---|---|
| 央视 | 18 | CCTV-1~17 + CCTV-4K，全走阿里 CDN，最稳 |
| 卫视 | 11 | 东方 / 浙江 / 河北 / 海峡 / 延边 / 人间 / 黑龙江 / 吉林 / 甘肃 / 西藏 / 东方4K |
| 地方台 | 120 | 城市台新闻综合、都市、影视、生活等 |
| 港澳台 | 7 | 港台电视31/32、台视新闻、TVBS亚洲、东森超视、凤凰香港、TVB Vietnam |
| 海外 | 94 | BBC / CNN / DW / France 24 / Al Jazeera / NHK / EuroNews / Discovery / RTL / ZDF 等 |

## 怎么用

1. **播放器直接播**：m3u 地址填进 PotPlayer、VLC、TiviMate 这类播放器的「网络串流 / 播放列表」。
2. **TVBox 类壳子**：订阅地址填 `tvbox.json` 的地址，进「直播」页就能看到分组。
3. **只认 TXT 的老壳子**：m3u 地址可能不认，自行转成 `分组,#genre#` + `频道名,地址` 的 TXT 再导入。

## 实测口径

拉 m3u8 播放列表 → 若是 master 列表再解一层变体 → 真实下载首个分片，分片 ≥800 字节才算通过。全量候选 15487 条 → 通过 2359 条 → 按频道挑最优线路 → 最后就是这里的 250 条。

## 注意

- 免费源会失效。带 `token=`、`t=`、`k=` 这类时效参数的地址（主要在地方台）几小时到几天就掉，掉了就换别的。
- 本仓库是在云主机（阿里云北京机房 IP）上测的。机房 IP 连不上大部分省级卫视的源，所以「卫视」偏少；家庭宽带下同一批地址往往能播，需要的话本地重测后补进来。
- 源来自公开仓库（iptv-org、Guovin/iptv-api、vbskycn、YueChan/Live、wwb521/live 等）与阿里 CDN 的央视源，仅作个人收视整理。
