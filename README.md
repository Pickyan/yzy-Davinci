# yzy-Davinci — 达芬奇自媒体口播精剪与顺拍铺画 Skill

配合 `davinci_resolve` MCP 在 DaVinci Resolve Studio 中完成 **素材分箱打标 → 波形能量+亲耳听审高紧凑口播精剪 → 顺拍铺画与动效装配 → 四项清零帧级质检** 的个人 Antigravity Skill。

## 目录结构

- `SKILL.md`：核心剪辑铁律、5 步执行流程与 DaVinci Resolve MCP 避坑清单
- `references/resolve_audit_patterns.md`：帧率换算补偿公式与四项清零终检审计脚本模板

## 安装 / 换电脑还原（Windows PowerShell）

```powershell
git clone https://github.com/Pickyan/yzy-Davinci.git "$env:USERPROFILE\.gemini\config\skills\yzy-Davinci"
```

## 日常同步到 GitHub

```powershell
$p = "$env:USERPROFILE\.gemini\config\skills\yzy-Davinci"
git -C $p add -A; git -C $p commit -m "chore: 更新达芬奇剪辑规则"; git -C $p push
```
