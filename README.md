# ai-infra-digest

A daily digest of new releases from the projects that run LLM inference and
training on GPUs: vLLM, llama.cpp, ROCm, PyTorch, SGLang, Transformers and
TensorRT-LLM.

**Everything in `digests/` is generated automatically by an agent and an LLM.**
No human writes or edits the daily files. Commits titled
`chore(bot): daily digest YYYY-MM-DD` come from that agent. Bullets can still be
wrong or miss something important, so treat them as pointers and read the
linked release notes before acting on anything.

## How it works

```
VPS (systemd timer, 07:00 WIB)
  -> GitHub REST API: releases published in the last 24 hours
       vllm-project/vllm, ggml-org/llama.cpp, ROCm/ROCm, pytorch/pytorch,
       sgl-project/sglang, huggingface/transformers, NVIDIA/TensorRT-LLM
  -> 9Router (self-hosted OpenAI-compatible LLM router on the same VPS)
  -> LLM (Gemini first, DeepSeek then GPT as fallbacks): 3-5 bullets per release
     from the release notes only
  -> digests/YYYY/MM/YYYY-MM-DD.md + index below
  -> git commit + push to this repo (deploy key scoped to this repo)
```

Rules the agent follows:

- It summarizes only text that appears in the release notes. Each bullet is
  checked before it is written: any version number or `#PR` reference that is
  not in the notes gets the bullet dropped.
- Every release links to its source.
- Repos that ship many builds a day (llama.cpp) are grouped into one entry
  with a link to each build.
- A day with no new releases gets no commit and no placeholder file.
- If a model fails (quota, 5xx, empty reply), the next one in the chain is tried.
- If every model is unavailable, that day is skipped instead of being published
  without summaries.
- A file named `YYYY-MM-DD.md` covers releases published in the 24 hours
  before 07:00 WIB (UTC+7) on that date, so a release from the evening before
  shows up under the next day.

## Following along

GitHub publishes an Atom feed of this repo's commits, so a feed reader picks
up  each new digest:

```
https://github.com/Fqih/ai-infra-digest/commits/main.atom
```

## Reporting a wrong bullet

If a bullet misstates a release, open an issue with the digest date and the
release link. The fix goes into that day's file by hand, and the commit says
which bullet changed.

## Tracked projects

| Project | Releases page |
|---|---|
| vLLM | https://github.com/vllm-project/vllm/releases |
| llama.cpp | https://github.com/ggml-org/llama.cpp/releases |
| ROCm | https://github.com/ROCm/ROCm/releases |
| PyTorch | https://github.com/pytorch/pytorch/releases |
| SGLang | https://github.com/sgl-project/sglang/releases |
| Transformers | https://github.com/huggingface/transformers/releases |
| TensorRT-LLM | https://github.com/NVIDIA/TensorRT-LLM/releases |

## Folder layout

Each digest lives at `digests/YYYY/MM/YYYY-MM-DD.md`, one folder per year and
one per month, so a month of digests can be browsed from its folder, for
example `digests/2026/12/`.

## Reading a digest file

Each file starts with a title and one line stating the window it covers. Then
there is one `##` section per project, titled `owner/repo: N releases`, with
the version range when several builds are grouped and `(pre-release)` when
they are pre-releases. Most bullets start with a label such as `Feature:`,
`Fix:`, `Perf:` or `Breaking:`. A `Source:` line under the bullets links every
release the section covers.

## Gaps in the index

A date missing from the index below means no file was written that day:
either none of the tracked projects published a release in that window, or
every model was unavailable and the day was skipped.

## Searching past digests

With a local clone, `git grep` searches every digest at once:

```
git grep -n -i "flash attention" -- digests/
```

Without a clone, GitHub code search works on this repo, for example
`repo:Fqih/ai-infra-digest path:digests Breaking`.

## Bot commits and manual commits

The agent's commits are always titled `chore(bot): daily digest YYYY-MM-DD`.
Changes made by hand (docs, corrections) use other prefixes such as `docs:`
or `fix:`. To list only the manual changes:

```
git log --oneline --invert-grep --grep='^chore(bot)'
```

## Cloning only the latest digests

The history grows by one commit per day. When only the current files are
needed, a shallow clone skips the history:

```
git clone --depth 1 https://github.com/Fqih/ai-infra-digest.git
```

## Index

<!-- index:start -->
- [2027-01-02](digests/2027/01/2027-01-02.md)
- [2027-01-01](digests/2027/01/2027-01-01.md)
- [2026-12-31](digests/2026/12/2026-12-31.md)
- [2026-12-30](digests/2026/12/2026-12-30.md)
- [2026-12-29](digests/2026/12/2026-12-29.md)
- [2026-12-28](digests/2026/12/2026-12-28.md)
- [2026-12-27](digests/2026/12/2026-12-27.md)
- [2026-12-26](digests/2026/12/2026-12-26.md)
- [2026-12-25](digests/2026/12/2026-12-25.md)
- [2026-12-24](digests/2026/12/2026-12-24.md)
- [2026-12-23](digests/2026/12/2026-12-23.md)
- [2026-12-22](digests/2026/12/2026-12-22.md)
- [2026-12-21](digests/2026/12/2026-12-21.md)
- [2026-12-20](digests/2026/12/2026-12-20.md)
- [2026-12-19](digests/2026/12/2026-12-19.md)
- [2026-12-18](digests/2026/12/2026-12-18.md)
- [2026-12-17](digests/2026/12/2026-12-17.md)
- [2026-12-12](digests/2026/12/2026-12-12.md)
- [2026-12-11](digests/2026/12/2026-12-11.md)
- [2026-12-10](digests/2026/12/2026-12-10.md)
- [2026-12-09](digests/2026/12/2026-12-09.md)
- [2026-12-03](digests/2026/12/2026-12-03.md)
- [2026-12-01](digests/2026/12/2026-12-01.md)
- [2026-11-30](digests/2026/11/2026-11-30.md)
- [2026-11-29](digests/2026/11/2026-11-29.md)
- [2026-11-28](digests/2026/11/2026-11-28.md)
- [2026-11-27](digests/2026/11/2026-11-27.md)
- [2026-11-26](digests/2026/11/2026-11-26.md)
- [2026-11-25](digests/2026/11/2026-11-25.md)
- [2026-11-24](digests/2026/11/2026-11-24.md)
- [2026-11-23](digests/2026/11/2026-11-23.md)
- [2026-11-21](digests/2026/11/2026-11-21.md)
- [2026-11-20](digests/2026/11/2026-11-20.md)
- [2026-11-19](digests/2026/11/2026-11-19.md)
- [2026-11-18](digests/2026/11/2026-11-18.md)
- [2026-11-17](digests/2026/11/2026-11-17.md)
- [2026-11-16](digests/2026/11/2026-11-16.md)
- [2026-11-15](digests/2026/11/2026-11-15.md)
- [2026-11-14](digests/2026/11/2026-11-14.md)
- [2026-11-13](digests/2026/11/2026-11-13.md)
<!-- index:end -->
