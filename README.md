# iptv-live

自用直播源，2026-12-16 逐条实测后整理，只保留当场能出流的地址。

## 拉取地址

- 播放列表（m3u）：`https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/live.m3u8`
- TVBox 订阅（json）：`https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/tvbox.json`
- 国内直连不稳时可用镜像：把 `https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/` 换成 `https://cdn.jsdelivr.net/gh/deshicunxinzhi/iptv-live@main/`

## 内容

共 258 个频道，五个分组：

| 分组 | 数量 | 说明 |
|---|---|---|
| 央视 | 18 | CCTV-1~17 + CCTV-4K，全部走阿里 CDN，最稳 |
| 卫视 | 11 | 东方 / 浙江 / 河北 / 海峡 / 延边 / 人间 / 黑龙江 / 吉林 / 甘肃 / 西藏 / 东方4K |
| 地方台 | 120 | 城市台新闻综合、都市、影视、生活等 |
| 港澳台 | 7 | 港台电视31/32、台视新闻、TVBS亚洲、东森超视、凤凰香港、TVB Vietnam |
| 海外 | 102 | BBC / CNN / DW / France 24 / Al Jazeera / NHK / EuroNews / Discovery 等 |

## 怎么用

1. **播放器直接播**：把 m3u 地址填进 PotPlayer、VLC、TiviMate 等的「网络串流 / 播放列表」。
2. **TVBox 类壳子**：订阅地址填 `tvbox.json` 的地址，进「直播」页即可看到分组。
3. **只吃 TXT 的老壳子**：用 m3u 地址不一定认，可自行转成 `分组,#genre#` + `频道名,地址` 的 TXT。

## 实测口径

拉取 m3u8 播放列表 → 如果是 master 列表再解一层变体 → 真实下载首个分片，分片 ≥800 字节才算通过。全量候选 15487 条，通过 2359 条，再按频道挑最优线路，最后得到这里的 258 条。

## 注意

- 免费源会失效。带 `token=`、`t=`、`k=` 这类时效参数的地址（主要在地方台）几小时到几天就会掉，掉了就换别的。
- 本仓库是在云主机（阿里云北京机房 IP）上测的。机房 IP 访问不了大部分省级卫视的源，所以「卫视」这一组偏少 —— 在家庭宽带下同一批地址往往能播，需要的话可以本地重测后补进来。
- 源均来自公开仓库（iptv-org、Guovin/iptv-api、vbskycn、YueChan/Live、wwb521/live 等）与阿里 CDN 的央视源，仅作个人收视整理，不涉及转载授权。
