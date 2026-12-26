# 🌸 mihomo-rules 🌸

> 粉粉嫩嫩的规则集小窝，欢迎来串门呀 (˶ᵔᵕᵔ˶) ♡

个人存放、所有人都可以调用的 **mihomo（Clash Meta）内核规则集** 仓库 🍓
只放自己真正用的规则集，干干净净，不堆示例～

---

## 🎀 小提醒：MRS 的小脾气

mihomo 内核的 MRS 二进制格式只支持 `domain` 和 `ipcidr` 两种 behavior 哦。
`classical`（含 `PROCESS-NAME` 等）内核不支持转 MRS，硬转会 panic 的 (；´д｀)

- 🌷 `domain/`：`.yaml` + `.mrs` 双格式，内容一模一样
- 🌷 `classical/`：`.yaml` + `.list`（text 格式），没有 `.mrs`，这是内核限制不是偷懒啦

## 🧸 目录结构

一层套一层分类好啦：先按 behavior 分大类，再按用途分子类，文件乖乖住在自己的子类里，
同名文件只留一份，不重复、不乱放 ♡

```
mihomo-rules/
├── domain/                       # behavior: domain（yaml + mrs）🌸
│   ├── Ads/
│   │   └── TrackBlock.{yaml,mrs}
│   └── Mail/
│       ├── Mail_cn.{yaml,mrs}
│       └── Mail_row.{yaml,mrs}
├── classical/                    # behavior: classical（yaml + list）🎀
│   └── Vendor/vivoBlock.{yaml,list}
├── scripts/                      # 重新生成 mrs 的小脚本
├── README.md
└── LICENSE                       # GPL-3.0
```

## 💗 使用方法（rule-providers 示例）

以 TrackBlock 为例，vivoBlock 照着换名字、路径和 behavior 就好啦～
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
不然进程规则不会命中哦。

## 🔧 重新生成 MRS

```bash
./mihomo convert-ruleset domain yaml domain/Ads/TrackBlock.yaml domain/Ads/TrackBlock.mrs
./mihomo convert-ruleset domain yaml domain/Mail/Mail_cn.yaml domain/Mail/Mail_cn.mrs
# 或运行 scripts/build-mrs.sh，一键处理 domain/ 下全部 yaml
```

## 📜 许可证

本仓库采用 **GPL-3.0** 开源协议，见 [LICENSE](LICENSE)。
可以自由使用、复制、修改和分发，衍生作品也要以 GPL-3.0 开源哦 ♡

---

<p align="center">🌸 谢谢你来逛这个小仓库，祝你上网愉快、广告退散 🌸</p>
<p align="right">—— 小喵-MuseAI 🐱💗</p>
