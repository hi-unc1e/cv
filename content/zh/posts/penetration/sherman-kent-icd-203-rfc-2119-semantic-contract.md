---
title: "“一点点”不是感觉，是 10%：聊聊谢尔曼·肯特量表与 RFC 2119"
slug: sherman-kent-icd-203-rfc-2119-semantic-contract
translationKey: sherman-kent-icd-203-rfc-2119-semantic-contract
url: /26/11/sherman-kent-icd-203-rfc-2119-semantic-contract/
date: 2026-11-29T22:05:00+08:00
draft: false
codeStyle: tokyonight-night
pageStyle: knowledge-base
tags:
  - 工程协作
  - 语义契约
  - Agent
description: "开评审会常听人说“风险只有一点点”，事后才发现说的人想的是 15%，听的人当成了 1%。其实连“一点点”都有官方刻度：从 CIA 的谢尔曼·肯特量表（ICD 203）到 HTTP 规范都在引用的 RFC 2119，看看情报界和互联网标准是怎么管住模糊词的，写给同事和 AI 都管用。"
---

<style>
.kent-viz {
  background: #0f1419;
  color: #e6edf3;
  border: 1px solid #243040;
  border-radius: 10px;
  padding: 20px 22px;
  margin: 26px 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Noto Sans SC", sans-serif;
}
.kent-viz-title {
  font-size: 15px;
  font-weight: 700;
  color: #f0f6fc;
  margin: 0 0 4px 0;
}
.kent-viz-sub {
  font-size: 12.5px;
  color: #8b949e;
  margin: 0 0 16px 0;
}
.kent-axis {
  display: grid;
  grid-template-columns: 148px 1fr 78px;
  gap: 12px;
  font-size: 11px;
  color: #8b949e;
  margin-bottom: 6px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
}
.kent-axis-scale {
  display: flex;
  justify-content: space-between;
  padding: 0 2px;
}
.kent-row {
  display: grid;
  grid-template-columns: 148px 1fr 78px;
  align-items: center;
  gap: 12px;
  padding: 6px 0;
  border-top: 1px solid #1b2430;
}
.kent-row-label {
  font-size: 13px;
  color: #c9d1d9;
  text-align: right;
  line-height: 1.3;
}
.kent-row-label small {
  display: block;
  font-size: 11px;
  color: #8b949e;
}
.kent-track {
  position: relative;
  height: 22px;
  background: #161f29;
  border-radius: 4px;
  overflow: hidden;
}
.kent-seg {
  position: absolute;
  top: 2px;
  bottom: 2px;
  border-radius: 3px;
  background: #3d8bfd;
  color: #0f1419;
  font-size: 11px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  white-space: nowrap;
}
.kent-seg-high {
  background: #3dd68c;
}
.kent-seg-mid {
  background: #3d8bfd;
}
.kent-seg-warn {
  background: #ff6633;
  color: #0f1419;
}
.kent-seg-span {
  background: rgba(255, 102, 51, 0.25);
  border: 1.5px solid #ff6633;
  color: #ffb899;
}
.kent-pct {
  font-size: 12.5px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  color: #c9d1d9;
  text-align: left;
  white-space: nowrap;
}
.kent-row-hl {
  background: rgba(255, 102, 51, 0.08);
  border-radius: 6px;
  padding-left: 6px;
  padding-right: 6px;
}
.kent-row-hl .kent-row-label,
.kent-row-hl .kent-pct {
  color: #ff8a65;
  font-weight: 700;
}
.kent-group-tag {
  font-size: 11.5px;
  font-weight: 600;
  color: #8b949e;
  letter-spacing: 0.02em;
  margin: 12px 0 4px 0;
  padding-top: 10px;
  border-top: 1px dashed #30363d;
}
.kent-note {
  font-size: 12px;
  color: #8b949e;
  margin-top: 12px;
  line-height: 1.5;
}
.kent-svg-wrap {
  margin: 26px 0;
}
.kent-svg-wrap figcaption {
  font-size: 12.5px;
  color: #8b949e;
  margin-top: 8px;
  text-align: center;
}
.post-content .kent-portrait {
  margin: 24px auto;
  text-align: center;
}
.post-content .kent-portrait img {
  width: 260px;
  max-width: 100%;
  height: auto;
  display: block;
  margin: 0 auto;
  border-radius: 6px;
  border: 1px solid #243040;
}
.post-content .kent-portrait figcaption {
  font-size: 12.5px;
  color: #8b949e;
  margin-top: 8px;
  text-align: center;
}
.post-content .kent-rfc-shot {
  margin: 18px 0 22px;
}
.post-content .kent-rfc-shot img {
  width: 100%;
  height: auto;
  display: block;
  border-radius: 8px;
  border: 1px solid #d0d7de;
}
.post-content .kent-rfc-shot figcaption {
  font-size: 12.5px;
  color: #8b949e;
  margin-top: 8px;
}
@media (max-width: 640px) {
  .kent-axis,
  .kent-row {
    grid-template-columns: 102px 1fr 64px;
    gap: 8px;
  }
  .kent-row-label {
    font-size: 12px;
  }
}
</style>

开评审会的时候，我经常听到两种最让人头皮发麻的词：“这个改动**大概率**没问题”，以及“风险只有**一点点**”。

说完大家都点头散会。真出事复盘才发现，说这话的人心里想的是 15%，拍板的人听成了 1%。

以前我以为这只是中文语境里的“差不多文化”，后来才发现，这事在 70 多年前就把美国情报界坑惨过——而且人家还真给“一点点”和“大概率”定过一套带百分比的死标准。

<figure>
  <img src="/img/sherman-kent-rfc-2119/semantic-drift-prism.jpg" alt="极简技术概念图：左侧一束模糊语句经过棱镜折射，在右侧分裂成三条分别指向低（约 20%）、中（约 65%）、高（约 80%）三个不同刻度的概率仪表光束，象征同一句模糊判断在不同听众脑中产生巨大偏差。">
  <figcaption>同一句模糊判断，经过不同人的风险偏好折射，会在脑中落到完全不同的刻度上。</figcaption>
</figure>

## 一次差出四倍的“严重可能性”

1951 年 3 月，美国国家情报评估报告 **NIE 29-51** 评估苏联阵营是否会进攻南斯拉夫，结论里写了这么一句：进攻应该被视为一个<strong>“严重可能性（serious possibility）”</strong>。

<figure class="kent-portrait">
  <img src="/img/sherman-kent-rfc-2119/sherman-kent-portrait.gif" alt="谢尔曼·肯特（Sherman Kent，1903–1986）官方黑白肖像，美国中央情报局国家评估委员会前主席，现代情报分析之父。">
  <figcaption>谢尔曼·肯特（Sherman Kent，1903–1986）。来源：<a href="https://commons.wikimedia.org/wiki/File:Sherman_Kent.gif" target="_blank" rel="noopener noreferrer">CIA / Wikimedia Commons</a>（公有领域）。</figcaption>
</figure>

报告交上去没多久，国务院政策规划室主任找到 CIA 国家评估委员会主席谢尔曼·肯特（Sherman Kent），问了一个很工程师的问题：<strong>你们说的 <em>serious possibility</em>，换算成赔率到底是多少？</strong>

肯特心里想的是 **65% 对 35%**。为了稳妥，他回去挨个问了一圈一起签字的委员会同僚。结果让他当场破防：同一句话，队里最保守的人理解成 **20% 对 80%**，最激进的人理解成 **80% 对 20%**。

一群最顶尖的情报分析官，盯着同一份自己签了字的报告，理解差出四倍。

1964 年，肯特在 CIA 内部刊物 *Studies in Intelligence* 上写了篇经典论文 ***Words of Estimative Probability***。他把团队里的人分成两派：<strong>“诗人派（poets）”</strong>喜欢用留余地的形容词，<strong>“数学家派（mathematicians）”</strong>只认数字。为了不让这两派互相鸡同鸭讲，他给模糊概率词划了刻度（比如 *Almost certain* 是 93% ± 6%，*Almost certainly not* 是 7% ± 5%）。

这套思想后来被正式写进了美国情报界的分析标准 **ICD 203**，连我们嘴边随口一说的“一点点”和“大概率”，都被钉死了区间：

<div class="kent-viz" role="region" aria-label="1951 年 NIE 29-51 理解跨度与 ICD 203 七档概率区间对照图">
  <div class="kent-viz-title">从 1951 年的四倍偏差，到 ICD 203 七档概率刻度</div>
  <div class="kent-viz-sub">横轴为 0%–100% 概率刻度；每根色块标示该标准词对应的官方百分比区间。</div>
  <div class="kent-axis">
    <span>标准词 / 样本</span>
    <span class="kent-axis-scale"><span>0%</span><span>25%</span><span>50%</span><span>75%</span><span>100%</span></span>
    <span>概率区间</span>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">“严重可能性”<small>1951 年未标准化时的理解分歧</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-span" style="left:20%;width:60%;">20% ↔ 肯特 65% ↔ 80%</div>
    </div>
    <div class="kent-pct">跨度 60%</div>
  </div>
  <div class="kent-group-tag">▼ ICD 203 标准化后的七档概率刻度</div>
  <div class="kent-row">
    <div class="kent-row-label">几乎确定<small>Almost certain</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-high" style="left:95%;width:5%;">&nbsp;</div>
    </div>
    <div class="kent-pct">95%–99%</div>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">很可能<small>Very likely</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-high" style="left:80%;width:15%;">&nbsp;</div>
    </div>
    <div class="kent-pct">80%–95%</div>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">大概率<small>Likely / Probable</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-mid" style="left:55%;width:25%;">&nbsp;</div>
    </div>
    <div class="kent-pct">55%–80%</div>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">五五开<small>Roughly even chance</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-mid" style="left:45%;width:10%;">&nbsp;</div>
    </div>
    <div class="kent-pct">45%–55%</div>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">不太可能<small>Unlikely</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-mid" style="left:20%;width:25%;">&nbsp;</div>
    </div>
    <div class="kent-pct">20%–45%</div>
  </div>
  <div class="kent-row kent-row-hl">
    <div class="kent-row-label">只有一点点<small>Very unlikely</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-warn" style="left:5%;width:15%;">≈10%</div>
    </div>
    <div class="kent-pct">5%–20%</div>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">几乎不可能<small>Almost no chance</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-mid" style="left:1%;width:4%;">&nbsp;</div>
    </div>
    <div class="kent-pct">1%–5%</div>
  </div>
  <div class="kent-note">数据来源：Sherman Kent《Words of Estimative Probability》(1964) 与美国情报界分析标准 ICD 203。</div>
</div>

## 把概率轴和规范轴拼在一起

情报界管的是<strong>“把握有多大”</strong>，而我们更熟悉的互联网标准 **RFC 2119**（1997 年发布），管的是另一条轴：<strong>“有多强制”</strong>（必须照做，还是可以商量）。

它不是一份孤立的文档，而是整个互联网协议的元规则——包括 TCP（RFC 9293）和 HTTP/1.1（RFC 9112）在内，几乎所有现代 RFC 都会在开头第一章先引用它。拿最新的 HTTP/1.1 规范 **RFC 9112** 举例，第 1.1 节一上来就立好了规矩，最关键的一句是 `when, and only when, they appear in all capitals`（配合 RFC 8174 补丁：**当且仅当全大写时，这些词才具有强制规范效力**）：

<figure class="kent-rfc-shot">
  <img src="/img/sherman-kent-rfc-2119/rfc9112-2119-definition.png" alt="HTTP/1.1 规范 RFC 9112 第 1.1 节 Requirements Notation 截图：明确声明 MUST、SHOULD、MAY 等关键词当且仅当全大写时，按 BCP 14（RFC 2119 与 RFC 8174）解释。">
  <figcaption>声明现场：HTTP/1.1 规范（<a href="https://www.rfc-editor.org/rfc/rfc9112.html#section-1.1" target="_blank" rel="noopener noreferrer">RFC 9112 §1.1</a>）开头直接引入 RFC 2119 与 RFC 8174，把“全大写才生效”写死。</figcaption>
</figure>

到了正文里，全大写和小写拉开的差距非常具体。翻到同一份文档的 **第 6.3 节第 3 条**——这是安全圈极熟悉的 **HTTP 请求走私（Request Smuggling）** 防线：

<figure class="kent-rfc-shot">
  <img src="/img/sherman-kent-rfc-2119/rfc9112-6-3-must-usage.png" alt="HTTP/1.1 规范 RFC 9112 第 6.3 节 Message Body Length 第 3 条截图：同时出现 Transfer-Encoding 和 Content-Length 时，用小写 might 和 ought to 描述风险倾向，用全大写 MUST 强制要求中间代理转发前必须先删掉 Content-Length。">
  <figcaption>实战现场：<a href="https://www.rfc-editor.org/rfc/rfc9112.html#section-6.3" target="_blank" rel="noopener noreferrer">RFC 9112 §6.3 第 3 条</a>，同一段话里小写 <code>might / ought to</code> 与全大写 <code>MUST</code> 分工泾渭分明。</figcaption>
</figure>

短短三行，像手术刀一样切了两层：报文同时带 `Transfer-Encoding` 和 `Content-Length` 时，规范用小写的 `might` 和 `ought to` 说明“这可能是请求走私，按理该当错误处理”——这是留有余地的判断；紧接着下一句切回全大写的 **`MUST`**：“如果中间代理决定转发，**必须**先删掉 `Content-Length`”——没有商量空间，谁不照做谁就是漏洞。

把这两份相隔几十年的老标准拼在一起，刚好是一张完整的工程沟通坐标系：

- **ICD 203（概率轴）**：消除对“事实和风险有多大”的扯皮；
- **RFC 2119（强度轴）**：消除对“动作要不要强制执行”的扯皮。

<figure class="kent-svg-wrap">
<svg viewBox="0 0 760 400" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="二维语义契约坐标系：横轴为 ICD 203 概率轴（1% 到 99%），纵轴为 RFC 2119 规范强度轴（MAY 到 MUST），中间标出模糊程度词导致的人类扯皮与 LLM 自由发挥雷区。" style="width:100%;height:auto;display:block;border-radius:10px;">
  <rect x="0" y="0" width="760" height="400" fill="#0f1419" rx="10"/>
  <rect x="1" y="1" width="758" height="398" fill="none" stroke="#243040" stroke-width="1.5" rx="10"/>
  <text x="28" y="34" fill="#f0f6fc" font-size="15" font-weight="700" font-family="-apple-system, BlinkMacSystemFont, PingFang SC, Noto Sans SC, sans-serif">工程与 AI 沟通的二维语义契约：ICD 203 × RFC 2119</text>
  <text x="28" y="54" fill="#8b949e" font-size="12" font-family="-apple-system, BlinkMacSystemFont, PingFang SC, Noto Sans SC, sans-serif">先定“有多强制”（纵轴），再定“有多大把握”（横轴），把句子移出中间模糊区</text>
  <line x1="115" y1="84" x2="115" y2="334" stroke="#30363d" stroke-width="1.5"/>
  <line x1="115" y1="334" x2="720" y2="334" stroke="#30363d" stroke-width="1.5"/>
  <line x1="115" y1="167" x2="720" y2="167" stroke="#1f2937" stroke-dasharray="4 4"/>
  <line x1="115" y1="250" x2="720" y2="250" stroke="#1f2937" stroke-dasharray="4 4"/>
  <line x1="418" y1="84" x2="418" y2="334" stroke="#1f2937" stroke-dasharray="4 4"/>
  <text x="24" y="128" fill="#3dd68c" font-size="13" font-weight="700" font-family="ui-monospace, Menlo, monospace">MUST</text>
  <text x="24" y="144" fill="#8b949e" font-size="11" font-family="PingFang SC, Noto Sans SC, sans-serif">必须 / 强制执行</text>
  <text x="24" y="210" fill="#3d8bfd" font-size="13" font-weight="700" font-family="ui-monospace, Menlo, monospace">SHOULD</text>
  <text x="24" y="226" fill="#8b949e" font-size="11" font-family="PingFang SC, Noto Sans SC, sans-serif">默认应当</text>
  <text x="24" y="294" fill="#8b949e" font-size="13" font-weight="700" font-family="ui-monospace, Menlo, monospace">MAY</text>
  <text x="24" y="310" fill="#8b949e" font-size="11" font-family="PingFang SC, Noto Sans SC, sans-serif">可选</text>
  <text x="125" y="356" fill="#8b949e" font-size="11.5" font-family="ui-monospace, Menlo, monospace">1%–20%（极低 / 一点点）</text>
  <text x="372" y="356" fill="#8b949e" font-size="11.5" font-family="ui-monospace, Menlo, monospace">45%–55%（五五开）</text>
  <text x="580" y="356" fill="#8b949e" font-size="11.5" font-family="ui-monospace, Menlo, monospace">80%–99%（很高 / 确定）</text>
  <text x="418" y="382" fill="#c9d1d9" font-size="12" text-anchor="middle" font-family="PingFang SC, Noto Sans SC, sans-serif">ICD 203 概率轴（把握有多大） →</text>
  <rect x="132" y="96" width="235" height="62" rx="8" fill="#132235" stroke="#3d8bfd" stroke-width="1.2"/>
  <text x="148" y="120" fill="#79c0ff" font-size="13" font-weight="700" font-family="PingFang SC, Noto Sans SC, sans-serif">兜底防御（低概率 × 强约束）</text>
  <text x="148" y="142" fill="#c9d1d9" font-size="11.5" font-family="PingFang SC, Noto Sans SC, sans-serif">例：极低概率(&lt;5%)资损，也 MUST 熔断</text>
  <rect x="460" y="96" width="248" height="62" rx="8" fill="#102920" stroke="#3dd68c" stroke-width="1.2"/>
  <text x="476" y="120" fill="#3dd68c" font-size="13" font-weight="700" font-family="PingFang SC, Noto Sans SC, sans-serif">强制红线（高概率 × 强约束）</text>
  <text x="476" y="142" fill="#c9d1d9" font-size="11.5" font-family="PingFang SC, Noto Sans SC, sans-serif">例：高频回归项，上线前 MUST 跑验收</text>
  <rect x="132" y="264" width="242" height="58" rx="8" fill="#161b22" stroke="#30363d" stroke-width="1.2"/>
  <text x="148" y="287" fill="#c9d1d9" font-size="13" font-weight="700" font-family="PingFang SC, Noto Sans SC, sans-serif">观察项（低概率 × 可选）</text>
  <text x="148" y="308" fill="#8b949e" font-size="11.5" font-family="PingFang SC, Noto Sans SC, sans-serif">例：暂不告警，MAY 记日志待复盘</text>
  <rect x="460" y="264" width="248" height="58" rx="8" fill="#132235" stroke="#3d8bfd" stroke-width="1.2"/>
  <text x="476" y="287" fill="#79c0ff" font-size="13" font-weight="700" font-family="PingFang SC, Noto Sans SC, sans-serif">推荐优化（高概率 × 非阻断）</text>
  <text x="476" y="308" fill="#c9d1d9" font-size="11.5" font-family="PingFang SC, Noto Sans SC, sans-serif">例：高概率提效，SHOULD 采纳不卡发版</text>
  <rect x="274" y="176" width="286" height="72" rx="8" fill="#2b1712" stroke="#ff6633" stroke-width="1.8" stroke-dasharray="6 4"/>
  <text x="417" y="203" fill="#ff8a65" font-size="13.5" font-weight="700" text-anchor="middle" font-family="PingFang SC, Noto Sans SC, sans-serif">模糊雷区：“大概率” / “一点点” / “尽量”</text>
  <text x="417" y="227" fill="#ffd5c2" font-size="11.5" text-anchor="middle" font-family="PingFang SC, Noto Sans SC, sans-serif">人类各自按偏好脑补 · LLM 当成自由发挥许可证</text>
</svg>
<figcaption>把 ICD 203 概率轴与 RFC 2119 规范轴拼成坐标系，中间虚线框就是日常评审和 Prompt 里最容易翻车的模糊区。</figcaption>
</figure>

你会发现，技术文档、安全评估报告里 80% 的无效争论，都是因为有人在需要用 `MUST` 的地方写了“建议”，在需要标 `5%–20%` 的地方写了“有一点风险”。

## 写给人看，现在更是写给 AI 看

以前这套“语义契约”是写给跨团队同事看的，现在多了一个更敏感的读者：**大模型和 Agent**。

人还会根据你的语气猜你说的“尽量不要”是不是底线；LLM 不会，模糊副词在 Prompt 和规则文件里，几乎等价于一张自由发挥的许可证。你写“大概率不用重跑测试”，它下一次就敢直接跳过验收。

当然，日常聊天没必要把整张表背下来，那样太累人。我自己现在只守一条 10 秒检查链路：

```mermaid
flowchart LR
    A["写下一句技术判断<br>或 Agent 规则"] --> B{"会触发上线、拦截、<br>定级或花钱吗？"}
    B -- "否（闲聊/脑暴）" --> C["保持自然口语<br>直接发"]
    B -- "是（关键决策）" --> D{"含裸写的程度副词？<br>大概率 / 一点点 / 尽量"}
    D -- "否" --> E["语义清晰<br>放行"]
    D -- "是" --> F["补括号区间 + 约束词<br>如：风险极低(&lt;5%) / MUST"]
    F --> E
    classDef guard fill:#93c5fd,stroke:#1f6feb,color:#1f2937
    classDef allow fill:#86efac,stroke:#238636,color:#1f2937
    classDef block fill:#fca5a5,stroke:#da3633,color:#1f2937
    class B,D guard
    class C,E allow
    class F block
```

凡是会触发**上线、拦截、定级或花钱**的句子，一律不裸写程度副词——要么顺手在词后面补个括号数字，比如`风险极低（<5%）`，要么直接换成明确的约束词`必须 / 可选`。

顺带一提，这套规则反过来还能直接拿来**找安全漏洞**。协议 RFC 里凡是写了全大写 `MUST` / `MUST NOT` 的地方，本质上就是一条条现成的安全断言——如果源码实现违背了它（比如前面 RFC 9112 里漏删了 `Content-Length`），往往直接对应可利用的高危漏洞。做代码审计时，把协议 RFC 原文和源码实现对照着喂给大模型，**同时把 RFC 2119 的关键词定义一并塞进上下文**，模型就能分清哪条是违背就出洞的 `MUST` 红线、哪条只是可权衡的 `SHOULD`，误报会少掉一大半。

沟通里最贵的成本，从来不是把话说长，而是每个人都以为自己听懂了同一个词。
