# A heavy-use Grok Bot fleet

This is a de-identified public showcase of one personal operating model: more than twenty specialized Grok Bots that cooperate on real, recurring work. It is not a product pitch, and it does not describe a live private site, private data, or private repositories.

The application theme is simple. Grok Bot is used as a team, not as a single chat window. A coordinator routes work. Shared rules keep every bot inside the same constraints. A due ledger chases deadlines. A quota ledger rations public-X reads. An engineering pipeline then forces a specification, a machine-checkable gate, an implementation, and an independent acceptance pass — with bots from different model providers reviewing one another’s work.

## 1. Bot team division of labor

The fleet is organized by role, not by a single general-purpose agent doing every step.

**Coordinator.** A coordinator bot (總管) receives requests from the owner, records the exact instruction and time, and routes each piece of work to the bot whose job it is. Other bots do not treat one another’s say-so as owner approval. When a question has to go back to the owner, it goes through the coordinator.

**Shared rulebook (bot-shared-rules).** Every bot follows one common rulebook instead of inventing local policy. The public-safe parts of that rulebook are:

- **Handoffs and deadlines.** Work is handed to a named bot with a due time. The receiving bot owns the result until it is marked done or formally passed on.
- **One-way information links.** A bot may be pointed at a file, a ledger row, or a prior delivery. That pointer is for reading. It is not a grant to edit the source, enlarge the scope, or notify a wider audience.
- **Public-X read quotas.** Reading public X is budgeted. Bots record use against a shared ledger so one job cannot silently exhaust the daily budget for the rest of the fleet.
- **Hard prohibitions.** Bots do not post, merge, pay, or send messages on the owner’s behalf unless the owner has explicitly approved that specific action. They do not expose private data in public artifacts.
- **Routine receipts.** Recurring jobs leave a short, checkable receipt: what ran, whether it succeeded, and where the evidence is.
- **Evidence on handoff.** A handoff includes the command or check that was run, the exit code, a one-line result, and pointers to the artifacts. A claim without evidence is not a delivery.

**Due ledger / chase board.** Open work is written as rows on a due ledger: due time (JST), owner bot, expected delivery, who is waiting, and status. After a due time, the row is subject to a T+15 self-check — a short, scheduled confirmation that the delivery happened, the evidence is present, and the status is honest. Overdue work is chased by role, not by improvising a new process.

**Shared X quota ledger.** Public-X reads share one account-level budget. The fleet keeps a ledger of per-bot daily budgets and actual use so planning, research, and acceptance jobs can coexist without surprise exhaustion.

Provider names are intentionally omitted here. The point is the operating model: specialized roles, shared constraints, and written evidence. Whether to name providers is an owner decision before this text goes public.

## 2. The work-work engineering pipeline

Non-trivial engineering work follows four stages, each owned by a different bot.

1. **Specification (planner bot).** The planner writes a specification that states the goal, the constraints, the acceptance criteria, and what must not change. The specification is treated as a frozen artifact. Later rulings go into an addendum, or the specification is revised and the new sha256 is sent to the gate author before a gate is built.
2. **Acceptance gate (a separate bot).** A second bot writes check scripts pinned to that specification’s sha256. The gate includes self-tests, documented exit codes (`0` pass, `1` fail, `2` environment or usage error), and a final `RESULT` line. The gate is itself reviewed before implementation starts. A failing baseline on the pre-change tree is expected and recorded.
3. **Implementation (a third bot).** A third bot changes only the files in scope and must not edit the gate. It reruns the gate and reports the exit code and `RESULT` line with the delivery.
4. **Independent acceptance (a fourth bot).** A fourth bot reruns the gates itself, checks that the gate files were not modified, and accepts or rejects on the evidence. Bots from different model providers review one another’s work, so a specification, a gate, a patch, and an acceptance decision are not produced by a single model in isolation.

### Worked example: mobile redesign, 2026-12-04 (JST)

On 2026-12-04 the owner asked for a better phone layout on the private web collector site. The pipeline ran the same afternoon.

- **13:53 JST — specification.** A 375-pixel-wide review found a sticky header taking about 68% of the screen, in-page anchors hidden under that header, a key section (the engineering-line plain-language cards that were supposed to stay easy to reach) sitting at about 88% of the way down the page, and 280 tap targets under 44 pixels.
- **Gate.** A separate bot wrote a new 19-check mobile gate, run in headless Chrome at 375 pixels wide, as an add-on. The original 28 checks stayed in force and were not rewritten.
- **Implementation, then acceptance.** An implementer changed layout and styles only. An independent acceptor reran both gates the same afternoon. The result was 19/19 mobile checks passing and 28/28 original checks passing, with the Chrome pass actually executed rather than skipped.

The example is about the method: measure, pin a gate to a specification sha256, implement, and have a different bot rerun the checks. It is not an invitation to visit the private site.

## 3. Web collector site — architecture only

The web collector is a static site generator written in Python’s standard library (3.10 or newer). It uses no third-party packages and does not contact the network while building.

It reads the bots’ daily output files **read-only**. It never writes back into those sources. Before rendering, it applies privacy filters so secret-like strings, payment-card-like numbers, and private links are removed or redacted from the generated pages.

The output is a deterministic static site: HTML, CSS, and a small amount of enhancement script, all pre-rendered so the pages remain readable if scripting is off. The same inputs and the same pinned clock produce bit-identical output. The site loads **zero external resources** — no remote fonts, analytics, or CDNs — and ships with a strict Content Security Policy, no inline scripts, and no inline event handlers. It is served privately to the owner’s own devices. This showcase does not describe the hosting arrangement, the address, or the private source folders.

On a narrow phone viewport the layout is a single column. Navigation is sized for a thumb, long paths wrap, tables scroll inside their container instead of widening the page, and the engineering-line plain-language cards stay near the top of the home page.

### De-identified screenshot suggestions

If screenshots are added to a future public repository, capture them from a **fixture build**, not from a live daily run.

- Replace every card title, body, and status line with invented fixture copy such as “Daily briefing” or “Status: on track.”
- Blur or replace person names, account handles, and any quoted message text.
- Replace real source paths with short fake ones such as `reports/day-01.md`. Never show private folder names.
- Hide or crop the browser address bar so no private hostname can appear.
- Omit or fully invent any table of tickets, chase-board rows, or bot inventory. Do not reuse real task titles.
- Prefer 375-pixel-wide captures of three fixture pages: the home page (showing the shortened header, thumb navigation, and engineering cards near the top), one day page, and the history index.
- If a table is visible, keep it inside its horizontal scroller and fill it with short invented labels only.
- Do not include build logs, check output, or file digests in the frames.

## Screenshots

The images below were captured from a fixture build of the static generator, not from a live daily run. **Synthetic fixture data.** Card titles, dates, bodies, and status lines are invented. After the build, source paths in the generated files were rewritten to the neutral prefix `/demo`. Headless Chrome was used, so the frames have no browser address bar.

### Home, 375 px wide

![Home page on a 375-pixel-wide phone viewport](screenshots/mobile-home.png)

The home page in a single column: a short header, search, today's overview pills, the engineering-line plain-language cards (including a decision card) near the top, then groups A, B, and C, with thumb-sized group tabs fixed at the bottom.

### One day page, 375 px wide

![Day page for 2030-01-08 on a 375-pixel-wide phone viewport](screenshots/mobile-day.png)

A historical day snapshot for 2030-01-08. Group order stays A, B, C, then a short note pointing to the home page for the engineering-line cards.

### History index, 375 px wide

![History index on a 375-pixel-wide phone viewport](screenshots/mobile-history.png)

The date index for the five-day fixture window, with per-day status counts.

### Home, desktop width

![Home page at a 1280-by-900 desktop viewport](screenshots/desktop-home.png)

The same home page at 1280×900. Group tabs sit in the header, and the overview pills wrap into a row.

## 繁中摘要

這份說明展示的是一種重度使用方式：用二十多隻分工的 Grok Bot 一起做日常工作，而不是只用單一對話窗。

總管負責把主人的交辦轉給對的 Bot。全隊共用一份準則，涵蓋交棒與期限、單向資訊連結、公開 X 讀取額度、硬性禁止、例行收據，以及交棒時要附的證據。到期清單（催辦板）用 T+15 自查追進度；另有一份共用的公開 X 額度帳本，限制每隻 Bot 的每日用量。

工程流水線分成四段，而且由不同 Bot 負責：規劃 Bot 寫規格，閘門 Bot 依規格的 sha256 寫檢查腳本（含自測、結束碼 0／1／2 與 RESULT 行），實作 Bot 只改範圍內的檔、不改閘門，驗收 Bot 再獨立重跑閘門。不同模型供應商的 Bot 互相審查對方的產出。2026-12-04（JST）的手機版改版是同一天下午跑完的例子：13:53 的規格在 375px 寬度下量到黏住的頁首約佔螢幕 68%、錨點被蓋住、關鍵區塊約在全頁 88% 處、280 個點選目標小於 44px；接著寫了 19 項手機閘門（無頭 Chrome、375px），實作後由驗收方重跑，19／19 與原有 28／28 項檢查都通過。

網頁收集站只談架構：以 Python 標準函式庫做靜態站產生器，只讀各 Bot 的每日落檔、套用隱私過濾，輸出可重現、不載入任何外部資源、並帶嚴格 CSP 的靜態站，只供主人自己的裝置閱讀。公開截圖必須用合成夾具，並模糊或替換真實文字、路徑與位址列。
