# Qcode 0.4.8

修复**用量口径**相关的两个显示错误。图标设计保持原样。

## 修复

**上下文用量显示 4.34M / 1.00M（434%）**
- 内核上报的 `usage` 是**会话累计快照**（`total_tokens = input_tokens + output_tokens`，
  且 `input_tokens` 已包含 `cache_read_input_tokens`）。
- 旧代码把最后一条累计值直接相加，等于把整段会话算进「当前窗口」。
- 新增 `usageWindow()`：识别累计序列后取相邻快照差值，只统计**最后一回合**的 prompt + 输出；
  单次值格式的供应商仍按原口径。
- 同一会话实测：`4,338,388（434%）` → `484,831（48%）`。

**Goal 刚创建就「已受阻 · Goal token 预算已用完」**
- 根因相同：`goalUsageTokens()` 取 `total_tokens`（累计值），每回合都把整段会话重复计入，
  预算一轮就被打满。
- 新增 `goalRoundTokens()`：与 `usageWindow()` 同口径，按相邻 usage 快照差值计算本回合消耗；
  轮次结算与校验回合两处都已切换。
- 已经因旧口径被打满并阻塞的历史 Goal，执行一次 `/goal resume` 即可解除预算上限继续
  （`tokensUsed` 保留）。

## 保持不变

- 应用图标仍是原来的像素风 Q 图，本次没有改设计；只是补全了 ICO 档位并修复了
  快捷方式缺少 AppUserModelID 导致任务栏不显示图标的问题（见 0.4.7）。

## 验证

```text
冒烟        599 项断言 / 590 布尔 / 0 false（含 ctxCacheTok）
口径单测    单值 9200/20000=46% ✓ · 累计 484831/1000000=48% ✓ · 累计+独立缓存 610/20000=3% ✓
装机        0.4.8 覆盖安装，probe kernelOk=True / inputReady=True
```

## 升级

覆盖安装保留会话、Goal 与配置。附件见本页 Release。
上一版记录：[RELEASE-NOTES-0.4.7.md](RELEASE-NOTES-0.4.7.md)
