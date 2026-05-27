# Usage

## One-Machine Setup

1. Put this kit anywhere on the target machine.
2. Open Codex.
3. Ask Codex to read `templates/codex-local-review-template.md`.
4. Ask it to execute the template.
5. Review the generated playbook before relying on it.

## Recommended Prompt

```text
请按 templates/codex-local-review-template.md 执行：阅读并检索当前电脑上的 Codex 对话记录、执行日志、memory、rollout summaries 和项目痕迹，生成一份只属于当前电脑的 codex-experience-playbook.md，并建立 codex-playbook-update-candidates.md。然后把 playbook 路径写入当前电脑实际会加载的 AGENTS.md。不要复制其他电脑的经验结论，不要创建定时任务，除非我明确要求。
```

## Review Checklist

Before accepting the generated playbook, check:

- It does not include raw private conversation text.
- It distinguishes stable rules from candidate observations.
- It names which logs, indexes, memory files, or sessions were actually inspected.
- It does not claim complete coverage unless that was actually done.
- It does not create automations unless you asked for one.
- It does not modify proxy, account, auth, billing, secret, or device pairing config.

## Porting To Another Computer

Do not copy a finished `codex-experience-playbook.md` from another computer as-is. Copy the template, run it locally, and let the new machine generate its own playbook from its own history.

## Updating Over Time

Use the candidate file for immature observations. Promote an item into the stable playbook only when:

- the user explicitly confirms it;
- it appears repeatedly across tasks;
- it is clearly a durable environment rule;
- or it fixes an outdated or harmful old rule.
