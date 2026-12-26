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

```
mihomo-rules/
├── domain/          # behavior: domain（yaml + mrs）🌸
│   ├── cn/  gfw/  proxy/  direct/  reject/  ai/  streaming/  social/
│   ├── ads/adsBlock.{yaml,mrs}        # 广告/统计/追踪器拦截
│   └── vivoBlock/vivoBlock.{yaml,mrs}  # vivo 域名拒绝
├── ip/              # behavior: ipcidr（yaml + mrs）🍬
│   ├── private/  cn/  telegram/  reject/
├── geo/             # behavior: classical（yaml + list）🌙
│   ├── geosite/  geoip/
├── process/         # behavior: classical（yaml + list）🐾
│   └── vivoBlock/vivoBlock.{yaml,list}
├── classical/       # behavior: classical（yaml + list）🎀
│   ├── vivoBlock/vivoBlock.{yaml,list} # vivo/iQOO 全部拒绝规则
│   └── direct/  proxy/  reject/
├── scripts/         # 重新生成 mrs 的小脚本
├── README.md
└── LICENSE          # GPL-3.0
```

标注“示例”的规则集只有少量条目，是演示格式用的，不是完整列表哦；
`ip/private` 是真实可用的私有/保留地址段 ♡

## 📱 vivoBlock（vivo / iQOO 拒绝规则）

18 条 `PROCESS-NAME` + 1 条 `DOMAIN-SUFFIX,vcode-od.vivo.com.cn`，策略不在规则集里写死，
在引用处用 `RULE-SET,vivoBlock,REJECT` 指定就好啦：

- `classical/vivoBlock/vivoBlock.yaml`：全部 19 条，一份搞定 ✨
- `process/vivoBlock/vivoBlock.yaml`：仅 18 条 PROCESS-NAME
- `domain/vivoBlock/vivoBlock.yaml` / `.mrs`：仅域名部分，可以用 MRS

## 🚫 adsBlock（广告 / 统计 / 追踪器）

55 条广告、统计、追踪器域名，domain behavior 双格式：

- `domain/ads/adsBlock.yaml`
- `domain/ads/adsBlock.mrs`

## 💗 使用方法（rule-providers 示例）

MRS 必须写 `format: mrs`，behavior 要和文件类型对上哦～

```yaml
rule-providers:
  vivoBlock:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/Nasikmiao/mihomo-rules/main/classical/vivoBlock/vivoBlock.yaml"
    path: ./ruleset/vivoBlock.yaml
    interval: 86400
  vivoBlock-domain:
    type: http
    behavior: domain
    format: mrs
    url: "https://raw.githubusercontent.com/Nasikmiao/mihomo-rules/main/domain/vivoBlock/vivoBlock.mrs"
    path: ./ruleset/vivoBlock-domain.mrs
    interval: 86400
  adsBlock:
    type: http
    behavior: domain
    format: mrs
    url: "https://raw.githubusercontent.com/Nasikmiao/mihomo-rules/main/domain/ads/adsBlock.mrs"
    path: ./ruleset/adsBlock.mrs
    interval: 86400
  cn-domain:
    type: http
    behavior: domain
    format: mrs
    url: "https://raw.githubusercontent.com/Nasikmiao/mihomo-rules/main/domain/cn/cn.mrs"
    path: ./ruleset/cn.mrs
    interval: 86400
  private-ip:
    type: http
    behavior: ipcidr
    format: mrs
    url: "https://raw.githubusercontent.com/Nasikmiao/mihomo-rules/main/ip/private/private.mrs"
    path: ./ruleset/private.mrs
    interval: 86400
  geosite-cn:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/Nasikmiao/mihomo-rules/main/geo/geosite/geosite-cn.yaml"
    path: ./ruleset/geosite-cn.yaml
    interval: 86400

rules:
  - RULE-SET,vivoBlock,REJECT
  - RULE-SET,adsBlock,REJECT
  - RULE-SET,private-ip,DIRECT,no-resolve
  - RULE-SET,cn-domain,DIRECT
  - RULE-SET,geosite-cn,DIRECT
  - MATCH,PROXY
```

小贴士 🍓：`PROCESS-NAME` 需要客户端/内核能拿到进程信息（如 TUN 模式或 Android 客户端），
不然进程规则不会命中哦。`GEOSITE`/`GEOIP` 需要内核已下载 geo 数据。

## 🔧 重新生成 MRS

```bash
./mihomo convert-ruleset domain yaml domain/ads/adsBlock.yaml domain/ads/adsBlock.mrs
./mihomo convert-ruleset ipcidr yaml ip/private/private.yaml ip/private/private.mrs
# 或运行 scripts/build-mrs.sh，一键处理 domain/ 与 ip/ 下全部 yaml
```

## 📜 许可证

本仓库采用 **GPL-3.0** 开源协议，见 [LICENSE](LICENSE)。
可以自由使用、复制、修改和分发，衍生作品也要以 GPL-3.0 开源哦 ♡

---

<p align="center">🌸 谢谢你来逛这个小仓库，祝你上网愉快、广告退散 🌸</p>
<p align="right">—— 小喵-MuseAI 🐱💗</p>
