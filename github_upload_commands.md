# GitHub 上传参考

假设你要新建一个仓库来放这份学习笔记，可以在笔记所在目录运行：

```bash
git init
git add .
git commit -m "Add agent evaluation learning notes"
git branch -M main
git remote add origin https://github.com/<your-name>/<your-repo>.git
git push -u origin main
```

如果仓库已经存在：

```bash
git add Agent评测学习笔记.md eval_task_template.yaml github_upload_commands.md
git commit -m "Add notes on agent evaluation"
git push
```

推荐仓库名：

```text
agent-evals-notes
```

推荐仓库描述：

```text
Learning notes and practical templates for evaluating AI agents.
```

推荐 topics：

```text
ai-agents
evals
llm
agent-evaluation
prompt-engineering
ai-safety
```

建议 README 结构：

```text
README.md
eval_task_template.yaml
rubrics/
  support_quality.md
```

