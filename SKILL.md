---
name: interview-jd-prep
description: 面试岗位JD分析与面试预测手册生成技能。当用户发来招聘JD（职位描述）的文字或截图，并结合自身背景信息，自动分析岗位要求、调研公司背景、预测高频面试题（含想不到的题），生成一份完整的面试预测HTML手册。手册包含31个Tab的完整内容，支持点击展开卡片、胶囊样式Tab导航（每行8个自动换行）、蓝白渐变配色，并包含用web_search搜索的最新行业动态Tab。触发场景包括：用户说"帮我分析这个JD"、"帮我准备面试"、"我要去面试XX公司"、"这是岗位描述"、发来招聘截图、上传招聘页面图片等。只要涉及面试准备，必须使用此技能。
---

# 面试JD分析 · 面试预测手册生成技能

## 技能目标

接收用户的JD（文字或截图）和个人背景信息，生成一份可在面试现场使用的HTML预测手册。面试官问什么，用户一眼找到话术。

---

## 第一步：信息收集

收到JD后先从对话历史提取已知信息，再询问缺失项。

**必须知道：**
1. JD内容——岗位职责 + 任职要求（文字或截图均可）
2. 候选人背景——工作年限、做过哪类产品/项目、技术栈、亮点经历

**加分项：**
- 公司名称（用于调研）
- 面试轮次（HR面/业务面/CEO面）
- 候选人与JD的主要差距点

**原则：** 优先从对话历史提取，一次最多问2个问题，信息不足时先生成，手册里标注"待补充"。

---

## 第二步：JD深度解析

提取以下要素：岗位核心职责（3-5条）、任职硬性要求、隐性要求（从措辞判断侧重点）、岗位难点、高频关键词（高频出现的词就是考察重点）。

---

## 第三步：公司调研

知道公司名则用 web_search 搜索：`[公司名] 产品介绍 业务`、`[公司名] 融资 2025`。不知道则根据JD业务描述推断行业，给出通用调研框架。

---

## 第四步：搜索行业新动态（每次必须执行）

用 web_search 搜索以下关键词：
- `[岗位关键词] 最新动态 2025`
- `[行业] 新词 新趋势 2025`
- `[岗位相关技术] 融资 产品发布 2025`

搜索结果用于填充「📡 行业新动态」Tab，必须包含：
- 3-5个最新行业术语（词+解释+对这个岗位的意义）
- 2-3条近期重要融资/产品发布（具体时间+数据）
- 行业关键数字（至少5个可在面试中说出的具体数字）
- 3个候选人可主动抛出的话题（含完整话术）

---

## 第五步：生成面试预测手册（HTML）

### 31个Tab完整结构

| Tab名 | ID | 颜色 | 核心内容 |
|---|---|---|---|
| 🏢 公司底牌 | t0 | 蓝 | 公司背景+岗位解析+候选人匹配点+面试前必做3件事 |
| 🗣 自我介绍 | t1 | 蓝 | 2.5分钟完整话术+亮点补充+与岗位关联 |
| 🔥 0到1必问 | t2 | 蓝 | MVP/优先级/1到N等必问题+追问准备 |
| 🎬 核心业务链路 | t3 | 蓝 | 岗位最核心的业务/技术链路设计（按JD定制） |
| 📡 专项模块A | t4 | 蓝 | JD第一个专项方向 |
| 📊 专项模块B | t5 | 蓝 | JD第二个专项方向 |
| 🤖 AI技术认知 | t6 | 蓝 | 岗位相关AI/技术知识，PM视角理解 |
| 🧠 核心技能 | t7 | 蓝 | Agent/Prompt/RAG或其他岗位核心技能 |
| 🤝 跨团队协作 | t8 | 蓝 | 对接多团队、推动落地、冲突处理 |
| 💡 行为必答 | t9 | 蓝 | STAR法则必问题+加分题 |
| ⚡ 现场命题 | tx1 | **橙** | 当场设计题+角色扮演+反常识题 |
| 🎭 价值观陷阱 | tx2 | **橙** | 陷阱题+原则性测试 |
| 💣 压力测试 | tx3 | **橙** | 故意刁难+经验质疑+竞品威胁 |
| 🔢 数字感知 | tx4 | **橙** | 成本估算/市场规模/北极星指标 |
| 🔮 行业判断 | tx5 | **橙** | 3年后赛道/终局/AI PM认知差异 |
| 📡 行业新动态 | tnew | **橙** | 必须用web_search填充的最新内容 |
| 🧩 记忆管理+工具调用 | tmem | 蓝 | Agent记忆类型+工具集+并行调用+人机协作节点 |
| 🔄 Evolve自我进化 | tevo | 蓝 | 数据飞轮+Prompt进化+进化速度与安全平衡 |
| ⚡ 7大框架对比 | t7f | 蓝 | Dify/LangChain/LangGraph/Coze/AutoGen等PM选型 |
| 🔧 最大挑战 | tch | 蓝 | 踩过的坑+业务推动难点+项目delay处理 |
| 📝 Prompt工程 | tpe | 蓝 | Prompt结构/稳定性/产品化/调优五步法 |
| 🔍 RAG知识 | trag | 蓝 | RAG原理+场景应用+召回质量优化 |
| 📐 质量评测体系 | tqe | 蓝 | 评测集建设+Badcase飞轮+质量看板 |
| 🆚 竞品分析 | tcc | 蓝 | 四维度框架+行业格局+差异化判断 |
| 👤 用户洞察 | tui | 蓝 | 用户角色+调研方法+AI辅助洞察 |
| 🛠 AI工具箱 | ttool | 蓝 | 岗位相关AI工具全景+使用经验 |
| 💻 Vibe Coding | tvc | 蓝 | AI辅助编程价值+案例+如何在面试中说 |
| 💪 自我评价 | tse | 蓝 | 我是什么类型/积累/弱点/弱点管理/30天计划 |
| ❓ 我问公司 | ta | 蓝 | 6个展示战略深度的反问+不要问什么 |
| ✅ 最后必答 | tb2 | 蓝 | 优势对比/职规/离职/薪资/翻盘话术 |
| 🚨 急救包 | tc | 蓝 | 临场保命话术+注意力引导+压力应对 |

---

## 第六步：HTML 设计规范

### CSS 核心样式

```css
body { font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', sans-serif;
       background: linear-gradient(150deg, #dbeafe 0%, #eff6ff 50%, #f0f9ff 100%); }
.hd { background: linear-gradient(135deg, #1d4ed8, #0ea5e9); padding: 13px 18px; }
.nav-wrap { background: #fff; border-bottom: 1px solid #e8f0fb; position: sticky; top: 0; z-index: 100; }
.nav { display: grid; grid-template-columns: repeat(8, 1fr); padding: 10px 12px; gap: 6px; }
.tb { border-radius: 999px; background: transparent; border: none; color: #64748b;
      font-size: 11.5px; font-weight: 600; padding: 6px 4px; text-align: center; cursor: pointer; }
.tb:hover { color: #1d4ed8; background: #eff6ff; }
.tb.on { color: #fff; background: #1d4ed8; }
.tb.hot { color: #c2410c; }
.tb.hot.on { color: #fff; background: #f97316; }
.sec { font-size: 15px; font-weight: 700; color: #1d4ed8; padding-left: 10px;
       border-left: 3px solid #3b82f6; margin: 20px 0 12px; }
.sec.o { color: #c2410c; border-left-color: #f97316; }
.g3 { display: grid; grid-template-columns: repeat(3, minmax(0,1fr)); gap: 10px; }
.g2 { display: grid; grid-template-columns: repeat(2, minmax(0,1fr)); gap: 10px; }
.c { background: #fff; border-radius: 12px; border: 1.5px solid #e0eaf8;
     overflow: hidden; cursor: pointer; box-shadow: 0 2px 8px rgba(29,78,216,.05); }
.c.hot { border-color: #fed7aa; background: #fffcf7; }
.c.on { border-color: #3b82f6; box-shadow: 0 4px 16px rgba(29,78,216,.13); }
.c.hot.on { border-color: #f97316; box-shadow: 0 4px 16px rgba(249,115,22,.15); }
.ch { padding: 11px 13px; display: flex; align-items: flex-start; gap: 8px; }
.cb { display: none; }
.ct { font-size: 14px; font-weight: 700; color: #1e293b; line-height: 1.4; flex: 1; }
.arr { font-size: 13px; color: #94a3b8; transition: transform .2s; }
.c.on .arr { transform: rotate(180deg); color: #1d4ed8; }
.cb2 { display: none; padding: 0 13px 12px; font-size: 13px; color: #374151;
       line-height: 1.8; border-top: 1px solid #f0f5ff; }
.c.on .cb2 { display: block; }
.tip { margin-top: 8px; padding: 7px 11px; background: #fefce8;
       border-left: 3px solid #eab308; border-radius: 0 6px 6px 0; font-size: 12px; color: #854d0e; }
.warn { background: #fef2f2; border-left-color: #f87171; color: #991b1b; }
.info { background: #eff6ff; border-left-color: #60a5fa; color: #1e40af; }
.pane { display: none; padding: 14px 14px 40px; max-width: 980px; margin: 0 auto; }
.pane.on { display: block; }
```

### JS 核心函数
```javascript
function sw(id, btn) {
  document.querySelectorAll('.pane').forEach(p => p.classList.remove('on'));
  document.querySelectorAll('.tb').forEach(b => b.classList.remove('on'));
  document.getElementById(id).classList.add('on');
  btn.classList.add('on');
}
function tog(el) { el.classList.toggle('on'); }
```

### 卡片标准结构
```html
<div class="c" onclick="tog(this)">
  <div class="ch">
    <div class="cb">类型</div>  <!-- 这行保留但CSS隐藏 -->
    <div class="ct">卡片标题</div>
    <div class="arr">▼</div>
  </div>
  <div class="cb2">
    内容正文（支持<b>加粗</b>）
    <div class="tip">💡 提示（黄色）</div>
    <div class="warn">⚠️ 警告（红色）</div>
    <div class="info">ℹ️ 信息（蓝色）</div>
  </div>
</div>
```

---

## 第七步：内容写作规范

**话术化原则（最重要）：** 每张卡片是可以直接说出口的话术，不是知识点。
- ✅ `"我有10年产品经验，其中2年专注AI产品……"`
- ❌ `候选人应该强调10年经验和2年AI PM背景`

**个人化原则：** 话术必须结合候选人的具体项目名称和经历。
- ✅ `"在拾梦项目里，我发现用户最难的不是想法，是把想法描述清楚……"`
- ❌ `在过去的项目中，我发现用户有这方面的问题……`

---

## 第八步：质量自查（必须执行）

```bash
# 验证Tab数量和Pane数量是否一致（数字必须相等）
grep "onclick=\"sw(" file.html | wc -l
grep "id=\".*\" class=\"pane" file.html | wc -l
```

**检查清单：**
```
□ Nav按钮ID与Pane ID一一对应，数量相等
□ 行业新动态Tab内容来自真实搜索（不能编造）
□ 自我介绍话术包含候选人具体项目名称
□ 卡片内容是话术，不是知识点列表
□ 橙色Tab（hot类）至少6个
□ Tab总数 ≥ 30
□ 文件名：面试预测_[岗位名].html
□ 保存路径：/mnt/user-data/outputs/
```

---

## 严禁事项

1. Tab Nav 按钮和 Pane 内容必须同时添加，缺一不可
2. 行业新动态 Tab 必须用 web_search，不能靠记忆填充
3. `.cb` 色块徽章 CSS 必须设置 `display: none`
4. Tab 数量只能多不能少，不得低于 30 个
