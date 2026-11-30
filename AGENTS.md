# 给 agent 的说明

这个仓库是 humanizer-zh 规则的**源**。工作区技能库里那份（id `47c2c0bf-0567-492c-8a5b-9d36be69b87f`）是仓库的一份快照，改了仓库它不会自动生效。

## 仓库布局

- `skills/humanizer-zh/SKILL.md`：规则正文。根目录没有 SKILL.md，这是有意的，任何 skill import 都必须指到 `tree/main/skills/humanizer-zh`，不要指仓库根。
- `CASES.md`：判例库。已经定下来的判断写在里面，收一条判例的标准也在里面。
- `CHANGELOG.md`：版本记录，顶部有版本号规则。三处版本号（`metadata.version`、`package.json`、这份文件）靠它对齐。
- `README.md`：给使用方看的安装与改法说明。
- `tools/check_skill.py`：发布前校验，只依赖标准库。
- `.github/workflows/check.yml`：同一套校验，PR 上跑，Python 3.12 和 3.13。

## 发布动作

改完仓库要按顺序走完这五步，少一步工作区里就是旧规则。

1. 改 `skills/humanizer-zh/SKILL.md`，同时改三处版本号：SKILL.md frontmatter 里的 `metadata.version`、`package.json` 的 `version`、`CHANGELOG.md` 最上面那条 `## [x.y.z]`。三处不一致校验直接失败。

2. 跑校验：

   ```bash
   npm run check
   ```

3. 合并进 main，打 tag，推 tag：

   ```bash
   git tag -a v0.1.3 -m "v0.1.3: 一句话说明这次改了什么"
   git push origin main --follow-tags
   ```

4. 刷新工作区技能。id 是固定的，不要重新 import，重新 import 会换 id，绑定会掉：

   ```bash
   multica skill refresh 47c2c0bf-0567-492c-8a5b-9d36be69b87f
   ```

5. 确认四个 agent 还绑着这个技能：

   ```bash
   for id in 06fad453-726c-4c8d-915e-7ebbb7d48831 \
             adb6daf3-3b9c-4a59-9bbf-334470e4676d \
             4169701d-fd87-49d0-a465-28a356fff29c \
             4b25a06f-97e5-491a-9d42-674f8b3e95ef; do
     multica agent skills list "$id" --output json \
       | grep -q 47c2c0bf-0567-492c-8a5b-9d36be69b87f \
       && echo "ok   $id" || echo "MISS $id"
   done
   ```

   这四个依次是 Mika、周报agent、知乎agent、规则红队。出现 `MISS` 就停下，把那行 id 对应的 agent 名字记进 issue，别自己 `skills set` 覆盖，覆盖会把该 agent 的其它技能一起清掉。

发布完在 issue 里记一句：新版本号、改了哪些条目、红队结论在哪条评论。

## 不许做的事

- **不要把工作区技能库当源改。** 技能库里的文件是快照，下一次 `skill refresh` 就覆盖回去。要改就改仓库。
- **不要动例外条款。** §8 的作者样例优先、引文与专有名词不动、2022-11-30 之前的文本不算，这三条比规则本身更容易被顺手删。改例外要单独过一次对抗测试，并且单独发一个版本。
- **不要顺手统一强度标注。** "见到一次就改"和"弱信号"是分好的级，不是笔误。
- **不要重排 §1–§26 的编号。** 编号是外部引用的锚点，判例和历史评论都指向它。真要增删，在 CHANGELOG 当次条目里写清旧编号映射。
- **不要改元数据格式。** frontmatter 的结构不动，`tools/check_skill.py` 按现在的结构解析。可以改的值有四个：`license`、`metadata.version`、`metadata.upstream`，以及 `description` 里那句「译文对应 humanizer 3.1.0」。上游升版时这四个一起改，`upstream` 不校验，漏改不会被拦下来，所以靠人；同时在 CHANGELOG 当次条目里记对应关系。
- **不要跳过草稿和对抗测试直接改正文。** 规则改动走「待做 → 对抗测试 → 定稿发布」，草案和红队结论留在 issue 里，事后能翻。
- **不要把判例写进工作区文档。** 这个部署 Docs 没开（`docs_disabled`），写了也存不住；判例一律进 `CASES.md`。

## 写东西的时候

这份仓库自己的规则适用于它的文档。写 README、CHANGELOG、issue 评论时按 `skills/humanizer-zh/SKILL.md` 来：不用破折号当连接词，不写"不是……而是……"式对照，不用单个短句收尾，条目编号照原文引用。
