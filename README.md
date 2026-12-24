# Course Review · 课程复习助教

把老师的 PPT、PDF 或复习提纲放进课程文件夹，用 Codex 分章复习。每次从课程地图开始，学完一章再答疑、做题、订正。下次打开同一目录，可以从保存的进度继续。

## 安装

已安装 Git 的用户可在终端运行以下命令。若设置了自定义 CODEX_HOME，请将安装位置改为该目录下的 skills/course-review。

**Windows PowerShell**

```powershell
git clone https://github.com/yichen1025/course-review.git "$HOME/.codex/skills/course-review"
```

**macOS / Linux**

```bash
git clone https://github.com/yichen1025/course-review.git ~/.codex/skills/course-review
```

也可用 GitHub 的 **Code → Download ZIP**，解压后把包含 SKILL.md 的文件夹改名为 course-review，放进上述 skills 目录。重启 Codex 后使用。通过 Git 安装的用户可在安装目录运行 `git pull --ff-only` 更新。

## 开始复习

在 Codex 打开自己的课程文件夹，输入以下示例，按需替换科目与时间。

```text
$course-review 请根据老师的复习课件带我复习操作系统。
我还有 3 天，每天 4 小时。请先展示完整课程地图，标出课件页码，
然后开始第一讲。重点练习进程调度和内存管理的计算题。
```

| 学习阶段 | 可以这样说 |
| --- | --- |
| 卡在某一步 | 为什么这里要除以进程数？换一组数字演示，再让我自己算。 |
| 结束答疑 | 提问结束，请生成本章综合卷、知识点填空和标准答案。 |
| 做完试卷 | 我第 3 题猜对、第 8 题做错。请讲解并把解析补回原答案。 |
| 继续复习 | $course-review 读取复习进度，先复测昨天的错题。 |
| 考前冲刺 | 根据计算库出一套中上难度专项卷，另附完整推导。 |

## 学习资料

- 默认每讲约 60 分钟，可按考试时间调整。课程地图用箭头标出当前模块。
- 章末试卷覆盖全章重点和个人疑问。单选逐项解释，计算题说明原理、列式、代入、中间过程和验算。试卷和解析不逐题标分。
- 课程进度、计算库和错题记录保存在各自的课程目录。请将个人课件与作答记录放在仓库之外，避免误提交。
- 读取课件、生成 Word 和保存文件需要运行环境具备相应能力和权限。请核对扫描件中的公式、教师要求和答案。

[查看完整复习流程与进度模板](references/guide.md) · [查看 Skill 指令](SKILL.md)
