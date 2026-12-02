# TMskills

`TMskills` 是一个面向旅游与酒店管理研究的、来源可核查的 Codex 审稿辅助 Skill。它从 *Tourism Management* 公开网络研讨会中编辑与资深学者关于引言、研究问题和理论贡献的讨论里蒸馏审稿判断，用于辅助审查旅游管理类论文与手稿的引言、文献综述和研究贡献论证。

它重点检查：

- 引言是否提出了重要、非显然且值得回答的研究问题；
- 文献综述是否形成清晰的学术对话，而不是简单罗列文献；
- 所谓“研究空白”是否说明了尚未解决的理论张力、机制或边界条件；
- 旅游情境、文化背景或新技术是否真正改变既有解释；
- 研究发现、知识贡献和理论贡献是否被准确区分；
- 贡献主张是否与研究设计、证据和结论相匹配；
- 引言、文献综述、讨论与结论是否保持同一条核心论证线索。

The skill combines guidance from a public *Tourism Management* webinar with published case analyses to audit the introductions, literature reviews, and contribution arguments of tourism and hospitality manuscripts.

该方法来自用户提供的 2026 年 10 月网络研讨会录屏，并与[公开会议回顾](https://mp.weixin.qq.com/s/qz7x-5TDqkohwK_oSN7dJg)交叉核对；会议回顾还提供了[公开录播](https://www.bilibili.com/video/BV1d8p56tENQ/)。这些内容属于编辑与学者的公开写作和审稿建议，不是 *Tourism Management* 的正式投稿规则，也不能保证论文被送审或录用。

Skill 也拆解了六篇 *Tourism Management* 高被引论文，涵盖遗产旅游、体验共创、跨平台评论、出游决策、AR/VR 与聊天机器人。每个案例说明作者如何从既有文献提出问题、用研究设计回答问题，再按实际结果界定贡献。案例按研究问题和设计选用，可直接用来检查自己的引言和综述。[六篇论文的结构拆解与 DOI](skills/tourism-intro-contribution/references/published-tm-cases.md)

后续资料补充了三项审查。11 月主编答疑用于检查理论贡献、实践影响陈述和相互冲突的审稿意见。第八期作者分享及其论文用于检查遗产感知、评论量代理指标和实际到访的证据边界。第 119 卷提供近期选文索引，并以混合方法整合和遗产旅游量表为例说明方法如何支撑贡献。[主编答疑审查要点](skills/tourism-intro-contribution/references/tm-editor-notes.md) · [近期论文与选文索引](skills/tourism-intro-contribution/references/published-tm-cases.md#recent-publications)

## Included skill

- `skills/tourism-intro-contribution/`
  - 审查研究问题的重要性、文献对话、研究空白与贡献可信度；
  - 检查引言和文献综述之间的逻辑衔接；
  - 区分新颖性、研究情境、研究发现、知识贡献和理论贡献；
  - 在修改前建立“主张—证据”对应表；
  - 不虚构发现、文献、机制、因果性或可推广性；
  - 可与文献检索、论文起草、语言润色和独立审稿 Skill 协同使用。

## Install locally

Copy `skills/tourism-intro-contribution` into the user's Codex skills directory, then restart or refresh Codex skill discovery. Keep the folder name unchanged so `$tourism-intro-contribution` remains stable.

## Typical use

```text
Use $tourism-intro-contribution to diagnose this introduction before rewriting it.
Build a claim-to-evidence map, identify the weakest gap and contribution claim,
then revise only what my study design and findings can support.
```

For an end-to-end paper workflow, use this skill first for argument architecture, then a literature/citation workflow, an academic drafting workflow, language polishing, and finally an independent reviewer pass. The integration contract is in `references/integration-contract.md`.

## Validation

The skill itself has no Python runtime dependency. The optional ingestion-tool tests require an existing Python environment with NumPy and OpenCV; the Skill Creator validator additionally requires PyYAML. The repository does not auto-install or auto-download these packages or a Whisper model.

From the repository root:

```bash
python3 tests/test_tools.py -v
python3 tools/release_guard.py .
python3 /path/to/skill-creator/scripts/quick_validate.py \
  skills/tourism-intro-contribution
```

The release guard rejects private media, transcripts, unpublished-paper filenames, absolute home paths, and an unverified source register.

## Privacy and copyright boundary

The public repository must not include the recording, proxy video, audio, full transcript, OCR corpus, slide images, participant identities, unpublished manuscripts, or local paths. Those materials belong only in ignored `private-source/` and `work/` directories.

The distributable skill contains independently phrased workflow rules, newly written examples, compact provenance information, and evaluation cases. Raw-source reuse permission has not been established.

## Runtime versus ingestion tools

The skill itself is Markdown and needs no media dependencies at use time. The optional source-ingestion tools support macOS media conversion, macOS Vision OCR, OpenCV frame extraction, and an isolated OpenAI Whisper runtime. See `SOURCE_INTAKE.md` for the private ingestion pipeline.

## License

The distributable repository files are released under the [MIT License](LICENSE). Ignored private recordings, transcripts, manuscript materials, and working artifacts are not part of the repository or this license grant.
