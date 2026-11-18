# 当前交付：嵌入式论文工作台

源码提交：`08cb7c85e1b9023cda3cece5fec1732c7e9d1deb`。

下载[当前源码ZIP](embedded-thesis-workbench-08cb7c85e1b9.zip)，解压进入 `workbench/`。包含87个当前源码文件及生成清单，SHA256见[当前校验文件](SHA256SUMS-08cb7c85e1b9.txt)。阶段修改见[CHANGELOG.md](CHANGELOG.md)。旧源码包保留作历史交付，不是当前版本。

本阶段补做已填充合成工作区的非破坏记录迁移与实际续写，保留证据编号、人工决定、已解决审查及原正文边界。模型评读和结构校验不能证明真实项目验收；没有新增通用自动迁移器。源码快照不含完整本地Git历史；先前环境回退造成的旧历史缺口未恢复。不含私人论文原稿、私人评读摘要或第三方论文全文。

---

# 嵌入式论文工作台

当前工作台包含一个入口、九项研究与写作能力及标准库辅助工具。它帮助从项目形成研究问题、证据计划和论文表达，不替代真实研究、作者判断或学位评审。

- 使用与安装（包内 `START_HERE.md`）
- 技能入口（包内 `skills/embedded-thesis-workbench/SKILL.md`）
- 当前实现与边界（包内 `IMPLEMENTATION.md`）
- 唯一迭代日志及历史恢复（包内 `CHANGELOG.md`）
- 优秀论文性质方案（包内 `docs/thesis-quality.md`）
- 技能体系最终设计（包内 `docs/skill-architecture.md`）
- 阶段一结果（包内 `PHASE1_RESULT.md`） / 阶段二结果（包内 `PHASE2_RESULT.md`）

## 怎么使用

### 1. 下载并找到技能目录

浏览器交付使用源码ZIP快照。请在仓库根目录README与校验文件中确认最新包名，下载该ZIP并解压，进入 `workbench/`。其中 `skills/embedded-thesis-workbench/` 是完整技能目录，含 `SKILL.md`、`references/`、`scripts/`、`assets/` 和 `agents/`。不要只复制SKILL.md，也不要把九个参考模块分别安装成九个Skill。

源码ZIP中的RELEASE_MANIFEST.json记录准确源提交；ZIP不含Git历史，若另附Git bundle，可从该文件恢复提交和旧版本。旧包不会自动更新。仅阅读技能文件与写作参考不需要运行Python；使用内置脚本需要Python 3.10+及POSIX环境，完整测试也按该环境验证。

### 2. 安装到实际项目（Codex CLI / IDE）

将下面两个绝对路径换成你解压后的技能目录、实际打开的项目目录。目标已存在时命令会停止，避免覆盖旧版本：

```sh
(
  set -eu
  source="/解压位置/workbench/skills/embedded-thesis-workbench"
  project="/你的项目目录"
  test -f "$source/SKILL.md"
  test -d "$project"
  target="$project/.agents/skills/embedded-thesis-workbench"
  if [ -e "$target" ] || [ -L "$target" ]; then
    printf '%s\n' "目标已存在，请先比较版本：$target" >&2
    exit 1
  fi
  mkdir -p "$project/.agents/skills"
  cp -R "$source" "$target"
)
```

在该项目的Codex对话中输入 `/skills` 或 `$` 找到“嵌入式论文工作台”，再使用 `$embedded-thesis-workbench`。这是对话中的技能引用，不是终端命令。目录约定和官方来源见详细使用说明（包内 `START_HERE.md`）；文件复制成功不等于当前宿主已发现并调用，本项目尚未完成原生自动调用端到端验收。

不安装时也可直接要求助手读取完整目录中的SKILL.md，再按本次任务读取必要参考文件。这是显式读取文件，不是自动发现或账户云同步；ChatGPT网页和手机不能直接照搬CLI目录约定。

### 3. 给一个具体任务

**从工程得到论文方案：**

> $embedded-thesis-workbench 请只读本项目README和我指定的相关源码，先区分现成功能、可支持的认识和待验证问题。提出可推进的研究候选、近邻比较方向和实验计划，给出章节分工及方法章正文初稿。设备和实验数据未知时保留未知，不编造结果，不运行工程或上传。

最少给项目README或工程说明即可起步；有具体研究目标、可用设备或学校要求时一起提供，不必先填完整表单。

**对已有段落改稿：**

> $embedded-thesis-workbench 请依据我附的原段落和相关证据，修订这一段的表达与逻辑，保留数值、术语、条件和未完成状态。交实际改稿及简短差异；没有证据的主张在稿外指出，不扩写成已取得结果，不修改其他章节。

要做严格保义润色、结构评审或允许撤回错误论断，请在请求中写明范围。评审与改写可分开进行，评审通过不代表学位或创新性认证。

### 4. 检查本地工具

以下命令在解压后的 `workbench/` 或本地源码根目录运行：

```sh
python -m unittest discover -s tests -v
python skills/embedded-thesis-workbench/scripts/thesis_tools.py calculate skills/embedded-thesis-workbench/assets/calculation-spec.example.json
python skills/embedded-thesis-workbench/scripts/validate_record.py skills/embedded-thesis-workbench/assets/research-record.example.json
```

当前基线共101项自动测试。它们检查工具和固定样例，不证明论文优秀、材料真实或自动写作服务可用。只复制技能目录时没有tests，使用两个示例命令验证工具即可。

## 可阅读的当前示例

- 公开littlefs工程的研究设计短章（包内 `docs/examples/public-research-chapter.md`）
- 正文之外的研究启动与章节安排（包内 `docs/examples/research-writing-handoff.md`）
- 采集与DMA合成案例的方法及讨论预案（包内 `docs/examples/acquisition-design.md`）
- 从未运行采集工程到可预测交付研究的全章方案（包内 `docs/examples/predictable-delivery-plan.md`）
- 温漂补偿结果反向时的全篇论证与最小补证（包内 `docs/examples/calibration-contradiction-plan.md`）
- 自拟评分、缺失证据与学校标准的分离评审（包内 `docs/examples/scoring-evidence-review.md`）
- 早期Markdown草稿的具体图表规划与版式评分边界（包内 `docs/examples/markdown-review-plan.md`）
- 接入已有论文工作区后仅续写指定小节（包内 `docs/examples/existing-workspace-continuation.md`）
- 设计章节的去模板化表达与保义修订（包内 `docs/examples/natural-expression-design.md`）
- 已确认但未实现设计的条件性论证与简短交接（包内 `docs/examples/unimplemented-design-contract.md`）
- 内容错位与详略失衡整节的结构实改（包内 `docs/examples/section-structure-revision.md`）

- 已填充工作区的非破坏迁移与实际续写（包内 `docs/examples/non-destructive-migration.md`）

这些是当前保留的写作示例，不是实验结果；已有 Git 对象中的旧稿和评语可从历史读取，不另设版本文件。部分原始对象在环境回退后缺失，不能保证所有旧稿可恢复。

## 版本与边界

工作树只保留当前文件；后续改动用本地 Git 追溯，不为每个版本新增日志目录。2026 年 11 月 16 日环境回退后，部分较新提交与备份尚未找回；当前源码已从交付快照恢复，但这不恢复丢失的中间稿、评语或完整历史。可恢复范围及原操作记录见 迭代日志（包内 `CHANGELOG.md#历史恢复原操作记录当前存在对象缺失`）。`tests/fixtures` 中保留自动测试真正依赖的固定合成输入和期望输出，不是迭代日志。

历史远端交付是无 `.git` 的源码ZIP，不能代替Git历史。源码包是否已上传、最新包名和Git历史备份位置，以仓库根目录交付说明及校验文件为准；不要把本地提交或打包成功当成上传成功。真实项目/设备实验、原生宿主自动发现与调用、作者或导师验收仍未完成。

## 本项目阶段性备份

2026年11月18日，项目所有者要求每次阶段性迭代都上传至原私有仓库 `chenhaichao1231/embedded-thesis-skills`，避免仅留云端本地。每个可交付阶段先验证、检查发布范围并本地提交，再上传当前源码及校验清单；以远端可读内容回验后才报告上传完成。保留远端已有内容，不覆盖用户的新改动，不上传私人论文、私人评读摘要或无关文件。旧完整Git历史不在源码快照的分享范围内；若上传失败，明确报告阻碍，不能把本地打包当作完成。

此要求仅适用于本项目，不授予技能运行时上传作者工程或论文的权限。
