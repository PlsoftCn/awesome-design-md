# DESIGN-PROMPT · 网站 UI 生成模板

用法：把这个文件拷到你**要写页面的前端项目根目录**，然后只改下面第 1 节的那一行变量，再按顺序把三段提示词丢给 AI。

换风格 = 改一个品牌名 + 换一份 `DESIGN.md`，提示词一个字都不用动。

---

## 1. 唯一需要改的一行

```powershell
$BRAND = "vercel"
```

可选值就是 `D:\GtHbProj\awesome-design-md\design-md\` 下的目录名，例如 `linear.app`、`stripe`、`sentry`、`mintlify`、`shopify`、`apple`、`tesla`、`basecamp`、`algolia`、`notion`。

> 提示词里刻意**不写品牌名**，只说"根目录的 DESIGN.md"。这样换品牌时只需改这一行，不用在几百字提示词里找替换。

---

## 2. 拷文件（在项目根目录执行）

```powershell
$BRAND = "vercel"
Copy-Item "D:\GtHbProj\awesome-design-md\design-md\$BRAND\DESIGN.md" ".\DESIGN.md" -Force
```

确认这一步成功：项目根目录应该出现 `DESIGN.md`，打开能看到开头的 `colors:` 和 `typography:` 两段 YAML。

---

## 3. 第一段提示词：只做 token 映射（不要写界面）

```
读项目根目录的 DESIGN.md，它是本项目唯一的视觉规范。

这一轮只做一件事，不要写任何组件：

1. 解析 YAML front matter 里的 colors / typography / rounded / spacing；
2. 映射成 tailwind.config.js 的 theme.extend（颜色用语义名，如 canvas / ink / hairline / body / mute）；
3. 在 fontFamily.sans 末尾补上 "PingFang SC", "Microsoft YaHei" 作为中文回退，mono 末尾补 "Consolas", monospace；
4. 输出一张映射表：token 名 → 实际值 → 建议的 class 名（如 bg-canvas、text-ink）。

不要新增 front matter 里没有的颜色或字号。
```

---

## 4. 第二段提示词：写页面（把方括号部分换成你的需求）

```
按映射好的 token 实现页面：[一句话描述页面，例如「AI 写作工具的产品落地页，包含 hero、三个功能卡、三档定价、页脚」]。

硬性规则：
1. 颜色只能引用已映射的 token（bg-canvas / text-ink / border-hairline 等），禁止出现任何其他 hex 值；
2. 字号只能用 Typography 里的档位名，禁止 text-[15px] 这类临时值；
3. 圆角、阴影严格按 Shapes 与 Elevation & Depth 两节，卡片用叠加阴影，不要单个大投影；
4. 组件形态照 Components 一节，同一屏内不要混用两套圆角尺度；
5. 与你的审美冲突时，以 Do's and Don'ts 为准。

中文排版额外要求：正文行高不低于 1.7，段落间距用 spacing 刻度，不要用 <br> 控制段距。
```

---

## 5. 第三段提示词：验收自查

```
拿 DESIGN.md 的 Do's and Don'ts 每一条做自查，输出一张表：条目 / 是否违反 / 违反位置。然后直接修掉所有违反项，不要问我。
```

---

## 6. 常见品牌的风格速查

| $BRAND | 适合做什么 | 一句话印象 |
| --- | --- | --- |
| `vercel` | 工具类落地页 | 黑白极简 + mesh 渐变 + 黑白药丸 CTA |
| `linear.app` | SaaS / 后台 | 极克制、字号层级少、紫色点缀 |
| `stripe` | 支付 / 企业产品 | 紫色渐变、细字重、大片留白 |
| `sentry` | 数据后台 | 深色 dashboard、信息密集 |
| `algolia` | 搜索 / 技术产品 | 深蓝分段、电蓝渐变 CTA |
| `mintlify` | 文档站 | 白底、绿色点缀、阅读优先 |
| `shopify` | 电商 | 深色电影感、霓虹绿 |
| `apple` | 品牌官网 | 大留白、SF Pro、全幅大图 |
| `tesla` | 产品展示 | 极简到只剩图和一行字 |
| `basecamp` | 长文 / 内容站 | 文档感、马克笔高亮 |
| `notion` | 工具官网 | 暖白、衬线标题、柔和面 |

---

## 7. 三条使用纪律

1. **一个项目只放一份 `DESIGN.md`。**放两份，AI 会自动串味。
2. **先 token 后界面。**跳过第 3 段直接让它画页面，出来的东西第三轮就会失效（它会自己加色）。
3. **中文字体必须自己补。**这 134 份文件几乎都只写英文字体栈，不补中文回退，中文会回退到系统默认字体，字重和字距全乱。

---

## 8. 混搭（谨慎）

想"A 的骨架 + B 的配色"：

1. 拷 A 的 `DESIGN.md` 到项目根；
2. 打开 B 的 `DESIGN.md`，只把它 front matter 里的 `colors:` 整段替换进 A 的 `colors:`；
3. 正文的组件定义不要动，也不要把 B 的正文粘进来。

一次只混一个维度（要么混配色，要么混字体），混两个以上基本会翻车。