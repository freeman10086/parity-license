# Parity License

> **Identifier:** `LicenseRef-Parity-1.0`
> **Classification:** Source-Available Conditional License (**not** OSI-approved Open Source, **not** affiliated with or endorsed by MIT)

A minimal, conduct-based source-available license inspired by single-vendor protest licenses (such as MITNC), generalized around one rule: **research and access parity**.

一份极简、克制的源码可见协议（`1.0`）。受 MITNC 等协议启发，但不针对单一公司，只保留一条底线：**科研与准入对等**。

---

## Summary / 摘要

- **Free for everyone else / 对所有人自由开放**：Permissive use, modification, redistribution, and commercial use, plus an explicit patent grant scoped to each contributor's necessary claims.
  允许自由使用、修改、分发和商用，并附带限定于必要专利的明确专利许可。
- **Conduct, not company names / 对事不对人**：Excludes only commercial entities with publicly verifiable **research double standards** (blocking outside researchers while exempting internal teams) or **arbitrary differential access** without published objective criteria.
  仅排除存在公开可验证**科研双标**（限制外部研究却豁免内部团队）或**无客观标准差别待遇**的商业实体。
- **Clear safe harbors / 明确安全港**：UN/EU/OFAC/BIS sanctions, export controls, and pre-published objective security, privacy, or anti-fraud rules are explicitly excluded from triggering restrictions.
  明确豁免联合国/欧盟/OFAC/BIS 制裁、出口管制以及事先公开的客观安全、隐私与反欺诈规则。
- **Severable & non-contaminating / 可分割且不污染下游**：If an exclusion is unenforceable in a jurisdiction, the base grant stays intact there. Independent modules, aggregation, and personal non-commercial use by ordinary employees are unaffected.
  若排除条款在某法域无效，基础授权仍完好保留；独立模块、聚合打包与普通员工个人非商业使用不受影响。
- **Prospective 30-day cure / 前瞻性 30 天恢复**：Stopping the qualifying conduct and consistently maintaining a verifiable equal-access policy for 30 consecutive days restores rights prospectively.
  停止触发行为并持续公开履行对等政策满 30 个自然日，即前瞻性恢复资格。
- **Copyright & TDM boundaries / 版权与 TDM 边界**：Protects copyrightable expression (not ideas or algorithms). Reserves automated TDM by excluded entities where applicable (e.g., EU Directive 2019/790 Art. 4(3), preserving Art. 3 exceptions).
  仅保护具体表达（非算法思想）；在适用法域明示保留受限实体之 TDM 权利（不影响欧盟第 3 条法定科研例外）。

---

## How to Use / 如何在项目中引用

1. Copy [`LICENSE`](./LICENSE) into your repository root and replace `[Copyright Holder]`.
   将根目录 [`LICENSE`](./LICENSE) 复制到你的仓库并替换 `[Copyright Holder]`。
2. In `package.json`, declare (do **not** write `"MIT"`):
   在 `package.json` 中填写（切勿填写 `"MIT"`）：
   ```json
   "license": "SEE LICENSE IN LICENSE"
   ```
3. Optional SPDX header in source files / 可选源文件头注释：
   ```text
   SPDX-License-Identifier: LicenseRef-Parity-1.0
   ```
4. Label the repository **Source-Available**, not "Open Source".
   对外请标注为 **Source-Available（源码可见）**，勿宣称为 “Open Source”。

---

## Language & Disclaimer / 语言与免责

The English text in [`LICENSE`](./LICENSE) strictly controls; Chinese text here is for reference only. Published as-is without legal review or warranty—consult qualified IP counsel before relying on it in commercial or cross-border disputes.

正式约束效力严格以 [`LICENSE`](./LICENSE) 英文文本为准，中文仅供参考。本仓库文本按原样发布，未经正式律师审阅，不构成法律意见。