# College Skills

面向大学生学习、生涯规划与职业发展的 Codex Skills 集合。

## Skills

### plan-college-career

为大学生制定个性化、可执行的学业与职业发展计划。它会根据学校、专业、年级、目标方向和可用时间，输出：

- 当前能力与目标差距
- 未来 7 天、30 天、3 个月和学期路线
- 各阶段需要学习的内容和具体任务
- 交付成果、验收标准与每周投入时间
- 复盘节点、减负版本与备选路径

## 使用示例

```text
使用 $plan-college-career 帮我做规划。

我是扬州大学计算机科学与技术专业大二学生，
未来想走大模型应用相关方向，接下来应该具体做什么？
```

## 安装

1. 下载或克隆本仓库。
2. 将 `plan-college-career` 文件夹放入 Codex 可发现的 Skills 目录。
3. 也可在 Codex 中使用 `$skill-installer`，并提供本 Skill 所在的 GitHub 目录链接。

若更新后未显示，请重启 Codex。

## 目录结构

```text
plan-college-career/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── output-template.md
    └── planning-method.md
```

## 说明

该 Skill 生成的是基于当前信息的动态规划建议，不是对就业、录取、薪资或其他结果的保证。使用时请避免提供不必要的身份证件、账号密码或其他敏感信息。

## License

[MIT](LICENSE)
