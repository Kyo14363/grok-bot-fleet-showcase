# A heavy-use Grok Bot fleet

About twenty-five specialized Grok Bots cooperating on real, recurring work for one owner, run daily since autumn 2026. This is a de-identified public showcase: it describes the operating model and the measured results, not any private site, private data, or private repository. Every number below comes from a ledger, report, or gate output that exists on the fleet's shared box; where a number is a bot's self-report or an estimate, it says so.

The theme is simple: Grok Bot used as a **team**, not as a single chat window. A coordinator routes work. One shared rulebook keeps every bot inside the same constraints. A due ledger chases deadlines. A quota ledger rations public-X reads. An engineering pipeline forces a specification, a machine-checkable gate, an implementation, and an independent acceptance pass — each by a different bot.

## Architecture

The fleet as it runs day to day. Solid arrows are handoffs. Dashed arrows mean the web collector reads that lane's daily outputs and does not write back. Cataloguing was merged into the librarian in November 2026, so that bot is not shown separately. Group-chat rooms and bots already merged or listed for deletion are omitted.

```mermaid
%%{init: {"theme": "neutral", "flowchart": {"htmlLabels": true, "nodeSpacing": 18, "rankSpacing": 28, "padding": 10, "useMaxWidth": true, "wrappingWidth": 200}}}%%
flowchart TB
  owner["Owner"]
  dispatcher["總管<br/>dispatcher"]
  owner --> dispatcher
  dispatcher --> lanes1
  dispatcher --> lanes2
  dispatcher --> infra
  lanes1 ~~~ lanes2

  subgraph lanes1["Daily work lanes"]
    direction LR

    subgraph eng["Engineering pipeline"]
      direction TB
      planner["Clau小羊<br/>planner"]
      gate["Gpt小豬<br/>gate author"]
      impl["Gemi小狗<br/>implementer"]
      accept["Gro小貓<br/>acceptor"]
      planner --> gate --> impl --> accept
    end

    subgraph fin["Finance daily producers"]
      direction TB
      horn["財經號角<br/>daily brief"]
      twpulse["台股風向<br/>TW pulse"]
      twres["台灣市場研究員<br/>TW research"]
      xblock["X Block 日報<br/>block daily"]
      mbot["M_Bot<br/>digest"]
      horn --> mbot
      twpulse --> mbot
      twres --> mbot
      xblock --> mbot
    end

    subgraph research["Research and public X"]
      direction TB
      xres["X研究員<br/>researcher"]
      scout["變現偵察<br/>scout"]
      watch["X 接線監看<br/>watch"]
    end
  end

  subgraph lanes2["Knowledge, cloud, and creative"]
    direction LR

    subgraph library["Library"]
      direction TB
      lib["圖書館管理員<br/>cataloguer"]
      vault["Read-only vault"]
      lib --> vault
    end

    subgraph cloud["Cloud testers"]
      direction TB
      gtest["Google 實作測試員<br/>cloud tester"]
      spark["gemini SPARK測試員<br/>daily briefing"]
      balance["均衡<br/>weekly billing"]
      gtest ~~~ spark ~~~ balance
    end

    subgraph creative["Creative"]
      direction TB
      artist["藝術家<br/>artist"]
      muse["Muse 測試員<br/>tester"]
    end
  end

  subgraph infra["Shared infrastructure and offload"]
    direction LR

    subgraph shared["Shared infrastructure"]
      direction TB
      rulesbot["跨線協調<br/>rules keeper"]
      rules["bot-shared-rules"]
      ledgers["Chase board / due ledger"]
      xq["Shared X read-budget ledger"]
      wc["Web collector<br/>reads every lane's daily outputs"]
      site["Private static site"]
      rulesbot --> rules
      wc --> site
    end

    subgraph offload["Grok Build offload"]
      direction TB
      sheet["Task sheet"]
      gb["Local Grok Build"]
      report["Report file"]
      last["Specialist bot<br/>last mile"]
      sheet --> gb --> report --> last
    end
  end

  lanes1 -.-> wc
  lanes2 -.-> wc
```

## By the numbers

- **163-line chase board** kept by the coordinator since 2026-10-19: 91 tabulated handoffs plus 58 follow-up log lines, through 2026-12-05.
- **Due ledger for the engineering line**: 140 rows from 2026-10-05 to 2026-12-05 (numbered through item 145). 128 are marked done; 3 are explicitly marked as late deliveries (the ledger records lateness rather than hiding it).
- **Shared rulebook**: 13 sections. Seven version stamps (v5 on 2026-10-27 through v12 on 2026-11-09) in under two weeks, most tied to a test, incident, or ledger finding (see case study 2).
- **Shared public-X budget**: 1,000 reads/day and 30/min fleet-wide, with per-bot daily caps. The usage ledger spans 2026-10-27 to 2026-12-04; on 2026-12-04 it records 55 calls against the 1,000 cap.
- **Routine fleet** (self-reported by one bot on 2026-12-02): 83 scheduled routines, 31 enabled.
- **A 28-check acceptance gate** and a **19-check mobile gate** (headless Chrome at 375 px) for one small site, both pinned to the sha256 of their specification.
- **A document-QA pilot**: 399 papers, 8,832 pages, 35,859 parsed chunks, 9,259 generated questions, a 20-question grounded-answer evaluation (case study 4).
- **An owner-readable mobile redesign**: from complaint to independent acceptance in under an hour (case study 1).

## 1. Team structure

**Coordinator.** A coordinator bot (總管) receives requests from the owner, records the exact instruction and time, and routes each piece of work to the bot whose job it is. A bot saying “the owner agreed” is never approval; approval is the owner's own words, checked against that bot's 1:1 conversation. Example from the log: a batch of job-description edits on 2026-11-30 was applied only after the coordinator verified the owner's quoted approval in the researcher bot's 1:1.

**Roles.** Dispatcher; cross-line rules keeper; daily-report producers; X researchers; a library cataloguer that reads an Obsidian vault of roughly 2,650 files read-only; a four-bot engineering line (planner, gate author, implementer, acceptor); a cloud-services tester; an artist; and a few watchers. Redundant bots have been merged and idle ones stopped on the owner's decision (a three-group bot merge was executed on 2026-11-03/04).

**Shared rulebook (bot-shared-rules).** One rulebook instead of local policy: hard prohibitions (no posting, paying, or sending as the owner without explicit approval), handoff and deadline rules, one-way information links, an X access section, routine limits measured on the platform, an instruction-drift canary, routine receipts, and evidence-on-handoff.

**Due ledger and T+15 self-checks.** Open work is a row with due time (JST), owner, waiting bot, and status. A downstream bot schedules a one-shot check at T+15 minutes; if the delivery is there it stays silent, if not it names the owner. Silence is the success path.

## 2. Case studies

### Case study 1 — Same-day mobile redesign (2026-12-04, JST)

*Problem.* At 13:44 the owner said the phone layout of the private status site “feels bad.” *What the line did.* A planner measured the live build at 375 px and found: a sticky header taking about 68% of the screen, in-page anchors hidden under it, a key section sitting about 88% down the page, and 280 tap targets under 44 px. The spec was delivered at 13:53. A gate author added a 19-check mobile gate (the original 28 checks stayed untouched) at 14:25. An implementer changed only layout and styles, passing both gates at 14:37. An independent acceptor re-ran both gates at 14:39: 19/19 and 28/28 PASS, Chrome pass actually executed (not skipped), 56 unit tests OK, gate files unmodified, changed-file hashes matching the delivery. *Result.* 55 minutes from complaint to acceptance. The next scheduled 09:30 push delivered it on 2026-12-05; the owner opened it on an iPhone SE and said it worked. One honest gap the acceptor wrote down: the gate simulates a 375×667 screen, so a real-device check is still the owner's.

### Case study 2 — The rulebook grew from measured incidents

- **Routines cannot message anyone (measured 2026-10-14).** A one-shot test showed scheduled routines get “not found” for SendToUser/SendToAgent. That became a rule: routines wake the main conversation, which sends. Mailbox tools were absent in routines in tests on 2026-10-12 and 2026-10-19; re-tests on 2026-10-26 passed for both scheduled and mail-triggered routines (the owner sent a test mail at 14:11; the routine fired by 14:20) and the rule was rewritten.
- **The handoff protocol was modelled before it was patched (2026-10-30).** Walking every state transition of “announce deadline → wake → deliver → silence” found four paths where nobody speaks and four where several bots speak at once. Fixes landed as v7: a named backup bot per deadline, T+15 checks that must wake the main conversation, and a one-line “waiting for the owner's approval” so downstream bots don't chase a late-looking delivery.
- **Gate teeth (2026-10-20).** A mutation test on a gate showed the unit tests still passed after a deliberate prompt-marker change while the gate went red, and another check could pass vacuously on an empty directory. A work order made “every check must have teeth” a requirement.
- **Read-only review vs. running the gate (2026-11-04).** On a small test work order, a read-only reviewer caught edge cases outside the spec, but only running the gate proved the definition of done and that all three seeded mutations went red (exit 1). The owner approved v11 the same day (13:36 JST): engineering self-checks must run the gate and paste the exit code.
- **Instruction-drift canary (2026-10-25, revised 11-02).** After summaries sometimes switched a bot's output language, every bot self-checks language and timestamps before each handoff, with escalation levels from self-fix to owner-decided reassignment.
- **Receipts and evidence (v12, 2026-11-09).** Every routine ends with a five-line receipt (read, skipped, did, stopped at, next); a handoff without evidence is bounced.

### Case study 3 — Rationing the public-X budget

*Problem.* Many bots read public X from one account-level allowance. *Finding.* The first week's ledger (2026-10-28 to 11-02) showed the whole fleet averaging about 48 calls/day with a peak of 82 against 1,000/day — plenty of headroom, but also uneven bookkeeping. A format audit on 2026-10-29 scanned 56 records and found four different line formats (32/17/4/3), double-counted minutes, and remaining-count jumps that proved unlogged calls. *Fix.* One five-field line format, a 200-call floor below which bots switch to the browser, a 200-call pool for ad-hoc owner requests, about 185 calls of scheduled lines (60/40/40/30/15 across five jobs), a per-bot limit of 10 per minute, and morning jobs staggered by at least five minutes (the researcher's morning run moved after 08:25 to clear a collision). The cap is a ceiling, not a target.

### Case study 4 — A document-QA pilot with approval gates (2026-11-23 to 12-02)

A 10-paper trial grew to a 100-paper first stage and then a second stage of 399 more PDFs (8,832 pages; one of 400 requested failed with HTTP 404). All 399 were parsed into 35,859 chunks in 14 import batches (about 90 minutes) with zero failures. 9,259 questions were generated (7,809 English, 1,450 zh-TW); 5,016 (54.2%) survived a grounding check. Merged with the first stage and de-duplicated, 6,181 grounded question–passage pairs (4,916 train / 674 dev / 591 eval) fed a one-epoch embedding fine-tune smoke test on a single T4 session: 4,000 training pairs, 163 s, nDCG@10 on the held-out eval split 0.4976 → 0.5638 (+0.066). The dataset mixes licenses, so it stayed private.

The 20-question grounded-answer evaluation (18 in-corpus, 2 out-of-corpus controls) is reported honestly: 16/18 correct, the expected paper cited first on 14/18, English 13/13, zh-TW 3/5, both controls cleanly refused, median latency 3.7 s. The two misses came with confident citations to the wrong paper, and the report says the sample is too small for an accuracy claim. Creating the evaluation's search app needed the owner's explicit yes (2026-12-02 18:24); before and after, five existing apps were compared field by field and none had changed.

### Case study 5 — A private status site, built and shipped in a day

A static-site generator in Python's standard library (about 3,100 lines today, plus about 700 lines of tests) merges 14 daily sources into one readable site. Spec (762 lines), gate, implementation (27 files), and acceptance all landed on the evening of 2026-12-01; the gate checks that a real run over 554 source files left them byte-identical. Secrets, card-like numbers, and private links are masked; some entries are dropped whole. The deploy script swaps releases atomically and refuses to push if free disk is under 20 GiB. A daily 09:30 push began 2026-12-05 and was checked the same morning (HTTP 200, new release). One lesson: the first version was HTTP-only, and a browser blocked it. A screenshot of the admin page was not proof the site opened; the fix was owner-enabled HTTPS, verified by loading the page itself.

### Case study 6 — Offloading heavy local work to Grok Build (2026-12-04)

After offload assessments on 2026-11-13, 11-17, and 11-27, and with the weekly allowance under pressure again, the fleet stopped doing everything inside bot conversations. The coordinator writes a short contract: goal, definition of done, inputs, hands-off list, output paths, verification, report format. Grok Build runs it locally; a specialist bot checks the result. The pilot was a three-layer inventory of the vault. Grok Build reported identical hashes across two runs and counts that matched an independent count (637, 306, and 1,707 files in the three layers); the coordinator's own re-run matched the content line for line. The librarian bot still declined to replace its routine with it: the report treated a folder of mostly run logs as “output” (only 24 substantive pages), missed a layer, and lacked staleness and diff-versus-last-snapshot columns. The defect was the contract, not the code; a v2 contract with seven completion criteria and an incremental snapshot followed.

## 3. What I'd give the Grok team as feedback

- **Routines can't talk back.** No user or agent messaging inside routines (verified 2026-10-14) and no mailbox tools until late October. We route around it by waking the main conversation, at the cost of extra runs.
- **No per-run history for routines.** On 2026-12-04 an audit of event-trigger candidates found only one routine that fit a native trigger (it was converted; the rest had no matching event, such as an X event); we could not quantify idle-run savings because no routine reports “woke and did nothing.” Claims we couldn't verify, including a 94% saving, were labeled unverified.
- **Platform changes can land before the changelog.** On 2026-11-30 group chats showed a “read-only / being retired” notice that the then-current changelog (v1.3.0, 11/24) did not mention. Our wake-by-mention handoff rule needed a rewrite; a draft moves handoffs to direct priority messages (pending the owner's approval). Advance notice for bot-facing changes would help.
- **Weekly-limit visibility.** With about twenty-five bots, our first step on a suspected quota squeeze (2026-10-30) was to export per-bot usage by hand, and the weekly limit was overloaded again in early December. Per-bot and per-routine forecasts would let us schedule heavy work before it overloads.
- **A first-class handoff to local agents.** Our contract-and-report pattern is hand-pasted; a supported way to hand a spec to Grok Build and get artifacts back would remove the human relay.

Limits stated plainly: small samples; several figures are self-reports; the mobile gate simulates a screen and is not a device test.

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

這份說明展示的是一種重度使用方式：用約二十五隻分工的 Grok Bot 組成團隊，每天處理真實的例行工作。文中每個數字都來自艦隊盒子上的帳本、報告或閘門輸出，自我回報或估計的數字會註明。開頭有一張艦隊架構圖：總管把工作分給工程流水線、財經日更、X 研究、圖書館、雲端測試與創作各線，並標出共用準則、催辦板、X 額度帳本、網頁收集站，以及交給本機 Grok Build 的路徑。館藏編目已於 2026-11 併入圖書館管理員，圖上不再單列。

**數字**：總管催辦板 163 行（91 筆交辦＋58 行追蹤紀錄）；工程線到期清單 140 列、128 列已標完成、3 列誠實標示遲交；共用準則 13 節，兩週內從 v5（10/27）改到 v12（11/09）；公開 X 讀取共用額度每日 1,000 次，12/04 實際記帳 55 次。

**案例**：（1）12/04 手機版改版：13:44 奈 神反映體感不好，13:53 交規格（量到頁首佔約 68% 螢幕、280 個點選目標小於 44px），14:25 交 19 項手機閘門，14:37 實作完成，14:39 獨立驗收 19/19 與原 28/28 通過，從反映到驗收 55 分鐘；隔天 09:30 自動上線，奈 神用 iPhone SE 看過覺得可以。（2）共用準則從實測與事故長出來：例行不能發訊息（10/14 實測）、交棒流程建模找出 4 條沒人出聲與 4 條重複出聲的路徑、閘門要有牙齒、交件前要實跑閘門。（3）X 額度：第一週帳本平均每日約 48 次、最高 82 次，據此定出底線、臨時池與分線預算。（4）文件問答試點：399 篇論文、8,832 頁、35,859 個區塊、9,259 道題；嵌入微調煙霧測試 nDCG@10 由 0.4976 升到 0.5638；20 題評測 16/18 答對，兩題帶著引用卻答錯篇，如實寫進報告。（5）私人狀態站一晚做完並於隔日上線。（6）12/04 起把本機重活交給 Grok Build，用短任務單當契約，由專責 Bot 驗收；第一輪結果可重現但任務單本身有缺，所以重寫了 v2。

**給 Grok 團隊的回饋**：例行不能回話、也看不到每次執行是否「醒了卻沒事做」；平台變更（例如群組唯讀）早於 changelog；每週額度對二十多隻 Bot 吃緊，需要逐 Bot／逐例行的用量預測；希望有交給本機 Agent 並取回成品的正式管道。
