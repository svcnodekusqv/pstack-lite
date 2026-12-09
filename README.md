# pstack-lite

土豆姐（Lauren Tan，网名 poteto）工作法的单文件压缩版。原文取自 https://github.com/cursor/plugins/tree/main/pstack ，MIT 协议。

原仓库 60 个技能、22 个 playbook、22 条原则，本地装完占 160 KB 左右。本仓库压成三个文件，其中最小的一个 1 KB，能直接贴进任何对话框。

## 为什么有这个

完整版要装进本地编辑器才能按需加载。网页版模型读不到磁盘，贴 16 KB 的 SKILL.md 又浪费上下文。所以按粒度切了三份。

## 三个文件

| 文件 | 大小 | 用在哪儿 |
| --- | --- | --- |
| 极简版.txt | 1059 字节 | 贴进对话框开头。8 条，一行一条 |
| 粘贴版.md | 3960 字节 | 贴进对话框开头。六节，带解释和例句 |
| SKILL.md | 16386 字节 | 放进 `~/.claude/skills/pstack-lite/` 或 `~/.cursor/skills/pstack-lite/` |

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
