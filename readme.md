这个仓库的配置仅供参考，可以按自己需要改，主要用于 Codex 和 Github Copilot

### Github Copilot Prompts 配置

- 通用指令模板：[.copilot/instructions/user-global.instructions.md](.copilot/instructions/user-global.instructions.md)
- 使用方式：将模板内容复制到你自己的 VS Code prompts 指令文件中
- 用户级路径示例：`~/.copilot/instructions/*.instructions.md`

### Codex 配置

- Codex 全局规则文件：[.codex/AGENTS.md](.codex/AGENTS.md)
- 作用：定义 Codex 代理在本仓库中的全局行为约束（如技能扫描、Python 任务使用 `uv`、`ruff` 用于代码检查）

## Skills 配置
这些skills单纯是按我习惯加的，你可以自己去 [skills.sh](https://skills.sh/) 上找你自己需要的
```bash
npx skills add https://github.com/HSSkyBoy/apk-reverse --global
npx skills add https://github.com/yhongm/material-design-skill --global
npx skills add https://github.com/softaworks/agent-toolkit --global --skill mermaid-diagrams
npx skills add https://github.com/trailofbits/skills --global --skill modern-python

# Web 设计
npx skills add https://github.com/vercel-labs/agent-skills --global --skill web-design-guidelines
# Next.js
npx skills add vercel/next.js --global --skill next-cache-components-optimizer
npx skills add vercel/next.js --global --skill next-dev-loop
# React / Next.js 性能优化
npx skills add vercel-labs/agent-skills --global --skill react-best-practices
# shadcn/ui
npx skills add shadcn/ui --global --skill shadcn
# 动效设计
npx skills add mblode/agent-skills --global --skill ui-animation

# 仓库自带（几个治理 AI 毛病的工作流，改自 Innei/ryugi 并去掉了画板依赖）
npx skills add https://github.com/yokinanya/vibe-coding-environment --global --skill systematic-debugging    # 查 bug 强制先找根因，禁止瞎猜盲试
npx skills add https://github.com/yokinanya/vibe-coding-environment --global --skill test-driven-development # 强制先写失败的测试再写实现，防 AI 糊弄
npx skills add https://github.com/yokinanya/vibe-coding-environment --global --skill interface-craft        # 前端界面审美自检清单，专治 AI 廉价模板味
npx skills add https://github.com/yokinanya/vibe-coding-environment --global --skill clean-ui-spec          # 前端交互细节规范：信息减法、悬浮弹层、二次确认与自动消失反馈
npx skills add https://github.com/yokinanya/vibe-coding-environment --global --skill android-edge-to-edge   # Android / HyperOS 小白条与沉浸式适配
```

## 许可证

- 仓库本身：[MIT](LICENSE)
- 上面那几个从 [Ryugi](https://github.com/Innei/ryugi) 移植过来的 skill 协议见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)