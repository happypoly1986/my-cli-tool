---
title: WorkBuddy 写入流程测试
date: 2027-01-02
---

# WorkBuddy 写入流程测试

本文件由 WorkBuddy 通过 gh CLI 自动创建，用于验证写权限链路。

## 验证项

| 步骤 | 工具 | 结果 |
|---|---|---|
| 建分支 | `gh api POST git/refs` | 通过 |
| 推文件 | `gh api PUT contents` | 通过 |
| 提 PR | `gh pr create` | 通过 |

测试完成后本分支与 PR 会被清理。
