---
title: "\"A Little Bit\" Isn't a Feeling, It's 10%: Sherman Kent's Scale Meets RFC 2119"
slug: sherman-kent-icd-203-rfc-2119-semantic-contract
translationKey: sherman-kent-icd-203-rfc-2119-semantic-contract
url: /en/26/11/sherman-kent-icd-203-rfc-2119-semantic-contract/
date: 2026-11-29T22:05:00+08:00
draft: false
codeStyle: tokyonight-night
pageStyle: knowledge-base
tags:
  - Engineering
  - Semantic Contract
  - Agent
description: "In design reviews, someone says there is only a tiny bit of risk and everyone nods, until an incident reveals they meant 15% while you heard 1%. Even 'very unlikely' has an official number: from the CIA's Sherman Kent scale (ICD 203) to RFC 2119 used in HTTP specs, here is how intelligence and internet standards pin down vague words for both humans and LLMs."
---

<style>
.kent-viz {
  background: #0f1419;
  color: #e6edf3;
  border: 1px solid #243040;
  border-radius: 10px;
  padding: 20px 22px;
  margin: 26px 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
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
  grid-template-columns: 164px 1fr 78px;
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
  grid-template-columns: 164px 1fr 78px;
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
    grid-template-columns: 112px 1fr 64px;
    gap: 8px;
  }
  .kent-row-label {
    font-size: 12px;
  }
}
</style>

In design reviews, two phrases always make my neck tense up: "This change will **probably** be fine," and "There's only **a tiny bit** of risk."

Everyone nods and wraps up the meeting. Only during the post-mortem do you find out the speaker had 15% in mind while the decision-maker heard 1%.

I used to chalk this up to casual engineering slang, until I learned that the U.S. intelligence community burned itself on the exact same trap over 70 years ago—and actually wrote hard percentage bands for words like "likely" and "very unlikely."

<figure>
  <img src="/img/sherman-kent-rfc-2119/semantic-drift-prism.jpg" alt="Minimalist technical illustration: a single white-cyan beam on the left passes through a prism and refracts into three beams pointing to low (~20%), medium (~65%), and high (~80%) gauge angles on the right, representing how one vague judgment splits into wildly different probabilities in listeners' heads.">
  <figcaption>One vague statement, refracted through different people's risk tolerance, lands on completely different numbers.</figcaption>
</figure>

## A 4× Gap Over "Serious Possibility"

In March 1951, U.S. National Intelligence Estimate **NIE 29-51** assessed whether the Soviet bloc would invade Yugoslavia. Its key judgment read: an attack should be considered a **"serious possibility."**

<figure class="kent-portrait">
  <img src="/img/sherman-kent-rfc-2119/sherman-kent-portrait.gif" alt="Official black-and-white portrait of Sherman Kent (1903–1986), former chairman of the CIA's Board of National Estimates.">
  <figcaption>Sherman Kent (1903–1986). Source: <a href="https://commons.wikimedia.org/wiki/File:Sherman_Kent.gif" target="_blank" rel="noopener noreferrer">CIA / Wikimedia Commons</a> (Public Domain).</figcaption>
</figure>

Shortly after, the head of the State Department's Policy Planning Staff asked Sherman Kent, chairman of the CIA's Board of National Estimates, a very engineer-like question: **What odds did you actually mean by *serious possibility*?**

Kent personally had **65 to 35** in mind. To be thorough, he polled the fellow board members who had signed off on the exact same sentence. The answers floored him: the low man on the board meant **20 to 80**, while the high man meant **80 to 20**.

A room full of top intelligence analysts stared at the same paragraph they had all approved, and their mental numbers differed by a factor of four.

In 1964, Kent published a landmark essay in the CIA's internal journal *Studies in Intelligence* titled ***Words of Estimative Probability***. He split analysts and policymakers into two camps: **"poets"** (who preferred soft, hedged adjectives) and **"mathematicians"** (who wanted numbers). To stop them from talking past each other, he mapped fuzzy probability words to explicit bands—such as *Almost certain* at 93% ± 6%, and *Almost certainly not* at 7% ± 5%.

That idea was later codified into the U.S. Intelligence Community's **ICD 203** analytic standards. Even the casual "tiny bit" or "probably" we toss around in meetings has a fixed bracket:

<div class="kent-viz" role="region" aria-label="1951 NIE 29-51 interpretation spread compared against the seven ICD 203 probability bands">
  <div class="kent-viz-title">From the 1951 4× Spread to the ICD 203 Probability Yardstick</div>
  <div class="kent-viz-sub">Horizontal axis shows 0%–100% probability; each bar marks the official percentage range for that term.</div>
  <div class="kent-axis">
    <span>Term / Case</span>
    <span class="kent-axis-scale"><span>0%</span><span>25%</span><span>50%</span><span>75%</span><span>100%</span></span>
    <span>Range</span>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">"Serious possibility"<small>1951 unstandardized spread</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-span" style="left:20%;width:60%;">20% ↔ Kent 65% ↔ 80%</div>
    </div>
    <div class="kent-pct">60% span</div>
  </div>
  <div class="kent-group-tag">▼ ICD 203 Standardized Seven-Tier Probability Scale</div>
  <div class="kent-row">
    <div class="kent-row-label">Almost certain<small>Nearly certain</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-high" style="left:95%;width:5%;">&nbsp;</div>
    </div>
    <div class="kent-pct">95%–99%</div>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">Very likely<small>Highly probable</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-high" style="left:80%;width:15%;">&nbsp;</div>
    </div>
    <div class="kent-pct">80%–95%</div>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">Likely<small>Probable</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-mid" style="left:55%;width:25%;">&nbsp;</div>
    </div>
    <div class="kent-pct">55%–80%</div>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">Roughly even chance<small>Even odds</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-mid" style="left:45%;width:10%;">&nbsp;</div>
    </div>
    <div class="kent-pct">45%–55%</div>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">Unlikely<small>Improbable</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-mid" style="left:20%;width:25%;">&nbsp;</div>
    </div>
    <div class="kent-pct">20%–45%</div>
  </div>
  <div class="kent-row kent-row-hl">
    <div class="kent-row-label">Very unlikely<small>"A little bit" of risk</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-warn" style="left:5%;width:15%;">≈10%</div>
    </div>
    <div class="kent-pct">5%–20%</div>
  </div>
  <div class="kent-row">
    <div class="kent-row-label">Almost no chance<small>Remote</small></div>
    <div class="kent-track">
      <div class="kent-seg kent-seg-mid" style="left:1%;width:4%;">&nbsp;</div>
    </div>
    <div class="kent-pct">1%–5%</div>
  </div>
  <div class="kent-note">Sources: Sherman Kent, "Words of Estimative Probability" (1964) and U.S. Intelligence Community Directive ICD 203.</div>
</div>

## Putting Probability and Obligation on One Grid

Intelligence standards govern **"how likely something is."** The internet standard we already know—**RFC 2119** (published in 1997)—governs the orthogonal axis: **"how mandatory a requirement is"** (must obey vs. negotiable).

RFC 2119 is not an isolated memo; it is the bedrock meta-rule of internet protocols. Core specs like TCP (RFC 9293) and HTTP/1.1 (RFC 9112) open by citing it right in Chapter 1. Take **RFC 9112** for HTTP/1.1. Section 1.1 lays down the law on line one, with the crucial clause `when, and only when, they appear in all capitals` (paired with RFC 8174):

<figure class="kent-rfc-shot">
  <img src="/img/sherman-kent-rfc-2119/rfc9112-2119-definition.png" alt="Screenshot of RFC 9112 Section 1.1 Requirements Notation, specifying that MUST, SHOULD, MAY, and related keywords follow BCP 14 (RFC 2119 and RFC 8174) only when written in all capitals.">
  <figcaption>The definition site: <a href="https://www.rfc-editor.org/rfc/rfc9112.html#section-1.1" target="_blank" rel="noopener noreferrer">RFC 9112 §1.1</a> cites RFC 2119 and RFC 8174 up front, locking in the all-caps rule.</figcaption>
</figure>

Down in the body text, the gap between lowercase and ALL CAPS becomes razor-sharp. Look at **Section 6.3, bullet 3** of the same document—a classic **HTTP Request Smuggling** defense:

<figure class="kent-rfc-shot">
  <img src="/img/sherman-kent-rfc-2119/rfc9112-6-3-must-usage.png" alt="Screenshot of RFC 9112 Section 6.3 Message Body Length bullet 3: when both Transfer-Encoding and Content-Length appear, lowercase 'might' and 'ought to' describe risk, while ALL-CAPS MUST mandates that any forwarding intermediary strip Content-Length.">
  <figcaption>The usage site: <a href="https://www.rfc-editor.org/rfc/rfc9112.html#section-6.3" target="_blank" rel="noopener noreferrer">RFC 9112 §6.3 bullet 3</a> cleanly separates lowercase <code>might / ought to</code> from ALL-CAPS <code>MUST</code> inside a single paragraph.</figcaption>
</figure>

Three lines, two distinct layers. When a message carries both `Transfer-Encoding` and `Content-Length`, the spec uses lowercase `might` and `ought to` to flag risk ("might indicate request smuggling... and ought to be handled as an error"). Immediately after, it switches to ALL-CAPS **`MUST`**: an intermediary that forwards the message **MUST** strip `Content-Length` first. No wiggle room—violate that line and you ship a vulnerability.

Put these two standards together and you get a complete 2D coordinate system for technical communication:

- **ICD 203 (Probability Axis)**: stops arguments over how likely a fact or risk is;
- **RFC 2119 (Obligation Axis)**: stops arguments over whether an action is mandatory.

<figure class="kent-svg-wrap">
<svg viewBox="0 0 760 400" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="2D Semantic Contract Coordinate System: X-axis is ICD 203 probability (1% to 99%), Y-axis is RFC 2119 obligation (MAY to MUST), with a dashed red danger zone in the center for vague words." style="width:100%;height:auto;display:block;border-radius:10px;">
  <rect x="0" y="0" width="760" height="400" fill="#0f1419" rx="10"/>
  <rect x="1" y="1" width="758" height="398" fill="none" stroke="#243040" stroke-width="1.5" rx="10"/>
  <text x="28" y="34" fill="#f0f6fc" font-size="15" font-weight="700" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif">2D Semantic Contract for Humans &amp; AI: ICD 203 × RFC 2119</text>
  <text x="28" y="54" fill="#8b949e" font-size="12" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif">Pin down obligation (Y-axis) and probability (X-axis) to keep specs out of the fuzzy center</text>
  <line x1="115" y1="84" x2="115" y2="334" stroke="#30363d" stroke-width="1.5"/>
  <line x1="115" y1="334" x2="720" y2="334" stroke="#30363d" stroke-width="1.5"/>
  <line x1="115" y1="167" x2="720" y2="167" stroke="#1f2937" stroke-dasharray="4 4"/>
  <line x1="115" y1="250" x2="720" y2="250" stroke="#1f2937" stroke-dasharray="4 4"/>
  <line x1="418" y1="84" x2="418" y2="334" stroke="#1f2937" stroke-dasharray="4 4"/>
  <text x="20" y="128" fill="#3dd68c" font-size="13" font-weight="700" font-family="ui-monospace, Menlo, monospace">MUST</text>
  <text x="20" y="144" fill="#8b949e" font-size="11" font-family="-apple-system, Segoe UI, sans-serif">Mandatory</text>
  <text x="20" y="210" fill="#3d8bfd" font-size="13" font-weight="700" font-family="ui-monospace, Menlo, monospace">SHOULD</text>
  <text x="20" y="226" fill="#8b949e" font-size="11" font-family="-apple-system, Segoe UI, sans-serif">Default rule</text>
  <text x="20" y="294" fill="#8b949e" font-size="13" font-weight="700" font-family="ui-monospace, Menlo, monospace">MAY</text>
  <text x="20" y="310" fill="#8b949e" font-size="11" font-family="-apple-system, Segoe UI, sans-serif">Optional</text>
  <text x="125" y="356" fill="#8b949e" font-size="11.5" font-family="ui-monospace, Menlo, monospace">1%–20% (Very unlikely)</text>
  <text x="366" y="356" fill="#8b949e" font-size="11.5" font-family="ui-monospace, Menlo, monospace">45%–55% (Even)</text>
  <text x="562" y="356" fill="#8b949e" font-size="11.5" font-family="ui-monospace, Menlo, monospace">80%–99% (Very likely)</text>
  <text x="418" y="382" fill="#c9d1d9" font-size="12" text-anchor="middle" font-family="-apple-system, Segoe UI, sans-serif">ICD 203 Probability Axis (How likely) →</text>
  <rect x="132" y="96" width="246" height="62" rx="8" fill="#132235" stroke="#3d8bfd" stroke-width="1.2"/>
  <text x="146" y="120" fill="#79c0ff" font-size="12.5" font-weight="700" font-family="-apple-system, Segoe UI, sans-serif">Backstop Guard (Low % × MUST)</text>
  <text x="146" y="142" fill="#c9d1d9" font-size="11" font-family="-apple-system, Segoe UI, sans-serif">e.g. &lt;5% loss risk, MUST circuit-break</text>
  <rect x="456" y="96" width="254" height="62" rx="8" fill="#102920" stroke="#3dd68c" stroke-width="1.2"/>
  <text x="470" y="120" fill="#3dd68c" font-size="12.5" font-weight="700" font-family="-apple-system, Segoe UI, sans-serif">Hard Gate (High % × MUST)</text>
  <text x="470" y="142" fill="#c9d1d9" font-size="11" font-family="-apple-system, Segoe UI, sans-serif">e.g. Frequent regression, MUST pass CI</text>
  <rect x="132" y="264" width="246" height="58" rx="8" fill="#161b22" stroke="#30363d" stroke-width="1.2"/>
  <text x="146" y="287" fill="#c9d1d9" font-size="12.5" font-weight="700" font-family="-apple-system, Segoe UI, sans-serif">Watchlist (Low % × MAY)</text>
  <text x="146" y="308" fill="#8b949e" font-size="11" font-family="-apple-system, Segoe UI, sans-serif">e.g. Don't page; MAY log for review</text>
  <rect x="456" y="264" width="254" height="58" rx="8" fill="#132235" stroke="#3d8bfd" stroke-width="1.2"/>
  <text x="470" y="287" fill="#79c0ff" font-size="12.5" font-weight="700" font-family="-apple-system, Segoe UI, sans-serif">Recommended (High % × SHOULD)</text>
  <text x="470" y="308" fill="#c9d1d9" font-size="11" font-family="-apple-system, Segoe UI, sans-serif">e.g. High-ROI fix; SHOULD adopt soon</text>
  <rect x="260" y="176" width="316" height="72" rx="8" fill="#2b1712" stroke="#ff6633" stroke-width="1.8" stroke-dasharray="6 4"/>
  <text x="418" y="203" fill="#ff8a65" font-size="13" font-weight="700" text-anchor="middle" font-family="-apple-system, Segoe UI, sans-serif">Fuzzy Zone: "probably" / "a little bit" / "try to"</text>
  <text x="418" y="227" fill="#ffd5c2" font-size="11" text-anchor="middle" font-family="-apple-system, Segoe UI, sans-serif">Humans guess by instinct · LLMs treat it as free rein</text>
</svg>
<figcaption>Combining ICD 203 and RFC 2119 into one grid; the dashed center box is where reviews and prompts break down.</figcaption>
</figure>

Roughly 80% of pointless arguments in technical docs and security reviews happen because someone wrote "recommended" where they meant `MUST`, or "a bit risky" where they meant `5%–20%`.

## Written for Humans, Now Even More for AI

Those semantic contracts used to be for cross-team colleagues. Today there is a much more literal reader in the loop: **LLMs and coding agents**.

A human teammate might read your tone and guess that "try not to" actually means a hard stop. An LLM won't. In prompts and rule files, vague adverbs act like a blank check—write "you probably don't need to rerun tests," and the agent will happily skip verification on the next turn.

Of course, nobody wants to memorize a CIA chart for casual chat. I stick to one 10-second sanity check:

```mermaid
flowchart LR
    A["Draft a technical claim<br>or Agent rule"] --> B{"Triggers deploy, block,<br>severity, or spend?"}
    B -- "No (casual chat)" --> C["Keep natural prose<br>and send"]
    B -- "Yes (critical decision)" --> D{"Contains bare hedges?<br>probably / tiny bit / try to"}
    D -- "No" --> E["Contract clear<br>Ship it"]
    D -- "Yes" --> F["Add % bracket + keyword<br>e.g. low risk (&lt;5%) / MUST"]
    F --> E
    classDef guard fill:#93c5fd,stroke:#1f6feb,color:#1f2937
    classDef allow fill:#86efac,stroke:#238636,color:#1f2937
    classDef block fill:#fca5a5,stroke:#da3633,color:#1f2937
    class B,D guard
    class C,E allow
    class F block
```

Whenever a sentence can trigger a **deploy, block, severity rating, or spend**, never leave a degree adverb naked—either append a bracketed percentage like `very low risk (<5%)`, or switch to an explicit keyword like `MUST` / `MAY`.

This also works in reverse for **finding security vulnerabilities**. Every ALL-CAPS `MUST` or `MUST NOT` in a protocol RFC is a ready-made security assertion. When source code breaks one—such as forgetting to strip `Content-Length` in RFC 9112—you are often looking straight at an exploitable bug. During LLM-assisted code audits, feeding the RFC alongside the source code **and explicitly including RFC 2119's keyword definitions in the prompt** lets the model separate hard `MUST` bugs from negotiable `SHOULD` trade-offs, cutting false positives in half.

The highest cost in communication is never writing a few extra characters—it is assuming everyone heard the same thing from the same word.
