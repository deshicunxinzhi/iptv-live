# iptv-live

自用直播源，2026-12-16 在家庭宽带上逐条实测后整理，只保留拉得到播放列表的地址。

## 订阅入口

| 用途 | 地址 |
|---|---|
| TVBox 类壳子订阅 | `https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/tvbox.json` |
| 主播放列表（250 条，最稳） | `https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/live.m3u8` |

GitHub 抽风时用镜像：把 `https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/` 换成 `https://cdn.jsdelivr.net/gh/deshicunxinzhi/iptv-live@main/`

## 分类文件

| 文件 | 条数 | 内容 |
|---|---|---|
| `live.m3u8` | 250 | 精选合集：央视 18 / 卫视 11 / 地方台 120 / 港澳台 7 / 海外 94 |
| `channels/weishi.m3u8` | 50 | 卫视加强包，涵盖东方/浙江/北京/湖南/广东/河北/黑龙江/吉林/江西/云南/贵州/广西/海南/青海/西藏/山西/河南/海峡/厦门/深圳/大湾区/南方/三沙/农林/星空/甘肃/延边/人间等 |
| `channels/hmtv.m3u8` | 43 | 香港 + 澳门：翡翠台、无线新闻、HOY TV、ViuTV、RTHK 31/32、凤凰四台、香港卫视、澳视、澳门资讯等 |
| `channels/tw.m3u8` | 66 | 台湾：台视、中视、华视、公视、民视、TVBS 系、东森系、三立系、靖天系、八大、纬来、大爱、MOMO、Viva 等 |
| `channels/lunbo.m3u8` | 18 | 轮播剧场：CHC 系、经典电影、都市剧场、欢笑剧场、湖南影视剧、浙江教科影院等 |

`channels/*.m3u8` 可以单独当播放列表用，把地址直接填进 PotPlayer / VLC / TiviMate / TVBox 的播放列表就行。

## 实测口径

拉 m3u8 → 若是 master 列表再解一层变体 → 下载首分片，能拿到数据才算通。
全量候选 19574 条唯一地址 → 首轮 10255 通 → 二次复检 6116 通 → 按频道挑优、去重后就是本仓库这些内容。
`channels/` 里四个文件发布后又复测一轮：卫视 50/50、轮播 18/18、台湾 61/66、港澳 36/43。

## 注意

- **带 `jsbt=` `jsbk=` `wsSession=` `u=&t=&k=` `txSecret=` 这类参数的地址是削了时效和 IP 的**，几小时到几天就失效（或换宽带 IP 就 403）。这类地址已尽量从主列表中剔掉，`channels/` 里仍有少量。
- 部分省级卫视源绑定了运营商 IPTV 网段（典型是 `tsfile/live` 那类），非对应宽带可能罜不了，换一条线路就行。
- 源来自公开仓库（iptv-org、Guovin/iptv-api、vbskycn、YueChan/Live、wwb521/live、CCSH/IPTV、ChiSheng9/iptv 等）与阿里 CDN 的央视源，仅供个人收视整理。
