# 🌸 mihomo-rules 🌸

> 粉粉嫩嫩的规则集小窝，欢迎来串门呀 (˶ᵔᵕᵔ˶) ♡

个人存放、所有人都可以调用的 **mihomo（Clash Meta）内核规则集** 仓库 🍓
按类型乖乖分类，每个能转换的规则集都有 `.yaml` + `.mrs` 双份，拿走就能用～

---

## 🎀 小提醒：MRS 的小脾气

mihomo 内核的 MRS 二进制格式只支持 `domain` 和 `ipcidr` 两种 behavior 哦。
`classical`（含 `PROCESS-NAME`、`GEOSITE`、`GEOIP` 等）内核不支持转 MRS，硬转会 panic 的 (；´д｀)

- 🌷 `domain/`、`ip/`：`.yaml` + `.mrs` 双格式，内容一模一样
- 🌷 `classical/`、`process/`、`geo/`：`.yaml` + `.list`（text 格式），没有 `.mrs`，这是内核限制不是偷懒啦

## 🧸 目录结构

一层套一层分类好啦：先按 behavior 分大类，再按用途分子类，文件乖乖住在自己的子类里，
同名文件只留一份，不重复、不乱放 ♡

```
mihomo-rules/
├── domain/                       # behavior: domain（yaml + mrs）🌸
│   ├── Ads/                      # 广告 / 统计 / 追踪器拦截
│   │   ├── Ads.{yaml,mrs}
│   │   └── TrackBlock.{yaml,mrs}
│   ├── Region/                   # 地区域名
│   │   ├── cn.{yaml,mrs}
│   │   └── gfw.{yaml,mrs}
│   ├── Routing/                  # 分流策略域名
│   │   ├── direct.{yaml,mrs}
│   │   ├── proxy.{yaml,mrs}
│   │   └── reject.{yaml,mrs}
│   └── Service/                  # 服务类域名
│       ├── ai.{yaml,mrs}
│       ├── social.{yaml,mrs}
│       └── streaming.{yaml,mrs}
├── ip/                           # behavior: ipcidr（yaml + mrs）🍬
│   ├── Region/cn-ip.{yaml,mrs}           # 地区 IP 段
│   ├── Reserved/private.{yaml,mrs}       # 私有 / 保留地址
│   ├── Routing/reject-ip.{yaml,mrs}      # 分流策略 IP 段
│   └── Service/telegram-ip.{yaml,mrs}    # 服务类 IP 段
├── geo/                          # behavior: classical（yaml + list）🌙
│   ├── geosite/                  # GEOSITE 规则
│   │   ├── geosite-cn.{yaml,list}
│   │   ├── geosite-gfw.{yaml,list}
│   │   └── geosite-private.{yaml,list}
│   └── geoip/                    # GEOIP 规则
│       ├── geoip-cn.{yaml,list}
│       └── geoip-private.{yaml,list}
├── process/                      # behavior: classical（yaml + list）🐾
│   └── Routing/reject-process.{yaml,list}  # 进程分流
├── classical/                    # behavior: classical（yaml + list）🎀
│   └── Vendor/vivoBlock.{yaml,list}        # 拦截厂商数据上报
├── scripts/                      # 重新生成 mrs 的小脚本
├── README.md
└── LICENSE                       # GPL-3.0
```

标注“示例”的规则集只有少量条目，是演示格式用的，不是完整列表哦；
`ip/Reserved/private` 是真实可用的私有/保留地址段 ♡

## 📱 vivoBlock（让厂商上报乖乖停下 🌸）

vivoBlock 的作用是拦截厂商在后台拉取数据、偷偷上报的小动作 🍓
把相关的系统进程和上报域名拦下来，让手机安安静静做自己的事～

18 条 `PROCESS-NAME` + 1 条 `DOMAIN-SUFFIX,vcode-od.vivo.com.cn`，策略不在规则集里写死，
在引用处用 `RULE-SET,vivoBlock,REJECT` 指定就好啦：

- `classical/Vendor/vivoBlock.yaml`：全部 19 条，一份搞定 ✨（classical 不支持 MRS，另有同内容 `.list`）

## 🚫 TrackBlock（广告 / 统计 / 追踪器）

57 条广告、统计、追踪器域名，domain behavior 双格式：

- `domain/Ads/TrackBlock.yaml`
- `domain/Ads/TrackBlock.mrs`

## 💗 使用方法（rule-providers 示例）

以 TrackBlock 为例，其他规则集照着换名字和路径就好啦～
MRS 必须写 `format: mrs`，behavior 要和文件类型对上哦～

```yaml
rule-providers:
  TrackBlock:
    type: http
    behavior: domain
    format: mrs
    url: "https://raw.githubusercontent.com/Nasikmiao/mihomo-rules/main/domain/Ads/TrackBlock.mrs"
    path: ./ruleset/TrackBlock.mrs
    interval: 86400

rules:
  - RULE-SET,TrackBlock,REJECT
  - MATCH,PROXY
```

小贴士 🍓：`PROCESS-NAME` 需要客户端/内核能拿到进程信息（如 TUN 模式或 Android 客户端），
不然进程规则不会命中哦。`GEOSITE`/`GEOIP` 需要内核已下载 geo 数据。

## 🔧 重新生成 MRS

```bash
./mihomo convert-ruleset domain yaml domain/Ads/TrackBlock.yaml domain/Ads/TrackBlock.mrs
./mihomo convert-ruleset ipcidr yaml ip/Reserved/private.yaml ip/Reserved/private.mrs
# 或运行 scripts/build-mrs.sh，一键处理 domain/ 与 ip/ 下全部 yaml
```

## 📜 许可证

本仓库采用 **GPL-3.0** 开源协议，见 [LICENSE](LICENSE)。
可以自由使用、复制、修改和分发，衍生作品也要以 GPL-3.0 开源哦 ♡

---

<p align="center">🌸 谢谢你来逛这个小仓库，祝你上网愉快、广告退散 🌸</p>
<p align="right">—— 小喵-MuseAI 🐱💗</p>
