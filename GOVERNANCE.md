# Governance · 治理規則

[English](#english) · [繁體中文](#繁體中文)

```mermaid
flowchart LR
  subgraph Sources["Discovery sources · 來源"]
    S1[GitHub topic search<br/>每週依主題搜尋]
    S2[Awesome-list diff<br/>已收錄清單的新連結]
    S3[Forwarded links / X posts<br/>Gary 轉貼 → queue/inbox.yaml]
    S4[New-tool issues<br/>社群推薦]
  end
  S1 & S2 & S3 & S4 --> D[discover.py<br/>dedupe · relevance · score]
  D --> C((candidate))
  C -->|weekly review PR<br/>✅ ticked + merged| L((listed))
  C -->|❌ ticked| R((rejected<br/>queue/rejected.yaml))
  L -->|bot: archived / stale /<br/>star drop / superseded| W((watch))
  W -->|bot: signals cleared| L
  L & W -->|proposal · ⛔ ticked| X((deprecated<br/>kept in list, ⛔ section))
  X -->|≥ 90 days + 🗑 ticked| RM((removed<br/>history/removed.yaml))
  X -->|↩️ keep| L
  classDef human fill:#ffe9a8,stroke:#b38f00;
  classDef bot fill:#d9ecff,stroke:#2b6cb0;
  class C,R,X,RM human; class W bot;
```

## Repos · repo 架構

```mermaid
flowchart LR
  SRC["🔒 awesome-hub-gh-src (private)<br/>data/ · taxonomy/ · queue/ · scripts/ · workflows"]
  SRC -->|publish.yml| HUB["🌐 awesome-hub-gh<br/>index README · api/tools.json · schema · issues"]
  SRC -->|publish.yml| L1[awesome-video-toolkit]
  SRC --> L2[awesome-ui-motion-skills]
  SRC --> L3[awesome-music-gen-toolkit]
  SRC --> L4[awesome-image-gen-toolkit]
  SRC --> L5[awesome-voice-toolkit]
  SRC --> L6[awesome-agent-toolkit]
  SRC --> L7[awesome-audio-dev-toolkit]
  HUB -.->|New-tool issues → issue-intake.yml| SRC
```

- **Source (private, proposed `awesome-hub-gh-src`):** the only place data is edited. Weekly refresh, discovery and the review PR run here, so bot noise and half-finished candidates never show up publicly.
- **`awesome-hub-gh` (public shell):** a thin index — README describing every list, links to each list repo, the combined search JSON, the schema, these rules, and the single issue inbox for all lists.
- **One public repo per list:** README (EN + 繁中) and `data/tools.json`; each keeps its own stars and search ranking. Generated — never edited by hand.
- **Sync:** `publish.yml` exports everything with `scripts/publish.py all` and pushes only when content changed, using a fine-grained token limited to these 8 repos.
- 來源 repo（私人）是唯一編輯資料的地方；`awesome-hub-gh` 是公開入口與收件匣；每份清單各自一個公開 repo，全部由 `publish.yml` 自動同步。

## English

### Principles
1. **Bots propose, a human decides.** Nothing is added, deprecated or removed without a maintainer's explicit tick.
2. **Facts are automatic, judgement is not.** Stars, pushes, releases, archive status and the reversible `listed ⇄ watch` flag are updated weekly by a bot. Everything else needs review.
3. **Never silently delete.** Old tools move to a visible ⛔ *deprecated* section first; removal is a second, separate approval after a grace period. Removed entries keep their full history in `history/removed.yaml`.
4. **Every entry has provenance.** `curation.sources` records who recommended it and why (post, article, issue, search query).

### Lifecycle (`lifecycle.status`)
| Status | Meaning | Who changes it |
|---|---|---|
| `candidate` | Found by discovery or suggested; lives in `queue/candidates.yaml` | bot / contributor |
| `listed` | In the published list | **maintainer** (approve) |
| `watch` | Still listed, but a health signal fired (👀) | bot (auto, reversible) |
| `deprecated` | Kept for reference in the ⛔ section | **maintainer** |
| `removed` | Moved to `history/removed.yaml` | **maintainer**, ≥ `removal_grace_days` after deprecation |
| `rejected` | Declined candidate; kept so it is not rediscovered | **maintainer** |

Every transition appends `{date, from, to, by, reason, ref}` to `lifecycle.history`; `validate.py` rejects illegal transitions.

### Health signals (weekly, `staleness.py`)
- archived on GitHub · repo 404 · no push for `stale_days` (365) · stars down ≥ `star_drop_pct` (10 %) over 90 days · a `superseded-by` relation
- Any signal → `watch`. **Hard** signals (archived, 404, superseded, no push for `deprecate_days` = 730) → a *deprecate* proposal in the next review PR. Deprecated ≥ 90 days → a *remove* proposal.
- "Old but still the standard" (e.g. Real-ESRGAN, ControlNet) is common — tick **↩️ keep** to snooze the proposal for 180 days.

### Candidate score (0–100, `scripts/common.py: score`)
| Part | Points | Rule |
|---|--:|---|
| popularity | 0–30 | 6 × log10(stars + 1) |
| momentum | 0–20 | 5 × log10(stars per month since creation + 1) |
| freshness | 0–20 | pushed ≤ 30 d: 20 · ≤ 90 d: 15 · ≤ 180 d: 10 · ≤ 365 d: 5 |
| license | 0–10 | permissive/public domain 10 · copyleft 8 · custom 4–5 · unknown 0 |
| agent | 0–10 | skill/MCP 10 · CLI/API 7 · library 4 |
| source boost | 0/10 | forwarded by the maintainer or from a curated post |

Candidates must also match the domain's `relevance_terms`; archived repos score 0. Default bar: `candidate_min_score: 45`, max 10 per domain per week (forwarded links always shown). The score only orders the queue — it never auto-approves. For the motion list, Gary's 4-bar quality rule still applies (official · live data · enforcement · non-obvious depth); record the verdict in `curation.editorial`.

### Why a weekly review PR (and not one PR per tool, or a dashboard)?
| Option | Verdict |
|---|---|
| One PR / issue per candidate | Noisy (10–50 notifications a week), hard to compare candidates side by side |
| Queue file edited by hand | Works, but editing YAML on a phone is painful |
| Web dashboard (Page) | Nicest UI, but needs hosting and a write-back path with credentials |
| **One weekly PR with checkboxes** ✅ | One notification, tick boxes on mobile, the diff shows exact YAML, merge = decision, full audit trail in git |

Secondary path: tell the bot in chat ("add voicestudio, keep real-esrgan") — it runs `review.py apply --decisions`, the same code path. A read-only dashboard can be generated later from `api/*.json`.

### Roles
- **Maintainer:** [@romanticamaj](https://github.com/romanticamaj) — the only one who merges review PRs.
- **Bot:** GitHub Actions (`weekly-refresh`, `weekly-discovery`, `apply-review`, `issue-intake`) with the default `GITHUB_TOKEN`.
- **Contributors:** open *New tool* / *Outdated* issues or PRs that add candidates.

## 繁體中文

### 原則
1. **機器人提案，真人決定。** 沒有維護者明確打勾，任何工具都不會被新增、淘汰或移除。
2. **事實自動更新，判斷要人審。** 星數、更新時間、版本、是否封存，以及可逆的「列出 ⇄ 觀察中」標記，由機器人每週更新；其他都要審核。
3. **不偷偷刪除。** 舊工具先移到清單裡看得到的 ⛔「已淘汰」區；真正移除是寬限期後的第二次核准，完整紀錄保留在 `history/removed.yaml`。
4. **每筆都有出處。** `curation.sources` 記錄誰推薦、為什麼（貼文、文章、issue、搜尋條件）。

### 生命週期
`candidate`（候選，放 `queue/candidates.yaml`）→ `listed`（列出，需維護者核准）→ `watch`（觀察中，機器人依健康訊號自動標記、可自動恢復）→ `deprecated`（已淘汰，需核准，仍保留顯示）→ `removed`（移除，需淘汰滿 90 天＋再次核准）。被拒絕的候選標 `rejected`，保留以免重複被找到。每次變動都寫入 `lifecycle.history`。

### 健康訊號
GitHub 封存、repo 404、超過 365 天沒更新、90 天內星數掉 10% 以上、有「被取代」關係 → 自動標「觀察中」。封存、404、被取代、超過 730 天沒更新 → 下次審核 PR 出現「淘汰提案」。像 Real-ESRGAN、ControlNet 這種「舊但仍是標準」的工具，勾 **↩️ keep** 就會延後 180 天再提。

### 候選分數
熱門度 30＋成長速度 20＋更新新鮮度 20＋授權 10＋agent 支援 10＋來源加分 10（維護者轉貼或來自精選貼文），另外必須符合該領域的關鍵字。分數只用來排序，**不會自動核准**。motion 清單沿用 Gary 原本的四道品質門檻（官方／即時資料／強制規範／非顯而易見的深度），結果記在 `curation.editorial`。

### 為什麼選「每週一個審核 PR」
一週只收到一則通知、手機上就能勾選、diff 直接顯示 YAML、合併即生效、git 留下完整紀錄。每個工具開一個 PR 太吵；手改 YAML 在手機上很痛苦；網頁儀表板最好看但要架站和寫回權限，之後可以用 `api/*.json` 再做唯讀版。另外也可以直接在聊天裡跟 bot 說「加 voicestudio、real-esrgan 保留」，它會走同一套 `review.py apply`。
