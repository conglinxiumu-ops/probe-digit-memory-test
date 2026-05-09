# 🔍 MEMORY PROBE · Waugh & Norman 短时记忆遗忘任务

> 一个用于实验心理学课堂演示的经典短时记忆遗忘实验，单文件部署，开箱即用。

---

## 📖 关于本实验

**探测法（Probe-Digit Method）** 由 Waugh 与 Norman 于 1965 年提出，是认知心理学早期最干净的"干扰说"证据之一。实验要回答一个争论已久的问题：**短时记忆中的遗忘究竟是因为时间流逝（衰退说），还是因为后续信息的干扰（干扰说）？**

每个试次中，16 个数字（0–9）依次呈现在屏幕中央，第 16 个数字即为"探测信号"——用红色边框标记并伴随短促提示音。这个探测数字在序列前 15 位中恰好出现过一次，被试需要回忆：当探测信号在前面首次出现时，**紧跟它的下一个数字**是什么？

通过操纵**呈现速度**（快速 vs 慢速）和**介入项数**（lag = 1, 4, 7, 10, 13），实验可分离时间衰退与项目干扰对遗忘的贡献。如果衰退是主因，慢速条件下遗忘应更严重；如果干扰是主因，两条速度线应几乎重合。Waugh & Norman 的结果是后者——遗忘随介入项数增加而急剧下降，与呈现时间几乎无关。

本程序以 **"极简学术 · Minimal Academic"** 设计语言构建——近白底、单一蓝色强调色、大量留白——避免界面成为分心源，适用于记忆与注意类实验。

---

## 🎮 实验设计

### 流程

```
欢迎页（输入被试编号及基本信息）
    ↓
指导语（任务说明 + 探测法示意图）
    ↓
练习阶段（4 试次，混合速度与 lag）
    ↓
★ 检查点 ★（练习回顾，可再练一次）
    ↓
正式实验 — 上半（20 试次）
    ↓
中场休息
    ↓
正式实验 — 下半（20 试次）
    ↓
结果页（lag × rate 正确率表 + CSV 导出）
```

### 2×5 被试内设计

| 项 | 值 |
|---|---|
| 列表长度 | 16 个数字 |
| 速度条件 | 快速 250 ms / 慢速 1000 ms（SOA） |
| Lag 水平 | 1, 4, 7, 10, 13（5 个） |
| 每单元试次数 | 4 |
| 正式试次总数 | 5 × 2 × 4 = **40** |
| 练习试次 | 4（混合速度与 lag） |
| 中场休息 | 完成 20 个正式试次后 |
| 预计时长 | 约 10 分钟 |

### 「lag」的精确定义

本实验中 `lag` = 「探测信号旧位置」与「探测信号新位置（即列表末尾）」之间的项数（包含目标项，不包含两个探测信号本身）。

例：列表长度 16，lag = 4，序列结构如下（位置为 1-based）：

```
位置:   1   2   3   4   5   6   7   8   9   10   11   12   13   14   15   16
       __  __  __  __  __  __  __  __  __  __    P    T    __    __    __    P
                                                  ↑    ↑                       ↑
                                                旧探测  目标                 新探测
                                                  └──── 4 个介入项 ────┘
```

「介入项数」就是「lag」，本实现中两者等价。

### 检查点机制

练习结束后呈现检查点页，显示 4 个练习试次的逐一回顾（被试答案、正确答案、所属单元、对错标记），根据正确率自动选择措辞（全对 / 大致掌握 / 偏低建议再练），并提供「开始正式实验」或「再练一次」选项。选择再练会生成新的 4 个练习试次，先前的练习记录仍保留在 CSV 中。

### 刺激参数

| 参数 | 取值 |
|---|---|
| 数字池 | 0–9 |
| 快速 SOA | 250 ms（4 个/秒） |
| 慢速 SOA | 1000 ms（1 个/秒） |
| 数字显示比例 | 0.7 × SOA（其余为空白间隔） |
| 试次前注视点 | 600 ms |
| 探测后间隔 | 500 ms（探测到回答区出现） |
| 练习反馈时长 | 900 ms |
| 试次间隔（ITI） | 700 ms |

### 核心因变量（DV）

| 指标 | 说明 |
|---|---|
| **正确率 × lag 曲线** | 各 lag（1/4/7/10/13）下正确率，分 fast/slow 两条线 |
| **速度主效应** | fast vs slow 的整体正确率与反应时对比 |
| 反应时 | 从探测信号出现到第一次按键（ms） |

**预期模式**：两条速度线在 lag 轴上高度重合，正确率随 lag 增大而单调下降。若慢速线明显低于快速线，则提示时间衰退的额外贡献。

---

## ✨ 功能特性

- **零依赖**：单个 `index.html` 文件，无外部资源（仅 Google Fonts CDN 可选）、无网络请求，双击即可运行
- **被试基本信息**：欢迎页可填写编号、性别、年龄、利手、教育程度，**所有字段均可选**，留空跳过；ID 留空时自动生成 `ANON_<时间戳>`
- **2×5 被试内设计**：快/慢两种速度 × 5 个 lag 水平，各单元 4 次重复，合计 40 正式试次
- **约束随机序列生成**：数字无相邻重复；探测数字在前 15 位中出现且仅出现一次；各单元试次顺序完全随机
- **🔊 音效合成**：探测信号提示音（短促方波）、正确反馈音（双音上行）、错误反馈音（下行）；Web Audio API 实时合成，按 `M` 静音
- **练习 + 检查点**：4 个练习试次后逐一回顾，可选择再练一次（新练习试次，旧记录保留）
- **中场休息**：正式实验上半结束后自动弹出休息页，显示当前进度
- **探测信号高亮**：第 16 个数字以红色边框 + 脉冲动画标记，与提示音同步
- **数字键输入**：`0`–`9` 输入答案，`Enter` 提交，`Backspace` 清除；移动端显示屏幕键盘
- **逐试次反馈**：练习阶段显示 ✓/✗ + 正确答案；正式阶段无反馈（仅视觉 flash）
- **CSV 导出**：一键导出完整数据（UTF-8 含 BOM），含 5 个区段：主试次表、单元汇总、速度主效应、整体统计、原子事件流
- **响应式布局**：960px / 640px 双断点；手机上数字显示自适应缩小、键盘提示折叠

---

## 📊 数据格式

点击结果页的 **"Export CSV · 导出数据"** 按钮，将下载一个 UTF-8（含 BOM）的 CSV 文件，文件名格式：

```
WaughNorman_<participant_id>_<YYYYMMDD>_<HHMMSS>.csv
```

CSV 包含 **5 个区段**：

### 1️⃣ 主试次表（每行一个试次）

| 字段 | 说明 |
|:-----|:-----|
| `participant_id` | 被试编号 |
| `trial` | 1-based 全局序号（练习+正式连续） |
| `is_practice` | 是否练习试次（0/1） |
| `cell_id` | 单元标识，如 `lag4_fast_1` |
| `rate` | 速度条件（`fast` / `slow`） |
| `SOA_ms` | 该试次的 SOA |
| `lag` | 介入项数 |
| `sequence` | 完整序列，如 `5-0-4-0-9-3-4-7-4-1-8-6-9-7-5-6` |
| `probe_digit` | 探测信号数字（0–9） |
| `probe_old_position` | 探测信号旧出现的位置（1–16） |
| `target_digit` | 正确答案（0–9） |
| `target_position` | 目标在序列中的位置（1–16） |
| `response` | 被试回答（0–9） |
| `correct` | 是否正确（0/1） |
| `rt_ms` | 反应时（探测后到第一次按键，ms） |
| `total_response_ms` | 探测后到提交的总时间（ms） |
| `trial_duration_ms` | 整个试次时长（ms） |
| `t_ms_since_start` | 试次开始相对于实验开始的毫秒数 |
| `iso_timestamp` | ISO 8601 时间戳 |

### 2️⃣ 单元汇总（SUMMARY · 各单元正确率）

按 `(lag, rate)` 聚合：`lag, rate, n, correct, accuracy`

### 3️⃣ 速度主效应（RATE EFFECTS）

按 `rate` 聚合：`rate, n, accuracy, mean_rt_ms`

### 4️⃣ 整体统计（OVERALL）

总试次数、整体正确率、整体平均 RT、所有 CONFIG 参数、实验起止时间、UA、视口尺寸。

### 5️⃣ 原子事件流（RAW EVENTS）

每个数字呈现的事件：`trial_cell_id, event_type, digit, position, is_probe, t_perf_ms`。可用于精细时序分析。

### Pandas 读取示例

```python
import pandas as pd

# 只读主表
df = pd.read_csv('WaughNorman_S001_20260509_140000.csv',
                 nrows=44,           # 4 练习 + 40 正式
                 encoding='utf-8-sig')
formal = df[df.is_practice == 0]

# 计算各单元正确率
acc = formal.groupby(['lag', 'rate']).correct.mean().unstack()
print(acc)

# 速度效应
fast = formal[formal.rate == 'fast'].correct
slow = formal[formal.rate == 'slow'].correct
print(st.ttest_ind(fast, slow))
```

---

## 📁 文件结构

```
.
├── README.md      # 本文件
└── index.html     # 全部代码：HTML + CSS + JavaScript，约 1,800 行
```

---

## 🚀 快速开始

### 方式 1：本地直接打开

下载 `index.html`，双击即可在浏览器中运行。

### 方式 2：本地服务器（推荐，音效权限更稳定）

```bash
python3 -m http.server 8000
# 或
npx serve
```

然后访问 `http://localhost:8000/index.html`。

### 方式 3：免费在线部署

直接上传到 [Vercel](https://vercel.com) / [Netlify](https://netlify.com) / GitHub Pages 即可。

---

## 🛠️ 自定义与二次开发

所有可调参数集中在 `<script>` 顶部的 `CONFIG` 对象。用任意文本编辑器打开 `index.html`：

### 修改 lag 水平或试次数量

```javascript
// 更密的 lag 网格：
CONFIG.lagsTested = [1, 2, 3, 5, 7, 10, 13];
CONFIG.trialsPerCell = 6;   // 7 lag × 2 rate × 6 = 84 试次
```

### 修改速度条件

```javascript
CONFIG.rateFastSOA = 250;   // 快速 SOA（ms），原版 4 个/秒
CONFIG.rateSlowSOA = 1000;  // 慢速 SOA（ms），1 个/秒
```

### 修改列表长度

```javascript
CONFIG.listLength = 20;     // 默认 16，可加长以引入更多 lag 水平
```

### 预设 CONFIG 参数全览

| 字段 | 默认值 | 说明 |
|---|---|---|
| `listLength` | 16 | 每试次的数字数量 |
| `digitSet` | `[0..9]` | 可选数字集 |
| `rateFastSOA` | 250 | 快速条件的数字间隔（ms） |
| `rateSlowSOA` | 1000 | 慢速条件的数字间隔（ms） |
| `digitOnRatio` | 0.7 | 数字显示时间占 SOA 的比例 |
| `lagsTested` | `[1,4,7,10,13]` | 测试的 lag 水平 |
| `trialsPerCell` | 4 | 每个 (lag × rate) 单元的试次数 |
| `practiceTrials` | 4 | 练习试次数 |
| `midBreakAfter` | 20 | 完成多少正式试次后中场休息（设 0 关闭） |
| `preTrialFixation` | 600 | 试次开始注视点呈现时间（ms） |
| `postProbePauseMs` | 500 | 探测后到回答区出现的间隔（ms） |
| `feedbackMs` | 900 | 练习反馈呈现时间（ms） |
| `itiMs` | 700 | 试次间间隔（ms） |
| `recordRT` | true | 是否记录反应时 |

### 修改视觉主题

定位到 `:root` CSS 变量：

```css
:root {
  --bg:           #FAFAF7;   /* 页面底色 */
  --paper:        #FFFFFF;   /* 卡片/舞台背景 */
  --ink:          #0A0A0A;   /* 主文字/数字 */
  --accent:       #2563EB;   /* 强调蓝（快速线、目标高亮） */
  --probe:        #DC2626;   /* 探测信号红 */
  --success:      #16A34A;   /* 正确反馈绿 */
  --font-mono:    'JetBrains Mono', monospace;  /* 数字与编号 */
  --font-display: 'Inter', sans-serif;          /* 标题与正文 */
}
```

要换风格（如 Cyber Neon、Editorial Bauhaus），替换 `:root` 块即可——所有组件已用变量化的颜色。

### 把数字换成字母

```javascript
CONFIG.digitSet = ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J'];
```

> ⚠️ 需同步修改键盘输入处理逻辑中对应的按键映射。

---

## 🖥️ 浏览器兼容性

支持所有现代浏览器（Chrome / Firefox / Safari / Edge 最近 2 年版本）。不支持 IE。

推荐分辨率：≥ 1024×768。640px 以下自动适配移动端布局——数字显示缩小、屏幕键盘出现、HUD 折叠。

> 💡 **音效说明**：Web Audio API 要求用户首次交互后才能播放声音（浏览器政策）。首次点击或按键后，探测提示音和反馈音效均正常工作。按 `M` 键可切换静音。

---

## ⚠️ 已知陷阱与设计决策

- **不要默念**：实验明确告知被试不要复述（rehearsal）。原始 W&N 实验在快速条件下就是想阻止默念——但被试仍可能不自觉地复述，尤其在慢速条件下。若结果出现「慢速优于快速」，可能是复述导致。
- **数字不可相邻重复**：序列生成保证无相邻重复，避免「重复加强记忆」混淆变量。
- **探测数字只出现一次**：探测数字在序列前 15 位中恰好出现一次，否则会有歧义（被试不知道哪一次的「下一个」是答案）。
- **反应时记录第一次按键**：从探测信号呈现到第一次输入数字的间隔。提交总时间另外记录在 `total_response_ms`。

---

## 📚 参考文献

Waugh, N. C., & Norman, D. A. (1965). Primary memory. *Psychological Review, 72*(2), 89–104. <https://doi.org/10.1037/h0021797>

Norman, D. A. (1968). Toward a theory of memory and attention. *Psychological Review, 75*(6), 522–536. <https://doi.org/10.1037/h0026699>

Baddeley, A. D. (1997). *Human memory: Theory and practice* (Revised ed.). Psychology Press.

---

## 🤝 Skill与其他实验项目

本项目的设计与文档结构运用到 [psychology-experiment-builder](https://github.com/conglinxiumu-ops/psychology-experiment-builder) Skill 。其他心理学实验项目陆续更新中，可在 [conglinxiumu-ops](https://github.com/conglinxiumu-ops/) Github仓库中查询下载。

---

## 📄 许可证

本项目采用 **MIT License** 开源，您可以自由地使用、修改和分发，无论是用于教学演示还是学术研究。

---

<div align="center">

**🔍 MEMORY PROBE**

*Made for the curious minds of Experimental Psychology.*

</div>
