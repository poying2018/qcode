# Qcode 0.4.7

修复**任务栏图标不显示**的问题，并补全图标尺寸档位。**图标设计保持原样**，只做补全与关联修复。

## 修复

**任务栏图标空白（根因）**
- 构建配置缺少 `appId`，安装器写出的快捷方式**没有 AppUserModelID**，
  而程序里调用了 `app.setAppUserModelId('com.ljanx.qcode')`。
  两者对不上时 Windows 无法把窗口与快捷方式关联，任务栏按钮就没有图标。
- 现在 `package.json` → `build.appId = "com.ljanx.qcode"`，与主进程 AUMID 完全一致；
  安装后的 `Qcode.lnk` 已实测包含该 ID。
- 另附：旧图标被 Windows 按 exe 路径缓存，重装后需要刷一次图标缓存才会更新。

**上下文用量显示成 4.34M / 1.00M（100%）**
- 内核上报的 `usage` 是**会话累计快照**（`total_tokens = input_tokens + output_tokens`，
  且 `input_tokens` 已包含 `cache_read_input_tokens`），旧代码把累计值当成单次请求相加，
  于是窗口占用被算成整段会话的总和。
- 新增 `usageWindow()`：识别累计序列并取相邻快照差值，只统计**最后一回合**的
  prompt + 输出；单次值格式的供应商仍按原口径计算。
- 同一会话实测：`4,338,388（434%）` → `484,831（48%）`；明细弹层同步改口径，
  缓存命中改为标注在「对话消息」里，不再重复计入导致分段和超过 used。

**图标档位不全**
- 之前 `icon.ico` 与托盘图是手工维护的零散文件，尺寸档位与源图容易脱节。
- 现在统一由 `build/icon-source.png`（原像素风 Q 图，1024×1024）推导全部尺寸，
  **外观不变**，只是补齐了档位。

## 新增

- `scripts/make-icons.js`（`npm run icons`）一键生成整套图标：
  - `build/icon.png` 1024×1024（运行时窗口图标）
  - `build/icon-512.png`
  - `build/icon.ico` 16/20/24/32/40/48/64/96/128/256 共 10 档（exe 与安装器）
  - `build/tray-16.png` / `tray-32.png`（托盘）
  - 源图：`build/icon-source.png`；缩小用 nearest，保留像素颗粒
- 依赖 sharp：优先使用内置内核里的那份，或 `npm i -D sharp`
- `build/brand.svg` 作为另一版矢量设计稿保留，当前不作为图标来源

## 验证

```text
图标文件   icon.png 1024×1024 RGBA · tray 16/32 RGBA · icon.ico 10 档
安装       0.4.7 覆盖安装成功，probe kernelOk=True / inputReady=True
装机冒烟   599 项断言 / 590 布尔 / 0 false（含 ctxCacheTok）
快捷方式   Qcode.lnk 含 AppUserModelID = com.ljanx.qcode
窗口图标   WM_GETICON 返回 1024×1024 原图；类图标 48×48
上下文口径 单值 9200/20000=46% ✓ · 累计 484831/1000000=48% ✓ · 累计+独立缓存 610/20000=3% ✓
```

## 升级

覆盖安装保留会话与配置。附件见本页 Release。
上一版记录：[RELEASE-NOTES-0.4.6.md](RELEASE-NOTES-0.4.6.md)
