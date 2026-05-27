# Codex Experience Playbook Kit

A portable template kit for asking Codex to review the current machine's own Codex history, logs, memory, and project traces, then generate a local long-term collaboration playbook.

This repository does not contain one user's private playbook. It contains a reusable process for generating a playbook on each machine from that machine's own records.

## What This Is

Use this kit when you want Codex to:

- inspect local Codex sessions, logs, memory, rollout summaries, and project traces;
- summarize execution mistakes, correct practices, and reusable lessons;
- infer the current user's collaboration, UI, product, documentation, and verification preferences;
- write a local `codex-experience-playbook.md`;
- maintain a `codex-playbook-update-candidates.md` file for observations that are not mature enough to become stable rules;
- link the generated playbook from the local `AGENTS.md`.

## What This Is Not

This kit is not a synced memory database and not a universal style profile. Do not copy another machine's finished playbook as your own. Run the review process locally so the output reflects the current computer and current user.

## Files

- `templates/codex-local-review-template.md`  
  The main instruction template to give Codex on a new machine.

- `templates/codex-playbook-update-candidates.template.md`  
  A blank candidate-update file for immature observations and future rule changes.

- `templates/AGENTS.example.md`  
  A minimal example of how to reference the generated playbook.

- `docs/usage.md`  
  Practical setup and execution notes.

## Quick Start

1. Copy this repo or just the `templates/` folder to the target machine.
2. Open Codex on that machine.
3. Paste the contents of `templates/codex-local-review-template.md`, or ask Codex to read that file.
4. Tell Codex to execute the template.
5. Review the generated `codex-experience-playbook.md`.
6. Ask Codex to reference it from the local/global `AGENTS.md`.

Suggested prompt:

```text
请按 templates/codex-local-review-template.md 执行：阅读并检索当前电脑上的 Codex 对话记录、执行日志、memory、rollout summaries 和项目痕迹，生成一份只属于当前电脑的 codex-experience-playbook.md，并建立 codex-playbook-update-candidates.md。然后把 playbook 路径写入当前电脑实际会加载的 AGENTS.md。不要复制其他电脑的经验结论，不要创建定时任务，除非我明确要求。
```

## Safety Rules

- Do not include raw private conversation logs in the final playbook.
- Do not claim full coverage unless the agent actually performed a full index and validation pass.
- Do not create recurring automations unless the user explicitly confirms cadence, scope, and update policy.
- Do not modify proxy, account, billing, auth, device-pairing, or secret configuration unless explicitly requested.

## Recommended Output Shape

```text
<codex_config_dir>/AGENTS.md
<codex_config_dir>/memories/codex-experience-playbook.md
<codex_config_dir>/memories/codex-playbook-update-candidates.md
```

For project-only usage:

```text
<project_root>/AGENTS.md
<project_root>/docs/codex-experience-playbook.md
<project_root>/docs/codex-playbook-update-candidates.md
```
