---
name: nuwa-skill-installer
description: |
  安装和同步 nuwa-skill 仓库中的 perspective 人物 Skill 到本地 skills 根目录。
  解决 nuwa-skill/examples/ 下的人物 Skill 不会被 Hermes 自动发现的问题。
  触发词：「安装人物skill」「同步nuwa-skill」「更新名人skill」「安装嘉宾」。
---

# nuwa-skill-installer

将 `nuwa-skill/examples/` 下的 perspective 人物 Skill 安装到 `~/.agents/skills/` 根目录，使其可被 Hermes 自动发现。

## 背景

nuwa-skill 仓库（https://github.com/alchaincyf/nuwa-skill）的 `examples/` 目录下存放了大量蒸馏好的人物 perspective Skill。但这些 Skill 嵌套在 `nuwa-skill/examples/` 子目录中，Hermes 不会自动扫描二级子目录，因此**必须显式安装到 skills 根目录才能使用**。

## 执行流程

### Step 1: 更新 nuwa-skill 仓库

```bash
cd /Users/shi/.agents/skills/nuwa-skill && git pull
```

### Step 2: 扫描远程 vs 本地差异

对比 `nuwa-skill/examples/` 和 `~/.agents/skills/`：
- 找出远程有但本地没有的 → 需要安装
- 找出两者都有的 → 比较 SKILL.md 内容大小，判断是否需要更新
- 找出本地旧版 `-skill` 后缀的重复项 → 标记为可清理

### Step 3: 安装/更新

将 `nuwa-skill/examples/<name>/` 复制到 `~/.agents/skills/<name>/`：
- 如果本地不存在 → `shutil.copytree` 全量安装
- 如果本地已存在 → 先 `shutil.rmtree` 再 `shutil.copytree`（确保完全同步）

### Step 4: 清理旧版重复 Skill

常见重复模式：旧版用 `-skill` 后缀（如 `munger-skill`），新版用 `-perspective` 后缀（如 `munger-perspective`）。

规则：
- 比较 SKILL.md 文件大小，保留更大的（通常更完整）
- perspective 版来自官方仓库，优先保留
- 删除前告知用户，得到确认后执行

### Step 5: 更新依赖 Skill 的嘉宾目录

如果 `roundtable-skill` 已安装，需要同步更新其 SKILL.md 中的嘉宾 Skill 名称，确保与实际安装的名称一致。

## 注意事项

- 有些人物 Skill 同时存在 `*-perspective` 和 `*-skill` 两个版本，内容可能有差异
- nuwa-skill/examples 下的 SKILL.md 通常比早期创建的独立版本更完整（多 10-15% 内容）
- 安装后需要重启或刷新 Hermes 才能发现新 Skill
