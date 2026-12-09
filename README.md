# pstack-lite

土豆姐（Lauren Tan，网名 poteto）工作法的单文件压缩版。原文取自 https://github.com/cursor/plugins/tree/main/pstack ，MIT 协议。

原仓库 60 个技能、22 个 playbook、24 条原则，本地装完占 160 KB 左右。本仓库按压缩程度给了五个档，最小的一个 1 KB，能直接贴进任何对话框。

## 为什么有这个

完整版要装进本地编辑器才能按需加载。网页版模型读不到磁盘，贴 16 KB 的 SKILL.md 又浪费上下文。所以按粒度切了三份。

## 五个文件，按压缩程度分档

| 文件 | 大小 | 内容 | 用在哪儿 |
| --- | --- | --- | --- |
| 极简版.txt | 1059 字节 | 8 条操作指令 | 贴进对话框开头，最省上下文 |
| 粘贴版.md | 3960 字节 | 6 节，8 条指令展开成可读规则 | 贴进对话框开头，带解释 |
| 60条一行版.md | 5768 字节 | 全 60 技能，每个压成一句 | 想看清全貌，挑这次要用的那几条 |
| SKILL.md | 16386 字节 | 22 条原则全文 + 去 AI 味 26 条 | 放进 `~/.claude/skills/` 当技能 |
| 全量60.md | 158800 字节 | 60 个技能正文全收，一个字没删 | 查原文，或者喂给长上下文模型 |

### 8 条和 60 个的关系

60 个技能里，24 个是原则，36 个是具体动作。8 条指令是从 24 条原则里挑出高频的四条（复述目标、先减后加、修根因、证明它真的能用）加上协作和文风约束压出来的。

这不是 60 个技能的等比例压缩。极简版丢掉的东西包括

- 24 条原则里的 20 条
- 全部 36 个动作技能
- 22 个 playbook

想要完整覆盖，用 60条一行版.md 或 全量60.md。

## 怎么用

网页版或 App

打开 极简版.txt，全文复制，粘在第一条消息最前面，空一行再写你的需求。

本地编辑器

```
mkdir -p ~/.claude/skills/pstack-lite
cp SKILL.md ~/.claude/skills/pstack-lite/
```

新开会话生效。

## SKILL.md 里留了什么

22 条原则全文保留，分四组

- 核心　懒惰协议、基础思维、先减后加、攻击前提
- 验证　修根因、证明它真的能用、解释这个数字、测行为不测实现
- 协作　别在可逆的事上卡着等人、守住上下文窗口、把教训编码进结构、把工作切成可验证单元
- 结构　降低读者负担、造杠杆、结果导向执行、给领域建模、边界纪律、类型系统纪律、操作幂等、迁移调用方再删旧 API、体验优先、从第一性原理重设计

另外收了去 AI 味 26 条规则、复述目标、说人话、为什么。

## 砍掉了什么

依赖本地工具链的　statechart、setup-pstack、make-bot-ui

依赖历史会话的　ketchup、ketchup-video、recall、show-me-your-work

依赖脚本目录的　automate-me、create-verification-skill、maintain-verification-skill、create-formal-verification-skill、maintain-formal-verification-skill

项目专用的　typescript-best-practices、tdd、swarm、arena、benchmark-checklist

需要完整版去原仓库。

## 校验

```
ok 1 bad 0
disable-model-invocation true: 1 absent: []
```

UTF-8 无 BOM，换行 LF。

## 来源

- https://github.com/cursor/plugins/tree/main/pstack
- https://x.com/poteto

原文版权归 Lauren Tan，MIT。
