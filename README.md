# Trefethen-academic-writing

A Codex skill for editing mathematical manuscripts, with an emphasis on numerical analysis and scientific computing. It helps readers see why a construction is needed, how a proof works, and which conclusions the experiments support.

用于数学论文的只读审阅、局部润色、全文重构与投稿前终审。正文沿用原稿语言，给作者的建议默认使用中文。可直接指定其他语言。

[中文使用说明](使用说明.md) · [Skill instructions](SKILL.md) · [Mathematical fidelity checklist](references/fidelity.md) · [Evaluation report](evals/evaluation_results.md)

## What changes in a proof?

Suppose a proof introduces a projection coefficient without explaining the choice. An edit can make the coefficient a consequence of the geometry.

**Before**

> Let $u,v\in\mathbb{R}^n$ with $v\ne 0$. Set $t=(u^Tv)/(v^Tv)$. Then $u-tv$ is orthogonal to $v$.

**After**

> Let $u,v\in\mathbb{R}^n$ with $v\ne 0$. To remove the component of $u$ along $v$, choose $t$ so that $(u-tv)^Tv=0$. Solving for $t$ gives $t=(u^Tv)/(v^Tv)$.

The condition $v\ne 0$ makes the division valid. If the preceding sentence already states the orthogonality requirement, the shorter version may be enough.

## Install · 安装

With Git and Codex available, run the following in a terminal. If another copy is already installed, check its location before proceeding.

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/jinjianghu19823-wq/trefethen-academic-writing.git "$HOME/.agents/skills/trefethen-academic-writing"
```

Alternatively, [download the ZIP](https://github.com/jinjianghu19823-wq/trefethen-academic-writing/archive/refs/heads/main.zip). Unpack it and rename the extracted folder to `trefethen-academic-writing`. Put it in `~/.agents/skills/` so that `SKILL.md` sits directly inside the skill folder. Start a new Codex session and type `$trefethen-academic-writing`.

也可以下载 ZIP，解压后去掉目录名末尾的 `-main`，将整个文件夹放入 `~/.agents/skills/`。打开新的 Codex 会话，输入 `$trefethen-academic-writing` 并附上原稿。已有同名技能时，请先核对版本，避免覆盖本地修改。

## Try it · 使用示例

| Mode | Example request |
|---|---|
| Review | `$trefethen-academic-writing Review 只读审阅引言。读者在哪一步会看不出构造的动机？请指出位置和原因。` |
| Polish | `$trefethen-academic-writing Polish this proof. Preserve the hypotheses, quantifiers, LaTeX labels and notation. Explain your edits in English.` |
| Rewrite | `$trefethen-academic-writing Rewrite 重构这篇稿件，给出新旧章节对照。保留失败算例，并区分已证结论与实验观察。` |
| Final audit | `$trefethen-academic-writing Final audit Check the manuscript against its supplement. Report discrepancies and unverified items in English. Do not modify files.` |

The skill defaults to a chat response. Authorize file changes explicitly. The instructions and reference notes are self-contained. Compiling LaTeX or examining a PDF requires suitable local tools. Authors remain responsible for proofs, data, attribution and submission decisions.

## Explore the material · 阅读与复测

- [Manuscript structure](references/structure.md), [proofs](references/proofs.md), [algorithms](references/algorithms.md), [experiments](references/experiments.md), [figures](references/figures.md) and [scientific English](references/english.md).
- Sixteen original teaching examples covering [exposition](examples/exposition.md), [proofs](examples/proofs.md) and [numerics](examples/numerics.md). The numerical examples use fictional data.
- For a fresh evaluation, give a new session one [test case](evals/test_cases.md) without showing it the [rubric](evals/expected_behavior.md) or [previous responses](evals/responses.md). The report documents Codex trials, including a failed first attempt and retests. These trials do not establish a general success rate.

## Sources and scope · 来源与边界

The [reading notes](references/papers.md) compare three coauthored papers by Gopal and Trefethen, Brubeck, Nakatsukasa and Trefethen, and Brubeck and Trefethen. They identify editorial decisions in each paper and discuss when those decisions transfer to other mathematical work. The repository contains original commentary and teaching examples. It includes no source PDFs or private manuscripts.

This independent project has no affiliation with or endorsement from the authors, SIAM or OpenAI. The aim is to preserve the manuscript author's own voice.
