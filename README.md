**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# hilbert_space_lab — 자와 각도기의 방: 유클리드 공간에서 힐베르트 공간까지

연구실 해설 시리즈. 인턴 시아·모아가 박사가 만든 연구실 복도의 방을 하나씩 통과하며, 데이터를 점으로 놓고 거리·각도·그림자로 인공지능·머신러닝을 읽는 법을 배웁니다. 연구실 스킬(ai-lab-explainer-plain, 낮의 연구실·흰 배경)과 [공간 좌표 해설 제작 지침서](docs/SPACE_COORDINATE_GUIDE.md)를 따릅니다.

- 사이트: https://adminmrobo.github.io/hilbert_space_lab/
- 먼저 보면 좋은 시리즈: [좌표축 위의 그릇 — 3D 지도로 본 모델 최적화](https://adminmrobo.github.io/optimization_3d_map/)
- 글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

유클리드 편은 독립 저장소 [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)(7개 언어)에 있고, 이 저장소의 힐베르트 편이 그 페이지로 링크합니다.

| 편 | 파일 | 내용 | 대결 |
|---|---|---|---|
| 목차 | `index.html` | 유클리드 공간 · 힐베르트 공간 | — |
| 유클리드 0편 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 가방 점검 — 좌표평면·피타고라스·sin·cos, 그릇 시리즈 화살표 대응표, 마지막 점검 3문항 | — |
| 유클리드 ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n차원 방(특성 공간) · 2 점과 화살표(임베딩) · 3 거리(KNN) · 4 겹침 점수와 각도(코사인 유사도) · 5 자 세트(원-핫·PCA) | — |
| 유클리드 ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 그림자(예측선 긋기·평균) · 7 가름판(SVM) · 8 움직임(데이터 늘리기) · 9 공(차원의 저주) · 10 단위 맞추기·호와 현 · 복도 끝의 끝없는 방(힐베르트 예고) | 가장 가까운 이웃 찾기 — 시아(단위 그대로) vs 모아(단위 맞춤) → 모아 승 |
| 힐베르트 ① | `h1_arrow_rooms.html` | 입구 방(유클리드 요약) · 1 세 겹 상자 · 2 곡선의 겹침 점수 · 3 길이·거리·직각 · 4 빈틈 없는 방(√2 구멍, 경사로 → 계단) · 5 세 종류의 방(ℝⁿ·ℓ²·L²) | — |
| 힐베르트 ② | `h2_wave_rooms.html` | 6 자 세트 · 7 그림자 · 8 물결 조각(푸리에, 네모파의 튀어나옴) · 9 피타고라스의 확장(파스발) · 10 쓰이는 곳(커널 방 실험) | 곡선 맞히기 — 시아(낮은 물결부터) vs 모아(큰 조각부터) → 모아 승 (3 : 7조각) |
| 힐베르트 ③ 실전 | `h3_practice_rooms.html` | 11 신호실(물결 좌표·필터, π/4) · 12 양자 측정실(그림자² = 확률, 25%·75%) · 13 보정실(최소제곱, (2, 3, 4) → 3) · 14 커널 작업실(커널 릿지 회귀, σ·λ) — 원자료 「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

모든 페이지는 단일 HTML(외부 요청은 글꼴 하나)이고, 끝에 지식 색인(`#kg`)과 온톨로지·서지 꾸러미(`#export`)가 있습니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 바탕 자료와 저작권
- eeanimation 인포그래픽 「EUCLIDEAN SPACE 01~10」, 「HILBERT SPACE 01~10」, 「PRACTICAL HILBERT SPACE 1/4~4/4」 — 사용자가 제공한 자료입니다. 원본 그림은 이 저장소에 넣지 않았고, 도표는 구도·좌표만 따라 모두 새로 그렸습니다. 원 게시물 주소·게시일은 아직 받지 못해 "미확인"으로 적었습니다.
- 교육부 고등학교 수학·기하 교육과정(단원 이름 대조), Mikolov 외(2013), Cortes·Vapnik(1995), Bellman(1961), Kreyszig(1978), Schölkopf·Smola(2002), Vaswani 외(2017), Nielsen·Chuang(2010).
- 캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다.

## 폴더
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
다시 만들기: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="en"></a>

# hilbert_space_lab — The room of ruler and protractor: from Euclidean space to Hilbert space

A lab explainer series. Intern Sia and Moa pass through the rooms along the corridor of the Doctor's lab one by one, learning to read AI and machine learning through distance, angle, and shadow by placing data as points. Follows the lab skill (ai-lab-explainer-plain, daytime lab, white background) and the [Spatial coordinate explainer production guide](docs/SPACE_COORDINATE_GUIDE.md).

- Site: https://adminmrobo.github.io/hilbert_space_lab/index.en.html
- Recommended series to read first: [A bowl on the coordinate axes — model optimization through a 3D map](https://adminmrobo.github.io/optimization_3d_map/)
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

The Euclidean part lives in a standalone repository, [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 languages), and the Hilbert part in this repository links to that page.

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | Euclidean space · Hilbert space | — |
| Euclidean Part 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Bag check — coordinate plane, Pythagoras, sin/cos, the arrow correspondence table from the bowl series, and 3 final check questions | — |
| Euclidean ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 The n-dimensional room (feature space) · 2 Points and arrows (embedding) · 3 Distance (KNN) · 4 Overlap score and angle (cosine similarity) · 5 The ruler set (one-hot, PCA) | — |
| Euclidean ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Shadows (drawing prediction lines, averages) · 7 The dividing board (SVM) · 8 Movement (data augmentation) · 9 The ball (curse of dimensionality) · 10 Matching units, arcs and chords · The endless room at the end of the corridor (preview of Hilbert) | Finding the nearest neighbor — Sia (raw units) vs Moa (units matched) → Moa wins |
| Hilbert ① | `h1_arrow_rooms.html` | Entrance room (Euclidean summary) · 1 The three-layer box · 2 Overlap score of curves · 3 Length, distance, right angles · 4 The room with no gaps (the √2 hole, ramp → stairs) · 5 Three kinds of rooms (ℝⁿ, ℓ², L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 The ruler set · 7 Shadows · 8 Wave pieces (Fourier, the bumps of a square wave) · 9 Extension of Pythagoras (Parseval) · 10 Where it is used (the kernel room experiment) | Fitting a curve — Sia (start with low waves) vs Moa (start with big pieces) → Moa wins (3 : 7 pieces) |
| Hilbert ③ Practice | `h3_practice_rooms.html` | 11 Signal room (wave coordinates & filters, π/4) · 12 Quantum measurement room (shadow² = probability, 25% and 75%) · 13 Calibration room (least squares, (2, 3, 4) → 3) · 14 Kernel workroom (kernel ridge regression, σ and λ) — source "PRACTICAL HILBERT SPACE" 1/4–4/4 | — |

Every page is a single HTML file (one external request for the font), and at the end there are the knowledge index (`#kg`) and the ontology & bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you open a translation URL directly, it opens as is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source materials and copyright
- The eeanimation infographics "EUCLIDEAN SPACE 01–10", "HILBERT SPACE 01–10", and "PRACTICAL HILBERT SPACE 1/4–4/4" were supplied by the user. The original images are not included in this repository; all diagrams were redrawn following only their composition and coordinates. The original post address and date have not been received yet, so they are marked "unconfirmed".
- Korean Ministry of Education high school mathematics and geometry curriculum (unit name cross-check), Mikolov et al. (2013), Cortes & Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf & Smola (2002), Vaswani et al. (2017), Nielsen & Chuang (2010).
- The character names, settings, and illustrations cannot be used without permission from the copyright holder, Ahn Sangsun.

## Folder
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Rebuild: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="zh"></a>

# hilbert_space_lab — 尺与量角器的房间：从欧几里得空间到希尔伯特空间

实验室讲解系列。实习生西娅与茉雅依次穿过博士建造的实验室走廊房间，把数据看作点，用距离、角度与阴影来理解人工智能与机器学习。遵循实验室技能（ai-lab-explainer-plain，白天的实验室、白底）以及[空间坐标讲解制作指南](docs/SPACE_COORDINATE_GUIDE.md)。

- 站点：https://adminmrobo.github.io/hilbert_space_lab/index.zh.html
- 建议先看的系列：[坐标轴上的容器——用三维地图看模型优化](https://adminmrobo.github.io/optimization_3d_map/)
- 撰文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

欧几里得篇位于独立仓库 [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7种语言），本仓库的希尔伯特篇会链接到那里。

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 欧几里得空间 · 希尔伯特空间 | — |
| 欧几里得第0篇 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 行囊检查——坐标平面·勾股定理·sin·cos，容器系列箭头对照表，最后3道检查题 | — |
| 欧几里得 ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n维房间（特征空间）· 2 点与箭头（嵌入）· 3 距离（KNN）· 4 重叠分数与角度（余弦相似度）· 5 尺子组（独热·PCA） | — |
| 欧几里得 ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 阴影（画预测线·平均）· 7 分界板（SVM）· 8 移动（增加数据）· 9 球（维数灾难）· 10 统一单位·弧与弦 · 走廊尽头的无尽房间（希尔伯特预告） | 寻找最近邻——西娅（保持原单位）vs 茉雅（统一单位）→ 茉雅胜 |
| 希尔伯特 ① | `h1_arrow_rooms.html` | 入口房间（欧几里得概要）· 1 三层箱子 · 2 曲线的重叠分数 · 3 长度·距离·直角 · 4 没有空隙的房间（√2 的洞，坡道 → 台阶）· 5 三种房间（ℝⁿ·ℓ²·L²） | — |
| 希尔伯特 ② | `h2_wave_rooms.html` | 6 尺子组 · 7 阴影 · 8 波形碎片（傅里叶，方波的凸起）· 9 勾股定理的扩展（帕塞瓦尔）· 10 应用场景（核方法房间实验） | 拟合曲线——西娅（从低频波开始）vs 茉雅（从大碎片开始）→ 茉雅胜（3：7 碎片） |
| 希尔伯特 ③ 实战 | `h3_practice_rooms.html` | 11 信号室（波形坐标·滤波，π/4）· 12 量子测量室（阴影² = 概率，25%·75%）· 13 校正室（最小二乘，(2, 3, 4) → 3）· 14 核工作室（核岭回归，σ·λ）——原始资料「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

每个页面都是单一 HTML（外部请求仅一个字体），末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩语原版及6种外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等形式，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权
- eeanimation 信息图「EUCLIDEAN SPACE 01~10」「HILBERT SPACE 01~10」「PRACTICAL HILBERT SPACE 1/4~4/4」——为用户提供的资料。本仓库未收录原图，所有示意图均仅依据构图与坐标重新绘制。原帖地址与发布日期尚未获得，记为“未确认”。
- 教育部高中数学·几何课程标准（单元名称对照）、Mikolov 等（2013）、Cortes·Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf·Smola（2002）、Vaswani 等（2017）、Nielsen·Chuang（2010）。
- 角色名、设定与插图未经版权所有者安相善许可，不得使用。

## 文件夹
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
重新构建：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ja"></a>

# hilbert_space_lab — 定規と分度器の部屋：ユークリッド空間からヒルベルト空間まで

研究室の解説シリーズ。インターンのシアとモアが、博士が作った研究室の廊下の部屋を一つずつ通り抜け、データを点として置き、距離・角度・影で人工知能・機械学習を読む方法を学びます。研究室のスキル（ai-lab-explainer-plain、昼の研究室・白い背景）と[空間座標解説の制作指針書](docs/SPACE_COORDINATE_GUIDE.md)に従っています。

- サイト：https://adminmrobo.github.io/hilbert_space_lab/index.ja.html
- 先に見るとよいシリーズ：[座標軸の上の器 — 3Dマップで見るモデル最適化](https://adminmrobo.github.io/optimization_3d_map/)
- 執筆・アン・サンソン（(株)M-Robo 代表）· [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

ユークリッド編は独立リポジトリ [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7言語）にあり、このリポジトリのヒルベルト編がそのページへリンクしています。

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | ユークリッド空間 · ヒルベルト空間 | — |
| ユークリッド0編 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 持ち物チェック — 座標平面・ピタゴラス・sin・cos、器シリーズの矢印対応表、最後の確認3問 | — |
| ユークリッド① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n次元の部屋（特徴空間）· 2 点と矢印（埋め込み）· 3 距離（KNN）· 4 重なりスコアと角度（コサイン類似度）· 5 定規セット（ワンホット・PCA） | — |
| ユークリッド② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 影（予測線を引く・平均）· 7 仕切り板（SVM）· 8 動き（データを増やす）· 9 球（次元の呪い）· 10 単位合わせ・弧と弦 · 廊下の果ての果てしない部屋（ヒルベルト予告） | 最も近い隣人探し — シア（単位のまま）対 モア（単位を合わせる）→ モアの勝ち |
| ヒルベルト① | `h1_arrow_rooms.html` | 入口の部屋（ユークリッドの要約）· 1 三重の箱 · 2 曲線の重なりスコア · 3 長さ・距離・直角 · 4 隙間のない部屋（√2の穴、スロープ→階段）· 5 三種類の部屋（ℝⁿ・ℓ²・L²） | — |
| ヒルベルト② | `h2_wave_rooms.html` | 6 定規セット · 7 影 · 8 波の断片（フーリエ、矩形波の出っ張り）· 9 ピタゴラスの拡張（パーセヴァル）· 10 使われる場所（カーネルの部屋の実験） | 曲線当て — シア（低い波から）対 モア（大きな断片から）→ モアの勝ち（3：7の断片） |
| ヒルベルト③ 実践 | `h3_practice_rooms.html` | 11 信号室（波の座標・フィルター、π/4）· 12 量子測定室（影² = 確率、25%・75%）· 13 補正室（最小二乗法、(2, 3, 4) → 3）· 14 カーネル作業室（カーネルリッジ回帰、σ・λ）— 原資料「PRACTICAL HILBERT SPACE」1/4〜4/4 | — |

すべてのページは単一のHTML（外部リクエストはフォント一つ）で、末尾に知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開いて見る |
|---|---|---|
| 한국어 | `index.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 元資料と著作権
- eeanimation のインフォグラフィック「EUCLIDEAN SPACE 01〜10」「HILBERT SPACE 01〜10」「PRACTICAL HILBERT SPACE 1/4〜4/4」——ユーザーが提供した資料です。原画はこのリポジトリに入れておらず、図は構図と座標に沿ってすべて描き直しました。元の投稿アドレス・掲載日はまだ受け取っていないため「未確認」と記しています。
- 教育部の高等学校数学・幾何教育課程（単元名の照合）、Mikolov ほか（2013）、Cortes・Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf・Smola（2002）、Vaswani ほか（2017）、Nielsen・Chuang（2010）。
- キャラクター名・設定・絵は、著作権者のアン・サンソンの許可なく使用できません。

## フォルダ
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
作り直し：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="uz"></a>

# hilbert_space_lab — Chizgʻich va transportir xonasi: Evklid fazosidan Hilbert fazosigacha

Laboratoriya izohlari seriyasi. Stajyorlar Sia va Moa doktor yaratgan laboratoriya koridoridagi xonalarni birma-bir kezib, maʼlumotlarni nuqta sifatida joylashtiradi va masofa, burchak hamda soyalar orqali sunʼiy intellekt va mashinaviy oʻqitishni qanday oʻqishni oʻrganadi. Laboratoriya koʻnikmasi (ai-lab-explainer-plain, kunduzgi laboratoriya, oq fon) va [Fazoviy koordinata izohi ishlab chiqish qoʻllanmasi](docs/SPACE_COORDINATE_GUIDE.md) asosida yaratilgan.

- Sayt: https://adminmrobo.github.io/hilbert_space_lab/index.uz.html
- Avval koʻrish tavsiya etiladigan seriya: [Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish](https://adminmrobo.github.io/optimization_3d_map/)
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Evklid qismi mustaqil omborda [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 tilda) joylashgan, bu omboridagi Hilbert qismi oʻsha sahifaga havola beradi.

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Evklid fazosi · Gilbert fazosi | — |
| Evklid 0-qism | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Sumka tekshiruvi — koordinata tekisligi, Pifagor, sin va cos, idish seriyasi strelkalari jadvali, yakuniy 3 savol | — |
| Evklid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n oʻlchovli xona (xususiyatlar fazosi) · 2 nuqta va strelka (embedding) · 3 masofa (KNN) · 4 oʻxshashlik bali va burchak (kosinus oʻxshashligi) · 5 oʻlchov toʻplami (one-hot · PCA) | — |
| Evklid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 soya (bashorat chizigʻi · oʻrtacha) · 7 boʻluvchi taxta (SVM) · 8 harakat (maʼlumotni koʻpaytirish) · 9 shar (oʻlchovlar lanati) · 10 birlikni moslash, yoy va vatar · Koridor oxiridagi cheksiz xona (Hilbert uchun ogohlantirish) | Eng yaqin qoʻshnini topish — Sia (birlik oʻzgarishsiz) va Moa (birlik moslangan) → Moa gʻalaba qozonadi |
| Hilbert ① | `h1_arrow_rooms.html` | Kirish xonasi (Evklidning qisqacha bayoni) · 1 uch qatlamli quti · 2 egri chiziqning oʻxshashlik bali · 3 uzunlik, masofa va toʻgʻri burchak · 4 boʻshliqsiz xona (√2 teshigi, qiyalik → zinapoya) · 5 uch xil xona (ℝⁿ · ℓ² · L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 oʻlchov toʻplami · 7 soya · 8 toʻlqin boʻlaklari (Furye, toʻrtburchak toʻlqinning chiqib turishi) · 9 Pifagorning kengaytmasi (Parseval) · 10 qoʻllanish joylari (yadro xonasi tajribasi) | Egri chiziqni taxminlash — Sia (past toʻlqindan) va Moa (katta boʻlakdan) → Moa gʻalaba qozonadi (3 : 7 boʻlak) |
| Hilbert ③ amaliy | `h3_practice_rooms.html` | 11 signal xonasi (toʻlqin koordinatalari, filtr, π/4) · 12 kvant oʻlchash xonasi (soya², ehtimollik, 25% va 75%) · 13 tuzatish xonasi (eng kichik kvadratlar, (2, 3, 4) → 3) · 14 yadro ish xonasi (yadro hijriy regressiyasi, σ va λ) — manba «PRACTICAL HILBERT SPACE» 1/4~4/4 | — |

Har bir sahifa bitta HTML fayl (tashqi soʻrov — bitta shrift), oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya toʻplami (`#export`) bor.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqoridagi menyusidagi 🌐 til tanlash oynasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba materiallari va mualliflik huquqi
- eeanimation infografikalari «EUCLIDEAN SPACE 01~10», «HILBERT SPACE 01~10», «PRACTICAL HILBERT SPACE 1/4~4/4» — foydalanuvchi taqdim etgan materiallar. Asl rasmlar bu omborga joylashtirilmagan, sxemalar esa faqat kompozitsiya va koordinatalar boʻyicha qayta chizilgan. Asl post manzili va sanasi hali olinmagani uchun «Nomaʼlum» deb yozilgan.
- Koreya Respublikasi Taʼlim vazirligining oʻrta maktab matematikasi va geometriya oʻquv dasturi (bob nomlarini solishtirish), Mikolov va boshqalar (2013), Cortes va Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf va Smola (2002), Vaswani va boshqalar (2017), Nielsen va Chuang (2010).
- Personaj nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

## Papka
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Qayta yaratish: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ru"></a>

# hilbert_space_lab — Комната линейки и транспортира: от евклидова пространства до гильбертова

Серия пояснений от лаборатории. Стажёрки Сия и Моа проходят комнаты в коридоре лаборатории, созданной доктором, и по одной учатся читать искусственный интеллект и машинное обучение через точки данных, расстояния, углы и тени. Следует стилю лаборатории (ai-lab-explainer-plain, дневная лаборатория, белый фон) и [Руководству по созданию пояснений о координатах пространства](docs/SPACE_COORDINATE_GUIDE.md).

- Сайт: https://adminmrobo.github.io/hilbert_space_lab/index.ru.html
- Серия, которую стоит посмотреть раньше: [Сосуды на осях координат — оптимизация моделей на 3D-карте](https://adminmrobo.github.io/optimization_3d_map/)
- Текст · Ан Сансон (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Евклидова часть находится в отдельном репозитории [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 языков), а гильбертова часть этого репозитория ведёт на её страницу.

| Часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Евклидово пространство · Гильбертово пространство | — |
| Евклид, часть 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Проверка багажа — координатная плоскость, Пифагор, sin и cos, таблица соответствия стрелок серии о сосудах, 3 итоговых вопроса | — |
| Евклид ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Комната n-мерного пространства (пространство признаков) · 2 Точка и стрелка (эмбеддинг) · 3 Расстояние (KNN) · 4 Оценка совпадения и угол (косинусное сходство) · 5 Набор линеек (one-hot · PCA) | — |
| Евклид ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Тень (проведение линии прогноза · среднее) · 7 Разделительная доска (SVM) · 8 Движение (увеличение данных) · 9 Шар (проклятие размерности) · 10 Выравнивание единиц · дуга и хорда · Бесконечный зал в конце коридора (предвосхищение Гильберта) | Поиск ближайшего соседа — Сия (единицы как есть) против Моа (единицы выровнены) → победа Моа |
| Гильберт ① | `h1_arrow_rooms.html` | Входной зал (краткий пересказ Евклида) · 1 Трёхслойная коробка · 2 Оценка совпадения кривых · 3 Длина, расстояние, прямой угол · 4 Зал без пустот (дыра √2, пандус → лестница) · 5 Три вида комнат (ℝⁿ · ℓ² · L²) | — |
| Гильберт ② | `h2_wave_rooms.html` | 6 Набор линеек · 7 Тень · 8 Кусочки волны (Фурье, выступ квадратной волны) · 9 Расширение Пифагора (Парсеваль) · 10 Где применяется (эксперимент в комнате ядер) | Подгонка кривой — Сия (сначала низкие волны) против Моа (сначала крупные куски) → победа Моа (3 : 7 кусков) |
| Гильберт ③ Практика | `h3_practice_rooms.html` | 11 Кабинет сигналов (координаты волн · фильтры, π/4) · 12 Кабинет квантовых измерений (тень² = вероятность, 25% и 75%) · 13 Кабинет калибровки (наименьшие квадраты, (2, 3, 4) → 3) · 14 Кабинет ядер (ядерная гребневая регрессия, σ и λ) — исходный материал «PRACTICAL HILBERT SPACE» 1/4–4/4 | — |

Каждая страница — один HTML-файл (внешний запрос — один шрифт). В конце есть Указатель знаний (`#kg`) и Пакет онтологии и библиографии (`#export`).

## Языки

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите в верхнем меню в окне 🌐 языка или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права
- Инфографики eeanimation «EUCLIDEAN SPACE 01–10», «HILBERT SPACE 01–10», «PRACTICAL HILBERT SPACE 1/4–4/4» — материалы, предоставленные пользователем. Оригинальные рисунки в этот репозиторий не включены; все диаграммы перерисованы заново, с сохранением только композиции и координат. Адрес и дата исходной публикации пока не получены, поэтому указано «не подтверждено».
- Школьная программа по математике и геометрии Министерства образования (сверка названий разделов), Mikolov и др. (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani и др. (2017), Nielsen·Chuang (2010).
- Имена персонажей, сеттинг и иллюстрации не могут использоваться без разрешения правообладателя Ан Сансона.

## Папка
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Пересборка: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="vi"></a>

# hilbert_space_lab — Căn phòng thước kẻ và thước đo góc: từ không gian Euclid đến không gian Hilbert

Loạt giải thích phòng thí nghiệm. Thực tập sinh Sia và Moa lần lượt đi qua các căn phòng trong hành lang do Tiến sĩ dựng, đặt dữ liệu thành các điểm và học cách đọc AI·học máy qua khoảng cách, góc và bóng. Tuân theo kỹ năng của phòng thí nghiệm (ai-lab-explainer-plain, ban ngày·nền trắng) và [Hướng dẫn soạn giải thích tọa độ không gian](docs/SPACE_COORDINATE_GUIDE.md).

- Trang: https://adminmrobo.github.io/hilbert_space_lab/index.vi.html
- Loạt nên xem trước: [Cái bát trên trục tọa độ — Tối ưu mô hình qua bản đồ 3D](https://adminmrobo.github.io/optimization_3d_map/)
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Phần Euclid nằm ở kho lưu trữ độc lập [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 ngôn ngữ), và phần Hilbert trong kho này liên kết tới trang đó.

| Phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Không gian Euclid · Không gian Hilbert | — |
| Euclid 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Kiểm tra hành trang — mặt phẳng tọa độ, Pythagoras, sin·cos, bảng ánh xạ mũi tên loạt Cái bát, 3 câu kiểm tra cuối | — |
| Euclid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Căn phòng n chiều (không gian đặc trưng) · 2 Điểm và mũi tên (embedding) · 3 Khoảng cách (KNN) · 4 Điểm chồng lấn và góc (độ tương đồng cosine) · 5 Bộ thước (one-hot·PCA) | — |
| Euclid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Bóng (kẻ đường dự đoán·trung bình) · 7 Tấm ngăn (SVM) · 8 Chuyển động (tăng dữ liệu) · 9 Quả cầu (lời nguyền chiều cao) · 10 Đồng nhất đơn vị·cung và dây · Căn phòng vô tận cuối hành lang (báo trước Hilbert) | Tìm láng giềng gần nhất — Sia (giữ nguyên đơn vị) vs Moa (đồng nhất đơn vị) → Moa thắng |
| Hilbert ① | `h1_arrow_rooms.html` | Phòng lối vào (tóm tắt Euclid) · 1 Hộp ba tầng · 2 Điểm chồng lấn của đường cong · 3 Độ dài·khoảng cách·góc vuông · 4 Căn phòng không lỗ hổng (lỗ √2, dốc → bậc thang) · 5 Ba loại phòng (ℝⁿ·ℓ²·L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 Bộ thước · 7 Bóng · 8 Mảnh sóng (Fourier, phần nhô ra của sóng vuông) · 9 Pythagoras mở rộng (Parseval) · 10 Nơi ứng dụng (thí nghiệm phòng hạt nhân) | Khớp đường cong — Sia (từ sóng tần thấp) vs Moa (từ mảnh lớn) → Moa thắng (3 : 7 mảnh) |
| Hilbert ③ Thực hành | `h3_practice_rooms.html` | 11 Phòng tín hiệu (tọa độ sóng·bộ lọc, π/4) · 12 Phòng đo lượng tử (bóng² = xác suất, 25%·75%) · 13 Phòng hiệu chỉnh (bình phương tối thiểu, (2, 3, 4) → 3) · 14 Phòng hạt nhân (hồi quy ridge hạt nhân, σ·λ) — dữ liệu gốc 「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

Mọi trang đều là một file HTML đơn (chỉ một yêu cầu ra ngoài là phông chữ), cuối trang có Chỉ mục tri thức (`#kg`) và Gói bản thể học · thư mục (`#export`).

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên trạng.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền
- Infographic của eeanimation 「EUCLIDEAN SPACE 01~10」, 「HILBERT SPACE 01~10」, 「PRACTICAL HILBERT SPACE 1/4~4/4」 — tài liệu do người dùng cung cấp. Hình gốc không đưa vào kho này; các biểu đồ đều được vẽ lại theo bố cục và tọa độ. Địa chỉ và ngày đăng bài gốc chưa nhận được nên ghi là "chưa xác nhận".
- Chương trình toán·hình học phổ thông của Bộ Giáo dục Hàn Quốc (đối chiếu tên đơn nguyên), Mikolov và cộng sự (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani và cộng sự (2017), Nielsen·Chuang (2010).
- Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

## Thư mục
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Tạo lại: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# hilbert_space_lab — The room of ruler and protractor: from Euclidean space to Hilbert space

A lab explainer series. Intern Sia and Moa pass through the rooms along the corridor of the Doctor's lab one by one, learning to read AI and machine learning through distance, angle, and shadow by placing data as points. Follows the lab skill (ai-lab-explainer-plain, daytime lab, white background) and the [Spatial coordinate explainer production guide](docs/SPACE_COORDINATE_GUIDE.md).

- Site: https://adminmrobo.github.io/hilbert_space_lab/index.en.html
- Recommended series to read first: [A bowl on the coordinate axes — model optimization through a 3D map](https://adminmrobo.github.io/optimization_3d_map/)
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

The Euclidean part lives in a standalone repository, [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 languages), and the Hilbert part in this repository links to that page.

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | Euclidean space · Hilbert space | — |
| Euclidean Part 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Bag check — coordinate plane, Pythagoras, sin/cos, the arrow correspondence table from the bowl series, and 3 final check questions | — |
| Euclidean ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 The n-dimensional room (feature space) · 2 Points and arrows (embedding) · 3 Distance (KNN) · 4 Overlap score and angle (cosine similarity) · 5 The ruler set (one-hot, PCA) | — |
| Euclidean ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Shadows (drawing prediction lines, averages) · 7 The dividing board (SVM) · 8 Movement (data augmentation) · 9 The ball (curse of dimensionality) · 10 Matching units, arcs and chords · The endless room at the end of the corridor (preview of Hilbert) | Finding the nearest neighbor — Sia (raw units) vs Moa (units matched) → Moa wins |
| Hilbert ① | `h1_arrow_rooms.html` | Entrance room (Euclidean summary) · 1 The three-layer box · 2 Overlap score of curves · 3 Length, distance, right angles · 4 The room with no gaps (the √2 hole, ramp → stairs) · 5 Three kinds of rooms (ℝⁿ, ℓ², L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 The ruler set · 7 Shadows · 8 Wave pieces (Fourier, the bumps of a square wave) · 9 Extension of Pythagoras (Parseval) · 10 Where it is used (the kernel room experiment) | Fitting a curve — Sia (start with low waves) vs Moa (start with big pieces) → Moa wins (3 : 7 pieces) |
| Hilbert ③ Practice | `h3_practice_rooms.html` | 11 Signal room (wave coordinates & filters, π/4) · 12 Quantum measurement room (shadow² = probability, 25% and 75%) · 13 Calibration room (least squares, (2, 3, 4) → 3) · 14 Kernel workroom (kernel ridge regression, σ and λ) — source "PRACTICAL HILBERT SPACE" 1/4–4/4 | — |

Every page is a single HTML file (one external request for the font), and at the end there are the knowledge index (`#kg`) and the ontology & bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you open a translation URL directly, it opens as is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source materials and copyright
- The eeanimation infographics "EUCLIDEAN SPACE 01–10", "HILBERT SPACE 01–10", and "PRACTICAL HILBERT SPACE 1/4–4/4" were supplied by the user. The original images are not included in this repository; all diagrams were redrawn following only their composition and coordinates. The original post address and date have not been received yet, so they are marked "unconfirmed".
- Korean Ministry of Education high school mathematics and geometry curriculum (unit name cross-check), Mikolov et al. (2013), Cortes & Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf & Smola (2002), Vaswani et al. (2017), Nielsen & Chuang (2010).
- The character names, settings, and illustrations cannot be used without permission from the copyright holder, Ahn Sangsun.

## Folder
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Rebuild: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="en"></a>

# hilbert_space_lab — The room of ruler and protractor: from Euclidean space to Hilbert space

A lab explainer series. Intern Sia and Moa pass through the rooms along the corridor of the Doctor's lab one by one, learning to read AI and machine learning through distance, angle, and shadow by placing data as points. Follows the lab skill (ai-lab-explainer-plain, daytime lab, white background) and the [Spatial coordinate explainer production guide](docs/SPACE_COORDINATE_GUIDE.md).

- Site: https://adminmrobo.github.io/hilbert_space_lab/index.en.html
- Recommended series to read first: [A bowl on the coordinate axes — model optimization through a 3D map](https://adminmrobo.github.io/optimization_3d_map/)
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

The Euclidean part lives in a standalone repository, [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 languages), and the Hilbert part in this repository links to that page.

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | Euclidean space · Hilbert space | — |
| Euclidean Part 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Bag check — coordinate plane, Pythagoras, sin/cos, the arrow correspondence table from the bowl series, and 3 final check questions | — |
| Euclidean ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 The n-dimensional room (feature space) · 2 Points and arrows (embedding) · 3 Distance (KNN) · 4 Overlap score and angle (cosine similarity) · 5 The ruler set (one-hot, PCA) | — |
| Euclidean ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Shadows (drawing prediction lines, averages) · 7 The dividing board (SVM) · 8 Movement (data augmentation) · 9 The ball (curse of dimensionality) · 10 Matching units, arcs and chords · The endless room at the end of the corridor (preview of Hilbert) | Finding the nearest neighbor — Sia (raw units) vs Moa (units matched) → Moa wins |
| Hilbert ① | `h1_arrow_rooms.html` | Entrance room (Euclidean summary) · 1 The three-layer box · 2 Overlap score of curves · 3 Length, distance, right angles · 4 The room with no gaps (the √2 hole, ramp → stairs) · 5 Three kinds of rooms (ℝⁿ, ℓ², L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 The ruler set · 7 Shadows · 8 Wave pieces (Fourier, the bumps of a square wave) · 9 Extension of Pythagoras (Parseval) · 10 Where it is used (the kernel room experiment) | Fitting a curve — Sia (start with low waves) vs Moa (start with big pieces) → Moa wins (3 : 7 pieces) |
| Hilbert ③ Practice | `h3_practice_rooms.html` | 11 Signal room (wave coordinates & filters, π/4) · 12 Quantum measurement room (shadow² = probability, 25% and 75%) · 13 Calibration room (least squares, (2, 3, 4) → 3) · 14 Kernel workroom (kernel ridge regression, σ and λ) — source "PRACTICAL HILBERT SPACE" 1/4–4/4 | — |

Every page is a single HTML file (one external request for the font), and at the end there are the knowledge index (`#kg`) and the ontology & bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you open a translation URL directly, it opens as is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source materials and copyright
- The eeanimation infographics "EUCLIDEAN SPACE 01–10", "HILBERT SPACE 01–10", and "PRACTICAL HILBERT SPACE 1/4–4/4" were supplied by the user. The original images are not included in this repository; all diagrams were redrawn following only their composition and coordinates. The original post address and date have not been received yet, so they are marked "unconfirmed".
- Korean Ministry of Education high school mathematics and geometry curriculum (unit name cross-check), Mikolov et al. (2013), Cortes & Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf & Smola (2002), Vaswani et al. (2017), Nielsen & Chuang (2010).
- The character names, settings, and illustrations cannot be used without permission from the copyright holder, Ahn Sangsun.

## Folder
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Rebuild: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="zh"></a>

# hilbert_space_lab — 尺与量角器的房间：从欧几里得空间到希尔伯特空间

实验室讲解系列。实习生西娅与茉雅依次穿过博士建造的实验室走廊房间，把数据看作点，用距离、角度与阴影来理解人工智能与机器学习。遵循实验室技能（ai-lab-explainer-plain，白天的实验室、白底）以及[空间坐标讲解制作指南](docs/SPACE_COORDINATE_GUIDE.md)。

- 站点：https://adminmrobo.github.io/hilbert_space_lab/index.zh.html
- 建议先看的系列：[坐标轴上的容器——用三维地图看模型优化](https://adminmrobo.github.io/optimization_3d_map/)
- 撰文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

欧几里得篇位于独立仓库 [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7种语言），本仓库的希尔伯特篇会链接到那里。

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 欧几里得空间 · 希尔伯特空间 | — |
| 欧几里得第0篇 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 行囊检查——坐标平面·勾股定理·sin·cos，容器系列箭头对照表，最后3道检查题 | — |
| 欧几里得 ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n维房间（特征空间）· 2 点与箭头（嵌入）· 3 距离（KNN）· 4 重叠分数与角度（余弦相似度）· 5 尺子组（独热·PCA） | — |
| 欧几里得 ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 阴影（画预测线·平均）· 7 分界板（SVM）· 8 移动（增加数据）· 9 球（维数灾难）· 10 统一单位·弧与弦 · 走廊尽头的无尽房间（希尔伯特预告） | 寻找最近邻——西娅（保持原单位）vs 茉雅（统一单位）→ 茉雅胜 |
| 希尔伯特 ① | `h1_arrow_rooms.html` | 入口房间（欧几里得概要）· 1 三层箱子 · 2 曲线的重叠分数 · 3 长度·距离·直角 · 4 没有空隙的房间（√2 的洞，坡道 → 台阶）· 5 三种房间（ℝⁿ·ℓ²·L²） | — |
| 希尔伯特 ② | `h2_wave_rooms.html` | 6 尺子组 · 7 阴影 · 8 波形碎片（傅里叶，方波的凸起）· 9 勾股定理的扩展（帕塞瓦尔）· 10 应用场景（核方法房间实验） | 拟合曲线——西娅（从低频波开始）vs 茉雅（从大碎片开始）→ 茉雅胜（3：7 碎片） |
| 希尔伯特 ③ 实战 | `h3_practice_rooms.html` | 11 信号室（波形坐标·滤波，π/4）· 12 量子测量室（阴影² = 概率，25%·75%）· 13 校正室（最小二乘，(2, 3, 4) → 3）· 14 核工作室（核岭回归，σ·λ）——原始资料「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

每个页面都是单一 HTML（外部请求仅一个字体），末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩语原版及6种外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等形式，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权
- eeanimation 信息图「EUCLIDEAN SPACE 01~10」「HILBERT SPACE 01~10」「PRACTICAL HILBERT SPACE 1/4~4/4」——为用户提供的资料。本仓库未收录原图，所有示意图均仅依据构图与坐标重新绘制。原帖地址与发布日期尚未获得，记为“未确认”。
- 教育部高中数学·几何课程标准（单元名称对照）、Mikolov 等（2013）、Cortes·Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf·Smola（2002）、Vaswani 等（2017）、Nielsen·Chuang（2010）。
- 角色名、设定与插图未经版权所有者安相善许可，不得使用。

## 文件夹
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
重新构建：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ja"></a>

# hilbert_space_lab — 定規と分度器の部屋：ユークリッド空間からヒルベルト空間まで

研究室の解説シリーズ。インターンのシアとモアが、博士が作った研究室の廊下の部屋を一つずつ通り抜け、データを点として置き、距離・角度・影で人工知能・機械学習を読む方法を学びます。研究室のスキル（ai-lab-explainer-plain、昼の研究室・白い背景）と[空間座標解説の制作指針書](docs/SPACE_COORDINATE_GUIDE.md)に従っています。

- サイト：https://adminmrobo.github.io/hilbert_space_lab/index.ja.html
- 先に見るとよいシリーズ：[座標軸の上の器 — 3Dマップで見るモデル最適化](https://adminmrobo.github.io/optimization_3d_map/)
- 執筆・アン・サンソン（(株)M-Robo 代表）· [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

ユークリッド編は独立リポジトリ [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7言語）にあり、このリポジトリのヒルベルト編がそのページへリンクしています。

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | ユークリッド空間 · ヒルベルト空間 | — |
| ユークリッド0編 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 持ち物チェック — 座標平面・ピタゴラス・sin・cos、器シリーズの矢印対応表、最後の確認3問 | — |
| ユークリッド① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n次元の部屋（特徴空間）· 2 点と矢印（埋め込み）· 3 距離（KNN）· 4 重なりスコアと角度（コサイン類似度）· 5 定規セット（ワンホット・PCA） | — |
| ユークリッド② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 影（予測線を引く・平均）· 7 仕切り板（SVM）· 8 動き（データを増やす）· 9 球（次元の呪い）· 10 単位合わせ・弧と弦 · 廊下の果ての果てしない部屋（ヒルベルト予告） | 最も近い隣人探し — シア（単位のまま）対 モア（単位を合わせる）→ モアの勝ち |
| ヒルベルト① | `h1_arrow_rooms.html` | 入口の部屋（ユークリッドの要約）· 1 三重の箱 · 2 曲線の重なりスコア · 3 長さ・距離・直角 · 4 隙間のない部屋（√2の穴、スロープ→階段）· 5 三種類の部屋（ℝⁿ・ℓ²・L²） | — |
| ヒルベルト② | `h2_wave_rooms.html` | 6 定規セット · 7 影 · 8 波の断片（フーリエ、矩形波の出っ張り）· 9 ピタゴラスの拡張（パーセヴァル）· 10 使われる場所（カーネルの部屋の実験） | 曲線当て — シア（低い波から）対 モア（大きな断片から）→ モアの勝ち（3：7の断片） |
| ヒルベルト③ 実践 | `h3_practice_rooms.html` | 11 信号室（波の座標・フィルター、π/4）· 12 量子測定室（影² = 確率、25%・75%）· 13 補正室（最小二乗法、(2, 3, 4) → 3）· 14 カーネル作業室（カーネルリッジ回帰、σ・λ）— 原資料「PRACTICAL HILBERT SPACE」1/4〜4/4 | — |

すべてのページは単一のHTML（外部リクエストはフォント一つ）で、末尾に知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開いて見る |
|---|---|---|
| 한국어 | `index.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 元資料と著作権
- eeanimation のインフォグラフィック「EUCLIDEAN SPACE 01〜10」「HILBERT SPACE 01〜10」「PRACTICAL HILBERT SPACE 1/4〜4/4」——ユーザーが提供した資料です。原画はこのリポジトリに入れておらず、図は構図と座標に沿ってすべて描き直しました。元の投稿アドレス・掲載日はまだ受け取っていないため「未確認」と記しています。
- 教育部の高等学校数学・幾何教育課程（単元名の照合）、Mikolov ほか（2013）、Cortes・Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf・Smola（2002）、Vaswani ほか（2017）、Nielsen・Chuang（2010）。
- キャラクター名・設定・絵は、著作権者のアン・サンソンの許可なく使用できません。

## フォルダ
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
作り直し：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="uz"></a>

# hilbert_space_lab — Chizgʻich va transportir xonasi: Evklid fazosidan Hilbert fazosigacha

Laboratoriya izohlari seriyasi. Stajyorlar Sia va Moa doktor yaratgan laboratoriya koridoridagi xonalarni birma-bir kezib, maʼlumotlarni nuqta sifatida joylashtiradi va masofa, burchak hamda soyalar orqali sunʼiy intellekt va mashinaviy oʻqitishni qanday oʻqishni oʻrganadi. Laboratoriya koʻnikmasi (ai-lab-explainer-plain, kunduzgi laboratoriya, oq fon) va [Fazoviy koordinata izohi ishlab chiqish qoʻllanmasi](docs/SPACE_COORDINATE_GUIDE.md) asosida yaratilgan.

- Sayt: https://adminmrobo.github.io/hilbert_space_lab/index.uz.html
- Avval koʻrish tavsiya etiladigan seriya: [Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish](https://adminmrobo.github.io/optimization_3d_map/)
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Evklid qismi mustaqil omborda [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 tilda) joylashgan, bu omboridagi Hilbert qismi oʻsha sahifaga havola beradi.

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Evklid fazosi · Gilbert fazosi | — |
| Evklid 0-qism | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Sumka tekshiruvi — koordinata tekisligi, Pifagor, sin va cos, idish seriyasi strelkalari jadvali, yakuniy 3 savol | — |
| Evklid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n oʻlchovli xona (xususiyatlar fazosi) · 2 nuqta va strelka (embedding) · 3 masofa (KNN) · 4 oʻxshashlik bali va burchak (kosinus oʻxshashligi) · 5 oʻlchov toʻplami (one-hot · PCA) | — |
| Evklid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 soya (bashorat chizigʻi · oʻrtacha) · 7 boʻluvchi taxta (SVM) · 8 harakat (maʼlumotni koʻpaytirish) · 9 shar (oʻlchovlar lanati) · 10 birlikni moslash, yoy va vatar · Koridor oxiridagi cheksiz xona (Hilbert uchun ogohlantirish) | Eng yaqin qoʻshnini topish — Sia (birlik oʻzgarishsiz) va Moa (birlik moslangan) → Moa gʻalaba qozonadi |
| Hilbert ① | `h1_arrow_rooms.html` | Kirish xonasi (Evklidning qisqacha bayoni) · 1 uch qatlamli quti · 2 egri chiziqning oʻxshashlik bali · 3 uzunlik, masofa va toʻgʻri burchak · 4 boʻshliqsiz xona (√2 teshigi, qiyalik → zinapoya) · 5 uch xil xona (ℝⁿ · ℓ² · L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 oʻlchov toʻplami · 7 soya · 8 toʻlqin boʻlaklari (Furye, toʻrtburchak toʻlqinning chiqib turishi) · 9 Pifagorning kengaytmasi (Parseval) · 10 qoʻllanish joylari (yadro xonasi tajribasi) | Egri chiziqni taxminlash — Sia (past toʻlqindan) va Moa (katta boʻlakdan) → Moa gʻalaba qozonadi (3 : 7 boʻlak) |
| Hilbert ③ amaliy | `h3_practice_rooms.html` | 11 signal xonasi (toʻlqin koordinatalari, filtr, π/4) · 12 kvant oʻlchash xonasi (soya², ehtimollik, 25% va 75%) · 13 tuzatish xonasi (eng kichik kvadratlar, (2, 3, 4) → 3) · 14 yadro ish xonasi (yadro hijriy regressiyasi, σ va λ) — manba «PRACTICAL HILBERT SPACE» 1/4~4/4 | — |

Har bir sahifa bitta HTML fayl (tashqi soʻrov — bitta shrift), oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya toʻplami (`#export`) bor.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqoridagi menyusidagi 🌐 til tanlash oynasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba materiallari va mualliflik huquqi
- eeanimation infografikalari «EUCLIDEAN SPACE 01~10», «HILBERT SPACE 01~10», «PRACTICAL HILBERT SPACE 1/4~4/4» — foydalanuvchi taqdim etgan materiallar. Asl rasmlar bu omborga joylashtirilmagan, sxemalar esa faqat kompozitsiya va koordinatalar boʻyicha qayta chizilgan. Asl post manzili va sanasi hali olinmagani uchun «Nomaʼlum» deb yozilgan.
- Koreya Respublikasi Taʼlim vazirligining oʻrta maktab matematikasi va geometriya oʻquv dasturi (bob nomlarini solishtirish), Mikolov va boshqalar (2013), Cortes va Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf va Smola (2002), Vaswani va boshqalar (2017), Nielsen va Chuang (2010).
- Personaj nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

## Papka
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Qayta yaratish: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ru"></a>

# hilbert_space_lab — Комната линейки и транспортира: от евклидова пространства до гильбертова

Серия пояснений от лаборатории. Стажёрки Сия и Моа проходят комнаты в коридоре лаборатории, созданной доктором, и по одной учатся читать искусственный интеллект и машинное обучение через точки данных, расстояния, углы и тени. Следует стилю лаборатории (ai-lab-explainer-plain, дневная лаборатория, белый фон) и [Руководству по созданию пояснений о координатах пространства](docs/SPACE_COORDINATE_GUIDE.md).

- Сайт: https://adminmrobo.github.io/hilbert_space_lab/index.ru.html
- Серия, которую стоит посмотреть раньше: [Сосуды на осях координат — оптимизация моделей на 3D-карте](https://adminmrobo.github.io/optimization_3d_map/)
- Текст · Ан Сансон (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Евклидова часть находится в отдельном репозитории [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 языков), а гильбертова часть этого репозитория ведёт на её страницу.

| Часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Евклидово пространство · Гильбертово пространство | — |
| Евклид, часть 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Проверка багажа — координатная плоскость, Пифагор, sin и cos, таблица соответствия стрелок серии о сосудах, 3 итоговых вопроса | — |
| Евклид ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Комната n-мерного пространства (пространство признаков) · 2 Точка и стрелка (эмбеддинг) · 3 Расстояние (KNN) · 4 Оценка совпадения и угол (косинусное сходство) · 5 Набор линеек (one-hot · PCA) | — |
| Евклид ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Тень (проведение линии прогноза · среднее) · 7 Разделительная доска (SVM) · 8 Движение (увеличение данных) · 9 Шар (проклятие размерности) · 10 Выравнивание единиц · дуга и хорда · Бесконечный зал в конце коридора (предвосхищение Гильберта) | Поиск ближайшего соседа — Сия (единицы как есть) против Моа (единицы выровнены) → победа Моа |
| Гильберт ① | `h1_arrow_rooms.html` | Входной зал (краткий пересказ Евклида) · 1 Трёхслойная коробка · 2 Оценка совпадения кривых · 3 Длина, расстояние, прямой угол · 4 Зал без пустот (дыра √2, пандус → лестница) · 5 Три вида комнат (ℝⁿ · ℓ² · L²) | — |
| Гильберт ② | `h2_wave_rooms.html` | 6 Набор линеек · 7 Тень · 8 Кусочки волны (Фурье, выступ квадратной волны) · 9 Расширение Пифагора (Парсеваль) · 10 Где применяется (эксперимент в комнате ядер) | Подгонка кривой — Сия (сначала низкие волны) против Моа (сначала крупные куски) → победа Моа (3 : 7 кусков) |
| Гильберт ③ Практика | `h3_practice_rooms.html` | 11 Кабинет сигналов (координаты волн · фильтры, π/4) · 12 Кабинет квантовых измерений (тень² = вероятность, 25% и 75%) · 13 Кабинет калибровки (наименьшие квадраты, (2, 3, 4) → 3) · 14 Кабинет ядер (ядерная гребневая регрессия, σ и λ) — исходный материал «PRACTICAL HILBERT SPACE» 1/4–4/4 | — |

Каждая страница — один HTML-файл (внешний запрос — один шрифт). В конце есть Указатель знаний (`#kg`) и Пакет онтологии и библиографии (`#export`).

## Языки

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите в верхнем меню в окне 🌐 языка или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права
- Инфографики eeanimation «EUCLIDEAN SPACE 01–10», «HILBERT SPACE 01–10», «PRACTICAL HILBERT SPACE 1/4–4/4» — материалы, предоставленные пользователем. Оригинальные рисунки в этот репозиторий не включены; все диаграммы перерисованы заново, с сохранением только композиции и координат. Адрес и дата исходной публикации пока не получены, поэтому указано «не подтверждено».
- Школьная программа по математике и геометрии Министерства образования (сверка названий разделов), Mikolov и др. (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani и др. (2017), Nielsen·Chuang (2010).
- Имена персонажей, сеттинг и иллюстрации не могут использоваться без разрешения правообладателя Ан Сансона.

## Папка
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Пересборка: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="vi"></a>

# hilbert_space_lab — Căn phòng thước kẻ và thước đo góc: từ không gian Euclid đến không gian Hilbert

Loạt giải thích phòng thí nghiệm. Thực tập sinh Sia và Moa lần lượt đi qua các căn phòng trong hành lang do Tiến sĩ dựng, đặt dữ liệu thành các điểm và học cách đọc AI·học máy qua khoảng cách, góc và bóng. Tuân theo kỹ năng của phòng thí nghiệm (ai-lab-explainer-plain, ban ngày·nền trắng) và [Hướng dẫn soạn giải thích tọa độ không gian](docs/SPACE_COORDINATE_GUIDE.md).

- Trang: https://adminmrobo.github.io/hilbert_space_lab/index.vi.html
- Loạt nên xem trước: [Cái bát trên trục tọa độ — Tối ưu mô hình qua bản đồ 3D](https://adminmrobo.github.io/optimization_3d_map/)
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Phần Euclid nằm ở kho lưu trữ độc lập [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 ngôn ngữ), và phần Hilbert trong kho này liên kết tới trang đó.

| Phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Không gian Euclid · Không gian Hilbert | — |
| Euclid 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Kiểm tra hành trang — mặt phẳng tọa độ, Pythagoras, sin·cos, bảng ánh xạ mũi tên loạt Cái bát, 3 câu kiểm tra cuối | — |
| Euclid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Căn phòng n chiều (không gian đặc trưng) · 2 Điểm và mũi tên (embedding) · 3 Khoảng cách (KNN) · 4 Điểm chồng lấn và góc (độ tương đồng cosine) · 5 Bộ thước (one-hot·PCA) | — |
| Euclid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Bóng (kẻ đường dự đoán·trung bình) · 7 Tấm ngăn (SVM) · 8 Chuyển động (tăng dữ liệu) · 9 Quả cầu (lời nguyền chiều cao) · 10 Đồng nhất đơn vị·cung và dây · Căn phòng vô tận cuối hành lang (báo trước Hilbert) | Tìm láng giềng gần nhất — Sia (giữ nguyên đơn vị) vs Moa (đồng nhất đơn vị) → Moa thắng |
| Hilbert ① | `h1_arrow_rooms.html` | Phòng lối vào (tóm tắt Euclid) · 1 Hộp ba tầng · 2 Điểm chồng lấn của đường cong · 3 Độ dài·khoảng cách·góc vuông · 4 Căn phòng không lỗ hổng (lỗ √2, dốc → bậc thang) · 5 Ba loại phòng (ℝⁿ·ℓ²·L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 Bộ thước · 7 Bóng · 8 Mảnh sóng (Fourier, phần nhô ra của sóng vuông) · 9 Pythagoras mở rộng (Parseval) · 10 Nơi ứng dụng (thí nghiệm phòng hạt nhân) | Khớp đường cong — Sia (từ sóng tần thấp) vs Moa (từ mảnh lớn) → Moa thắng (3 : 7 mảnh) |
| Hilbert ③ Thực hành | `h3_practice_rooms.html` | 11 Phòng tín hiệu (tọa độ sóng·bộ lọc, π/4) · 12 Phòng đo lượng tử (bóng² = xác suất, 25%·75%) · 13 Phòng hiệu chỉnh (bình phương tối thiểu, (2, 3, 4) → 3) · 14 Phòng hạt nhân (hồi quy ridge hạt nhân, σ·λ) — dữ liệu gốc 「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

Mọi trang đều là một file HTML đơn (chỉ một yêu cầu ra ngoài là phông chữ), cuối trang có Chỉ mục tri thức (`#kg`) và Gói bản thể học · thư mục (`#export`).

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên trạng.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền
- Infographic của eeanimation 「EUCLIDEAN SPACE 01~10」, 「HILBERT SPACE 01~10」, 「PRACTICAL HILBERT SPACE 1/4~4/4」 — tài liệu do người dùng cung cấp. Hình gốc không đưa vào kho này; các biểu đồ đều được vẽ lại theo bố cục và tọa độ. Địa chỉ và ngày đăng bài gốc chưa nhận được nên ghi là "chưa xác nhận".
- Chương trình toán·hình học phổ thông của Bộ Giáo dục Hàn Quốc (đối chiếu tên đơn nguyên), Mikolov và cộng sự (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani và cộng sự (2017), Nielsen·Chuang (2010).
- Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

## Thư mục
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Tạo lại: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# hilbert_space_lab — 尺与量角器的房间：从欧几里得空间到希尔伯特空间

实验室讲解系列。实习生西娅与茉雅依次穿过博士建造的实验室走廊房间，把数据看作点，用距离、角度与阴影来理解人工智能与机器学习。遵循实验室技能（ai-lab-explainer-plain，白天的实验室、白底）以及[空间坐标讲解制作指南](docs/SPACE_COORDINATE_GUIDE.md)。

- 站点：https://adminmrobo.github.io/hilbert_space_lab/index.zh.html
- 建议先看的系列：[坐标轴上的容器——用三维地图看模型优化](https://adminmrobo.github.io/optimization_3d_map/)
- 撰文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

欧几里得篇位于独立仓库 [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7种语言），本仓库的希尔伯特篇会链接到那里。

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 欧几里得空间 · 希尔伯特空间 | — |
| 欧几里得第0篇 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 行囊检查——坐标平面·勾股定理·sin·cos，容器系列箭头对照表，最后3道检查题 | — |
| 欧几里得 ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n维房间（特征空间）· 2 点与箭头（嵌入）· 3 距离（KNN）· 4 重叠分数与角度（余弦相似度）· 5 尺子组（独热·PCA） | — |
| 欧几里得 ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 阴影（画预测线·平均）· 7 分界板（SVM）· 8 移动（增加数据）· 9 球（维数灾难）· 10 统一单位·弧与弦 · 走廊尽头的无尽房间（希尔伯特预告） | 寻找最近邻——西娅（保持原单位）vs 茉雅（统一单位）→ 茉雅胜 |
| 希尔伯特 ① | `h1_arrow_rooms.html` | 入口房间（欧几里得概要）· 1 三层箱子 · 2 曲线的重叠分数 · 3 长度·距离·直角 · 4 没有空隙的房间（√2 的洞，坡道 → 台阶）· 5 三种房间（ℝⁿ·ℓ²·L²） | — |
| 希尔伯特 ② | `h2_wave_rooms.html` | 6 尺子组 · 7 阴影 · 8 波形碎片（傅里叶，方波的凸起）· 9 勾股定理的扩展（帕塞瓦尔）· 10 应用场景（核方法房间实验） | 拟合曲线——西娅（从低频波开始）vs 茉雅（从大碎片开始）→ 茉雅胜（3：7 碎片） |
| 希尔伯特 ③ 实战 | `h3_practice_rooms.html` | 11 信号室（波形坐标·滤波，π/4）· 12 量子测量室（阴影² = 概率，25%·75%）· 13 校正室（最小二乘，(2, 3, 4) → 3）· 14 核工作室（核岭回归，σ·λ）——原始资料「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

每个页面都是单一 HTML（外部请求仅一个字体），末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩语原版及6种外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等形式，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权
- eeanimation 信息图「EUCLIDEAN SPACE 01~10」「HILBERT SPACE 01~10」「PRACTICAL HILBERT SPACE 1/4~4/4」——为用户提供的资料。本仓库未收录原图，所有示意图均仅依据构图与坐标重新绘制。原帖地址与发布日期尚未获得，记为“未确认”。
- 教育部高中数学·几何课程标准（单元名称对照）、Mikolov 等（2013）、Cortes·Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf·Smola（2002）、Vaswani 等（2017）、Nielsen·Chuang（2010）。
- 角色名、设定与插图未经版权所有者安相善许可，不得使用。

## 文件夹
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
重新构建：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="en"></a>

# hilbert_space_lab — The room of ruler and protractor: from Euclidean space to Hilbert space

A lab explainer series. Intern Sia and Moa pass through the rooms along the corridor of the Doctor's lab one by one, learning to read AI and machine learning through distance, angle, and shadow by placing data as points. Follows the lab skill (ai-lab-explainer-plain, daytime lab, white background) and the [Spatial coordinate explainer production guide](docs/SPACE_COORDINATE_GUIDE.md).

- Site: https://adminmrobo.github.io/hilbert_space_lab/index.en.html
- Recommended series to read first: [A bowl on the coordinate axes — model optimization through a 3D map](https://adminmrobo.github.io/optimization_3d_map/)
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

The Euclidean part lives in a standalone repository, [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 languages), and the Hilbert part in this repository links to that page.

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | Euclidean space · Hilbert space | — |
| Euclidean Part 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Bag check — coordinate plane, Pythagoras, sin/cos, the arrow correspondence table from the bowl series, and 3 final check questions | — |
| Euclidean ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 The n-dimensional room (feature space) · 2 Points and arrows (embedding) · 3 Distance (KNN) · 4 Overlap score and angle (cosine similarity) · 5 The ruler set (one-hot, PCA) | — |
| Euclidean ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Shadows (drawing prediction lines, averages) · 7 The dividing board (SVM) · 8 Movement (data augmentation) · 9 The ball (curse of dimensionality) · 10 Matching units, arcs and chords · The endless room at the end of the corridor (preview of Hilbert) | Finding the nearest neighbor — Sia (raw units) vs Moa (units matched) → Moa wins |
| Hilbert ① | `h1_arrow_rooms.html` | Entrance room (Euclidean summary) · 1 The three-layer box · 2 Overlap score of curves · 3 Length, distance, right angles · 4 The room with no gaps (the √2 hole, ramp → stairs) · 5 Three kinds of rooms (ℝⁿ, ℓ², L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 The ruler set · 7 Shadows · 8 Wave pieces (Fourier, the bumps of a square wave) · 9 Extension of Pythagoras (Parseval) · 10 Where it is used (the kernel room experiment) | Fitting a curve — Sia (start with low waves) vs Moa (start with big pieces) → Moa wins (3 : 7 pieces) |
| Hilbert ③ Practice | `h3_practice_rooms.html` | 11 Signal room (wave coordinates & filters, π/4) · 12 Quantum measurement room (shadow² = probability, 25% and 75%) · 13 Calibration room (least squares, (2, 3, 4) → 3) · 14 Kernel workroom (kernel ridge regression, σ and λ) — source "PRACTICAL HILBERT SPACE" 1/4–4/4 | — |

Every page is a single HTML file (one external request for the font), and at the end there are the knowledge index (`#kg`) and the ontology & bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you open a translation URL directly, it opens as is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source materials and copyright
- The eeanimation infographics "EUCLIDEAN SPACE 01–10", "HILBERT SPACE 01–10", and "PRACTICAL HILBERT SPACE 1/4–4/4" were supplied by the user. The original images are not included in this repository; all diagrams were redrawn following only their composition and coordinates. The original post address and date have not been received yet, so they are marked "unconfirmed".
- Korean Ministry of Education high school mathematics and geometry curriculum (unit name cross-check), Mikolov et al. (2013), Cortes & Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf & Smola (2002), Vaswani et al. (2017), Nielsen & Chuang (2010).
- The character names, settings, and illustrations cannot be used without permission from the copyright holder, Ahn Sangsun.

## Folder
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Rebuild: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="zh"></a>

# hilbert_space_lab — 尺与量角器的房间：从欧几里得空间到希尔伯特空间

实验室讲解系列。实习生西娅与茉雅依次穿过博士建造的实验室走廊房间，把数据看作点，用距离、角度与阴影来理解人工智能与机器学习。遵循实验室技能（ai-lab-explainer-plain，白天的实验室、白底）以及[空间坐标讲解制作指南](docs/SPACE_COORDINATE_GUIDE.md)。

- 站点：https://adminmrobo.github.io/hilbert_space_lab/index.zh.html
- 建议先看的系列：[坐标轴上的容器——用三维地图看模型优化](https://adminmrobo.github.io/optimization_3d_map/)
- 撰文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

欧几里得篇位于独立仓库 [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7种语言），本仓库的希尔伯特篇会链接到那里。

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 欧几里得空间 · 希尔伯特空间 | — |
| 欧几里得第0篇 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 行囊检查——坐标平面·勾股定理·sin·cos，容器系列箭头对照表，最后3道检查题 | — |
| 欧几里得 ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n维房间（特征空间）· 2 点与箭头（嵌入）· 3 距离（KNN）· 4 重叠分数与角度（余弦相似度）· 5 尺子组（独热·PCA） | — |
| 欧几里得 ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 阴影（画预测线·平均）· 7 分界板（SVM）· 8 移动（增加数据）· 9 球（维数灾难）· 10 统一单位·弧与弦 · 走廊尽头的无尽房间（希尔伯特预告） | 寻找最近邻——西娅（保持原单位）vs 茉雅（统一单位）→ 茉雅胜 |
| 希尔伯特 ① | `h1_arrow_rooms.html` | 入口房间（欧几里得概要）· 1 三层箱子 · 2 曲线的重叠分数 · 3 长度·距离·直角 · 4 没有空隙的房间（√2 的洞，坡道 → 台阶）· 5 三种房间（ℝⁿ·ℓ²·L²） | — |
| 希尔伯特 ② | `h2_wave_rooms.html` | 6 尺子组 · 7 阴影 · 8 波形碎片（傅里叶，方波的凸起）· 9 勾股定理的扩展（帕塞瓦尔）· 10 应用场景（核方法房间实验） | 拟合曲线——西娅（从低频波开始）vs 茉雅（从大碎片开始）→ 茉雅胜（3：7 碎片） |
| 希尔伯特 ③ 实战 | `h3_practice_rooms.html` | 11 信号室（波形坐标·滤波，π/4）· 12 量子测量室（阴影² = 概率，25%·75%）· 13 校正室（最小二乘，(2, 3, 4) → 3）· 14 核工作室（核岭回归，σ·λ）——原始资料「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

每个页面都是单一 HTML（外部请求仅一个字体），末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩语原版及6种外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等形式，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权
- eeanimation 信息图「EUCLIDEAN SPACE 01~10」「HILBERT SPACE 01~10」「PRACTICAL HILBERT SPACE 1/4~4/4」——为用户提供的资料。本仓库未收录原图，所有示意图均仅依据构图与坐标重新绘制。原帖地址与发布日期尚未获得，记为“未确认”。
- 教育部高中数学·几何课程标准（单元名称对照）、Mikolov 等（2013）、Cortes·Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf·Smola（2002）、Vaswani 等（2017）、Nielsen·Chuang（2010）。
- 角色名、设定与插图未经版权所有者安相善许可，不得使用。

## 文件夹
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
重新构建：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ja"></a>

# hilbert_space_lab — 定規と分度器の部屋：ユークリッド空間からヒルベルト空間まで

研究室の解説シリーズ。インターンのシアとモアが、博士が作った研究室の廊下の部屋を一つずつ通り抜け、データを点として置き、距離・角度・影で人工知能・機械学習を読む方法を学びます。研究室のスキル（ai-lab-explainer-plain、昼の研究室・白い背景）と[空間座標解説の制作指針書](docs/SPACE_COORDINATE_GUIDE.md)に従っています。

- サイト：https://adminmrobo.github.io/hilbert_space_lab/index.ja.html
- 先に見るとよいシリーズ：[座標軸の上の器 — 3Dマップで見るモデル最適化](https://adminmrobo.github.io/optimization_3d_map/)
- 執筆・アン・サンソン（(株)M-Robo 代表）· [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

ユークリッド編は独立リポジトリ [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7言語）にあり、このリポジトリのヒルベルト編がそのページへリンクしています。

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | ユークリッド空間 · ヒルベルト空間 | — |
| ユークリッド0編 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 持ち物チェック — 座標平面・ピタゴラス・sin・cos、器シリーズの矢印対応表、最後の確認3問 | — |
| ユークリッド① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n次元の部屋（特徴空間）· 2 点と矢印（埋め込み）· 3 距離（KNN）· 4 重なりスコアと角度（コサイン類似度）· 5 定規セット（ワンホット・PCA） | — |
| ユークリッド② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 影（予測線を引く・平均）· 7 仕切り板（SVM）· 8 動き（データを増やす）· 9 球（次元の呪い）· 10 単位合わせ・弧と弦 · 廊下の果ての果てしない部屋（ヒルベルト予告） | 最も近い隣人探し — シア（単位のまま）対 モア（単位を合わせる）→ モアの勝ち |
| ヒルベルト① | `h1_arrow_rooms.html` | 入口の部屋（ユークリッドの要約）· 1 三重の箱 · 2 曲線の重なりスコア · 3 長さ・距離・直角 · 4 隙間のない部屋（√2の穴、スロープ→階段）· 5 三種類の部屋（ℝⁿ・ℓ²・L²） | — |
| ヒルベルト② | `h2_wave_rooms.html` | 6 定規セット · 7 影 · 8 波の断片（フーリエ、矩形波の出っ張り）· 9 ピタゴラスの拡張（パーセヴァル）· 10 使われる場所（カーネルの部屋の実験） | 曲線当て — シア（低い波から）対 モア（大きな断片から）→ モアの勝ち（3：7の断片） |
| ヒルベルト③ 実践 | `h3_practice_rooms.html` | 11 信号室（波の座標・フィルター、π/4）· 12 量子測定室（影² = 確率、25%・75%）· 13 補正室（最小二乗法、(2, 3, 4) → 3）· 14 カーネル作業室（カーネルリッジ回帰、σ・λ）— 原資料「PRACTICAL HILBERT SPACE」1/4〜4/4 | — |

すべてのページは単一のHTML（外部リクエストはフォント一つ）で、末尾に知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開いて見る |
|---|---|---|
| 한국어 | `index.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 元資料と著作権
- eeanimation のインフォグラフィック「EUCLIDEAN SPACE 01〜10」「HILBERT SPACE 01〜10」「PRACTICAL HILBERT SPACE 1/4〜4/4」——ユーザーが提供した資料です。原画はこのリポジトリに入れておらず、図は構図と座標に沿ってすべて描き直しました。元の投稿アドレス・掲載日はまだ受け取っていないため「未確認」と記しています。
- 教育部の高等学校数学・幾何教育課程（単元名の照合）、Mikolov ほか（2013）、Cortes・Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf・Smola（2002）、Vaswani ほか（2017）、Nielsen・Chuang（2010）。
- キャラクター名・設定・絵は、著作権者のアン・サンソンの許可なく使用できません。

## フォルダ
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
作り直し：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="uz"></a>

# hilbert_space_lab — Chizgʻich va transportir xonasi: Evklid fazosidan Hilbert fazosigacha

Laboratoriya izohlari seriyasi. Stajyorlar Sia va Moa doktor yaratgan laboratoriya koridoridagi xonalarni birma-bir kezib, maʼlumotlarni nuqta sifatida joylashtiradi va masofa, burchak hamda soyalar orqali sunʼiy intellekt va mashinaviy oʻqitishni qanday oʻqishni oʻrganadi. Laboratoriya koʻnikmasi (ai-lab-explainer-plain, kunduzgi laboratoriya, oq fon) va [Fazoviy koordinata izohi ishlab chiqish qoʻllanmasi](docs/SPACE_COORDINATE_GUIDE.md) asosida yaratilgan.

- Sayt: https://adminmrobo.github.io/hilbert_space_lab/index.uz.html
- Avval koʻrish tavsiya etiladigan seriya: [Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish](https://adminmrobo.github.io/optimization_3d_map/)
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Evklid qismi mustaqil omborda [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 tilda) joylashgan, bu omboridagi Hilbert qismi oʻsha sahifaga havola beradi.

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Evklid fazosi · Gilbert fazosi | — |
| Evklid 0-qism | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Sumka tekshiruvi — koordinata tekisligi, Pifagor, sin va cos, idish seriyasi strelkalari jadvali, yakuniy 3 savol | — |
| Evklid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n oʻlchovli xona (xususiyatlar fazosi) · 2 nuqta va strelka (embedding) · 3 masofa (KNN) · 4 oʻxshashlik bali va burchak (kosinus oʻxshashligi) · 5 oʻlchov toʻplami (one-hot · PCA) | — |
| Evklid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 soya (bashorat chizigʻi · oʻrtacha) · 7 boʻluvchi taxta (SVM) · 8 harakat (maʼlumotni koʻpaytirish) · 9 shar (oʻlchovlar lanati) · 10 birlikni moslash, yoy va vatar · Koridor oxiridagi cheksiz xona (Hilbert uchun ogohlantirish) | Eng yaqin qoʻshnini topish — Sia (birlik oʻzgarishsiz) va Moa (birlik moslangan) → Moa gʻalaba qozonadi |
| Hilbert ① | `h1_arrow_rooms.html` | Kirish xonasi (Evklidning qisqacha bayoni) · 1 uch qatlamli quti · 2 egri chiziqning oʻxshashlik bali · 3 uzunlik, masofa va toʻgʻri burchak · 4 boʻshliqsiz xona (√2 teshigi, qiyalik → zinapoya) · 5 uch xil xona (ℝⁿ · ℓ² · L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 oʻlchov toʻplami · 7 soya · 8 toʻlqin boʻlaklari (Furye, toʻrtburchak toʻlqinning chiqib turishi) · 9 Pifagorning kengaytmasi (Parseval) · 10 qoʻllanish joylari (yadro xonasi tajribasi) | Egri chiziqni taxminlash — Sia (past toʻlqindan) va Moa (katta boʻlakdan) → Moa gʻalaba qozonadi (3 : 7 boʻlak) |
| Hilbert ③ amaliy | `h3_practice_rooms.html` | 11 signal xonasi (toʻlqin koordinatalari, filtr, π/4) · 12 kvant oʻlchash xonasi (soya², ehtimollik, 25% va 75%) · 13 tuzatish xonasi (eng kichik kvadratlar, (2, 3, 4) → 3) · 14 yadro ish xonasi (yadro hijriy regressiyasi, σ va λ) — manba «PRACTICAL HILBERT SPACE» 1/4~4/4 | — |

Har bir sahifa bitta HTML fayl (tashqi soʻrov — bitta shrift), oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya toʻplami (`#export`) bor.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqoridagi menyusidagi 🌐 til tanlash oynasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba materiallari va mualliflik huquqi
- eeanimation infografikalari «EUCLIDEAN SPACE 01~10», «HILBERT SPACE 01~10», «PRACTICAL HILBERT SPACE 1/4~4/4» — foydalanuvchi taqdim etgan materiallar. Asl rasmlar bu omborga joylashtirilmagan, sxemalar esa faqat kompozitsiya va koordinatalar boʻyicha qayta chizilgan. Asl post manzili va sanasi hali olinmagani uchun «Nomaʼlum» deb yozilgan.
- Koreya Respublikasi Taʼlim vazirligining oʻrta maktab matematikasi va geometriya oʻquv dasturi (bob nomlarini solishtirish), Mikolov va boshqalar (2013), Cortes va Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf va Smola (2002), Vaswani va boshqalar (2017), Nielsen va Chuang (2010).
- Personaj nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

## Papka
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Qayta yaratish: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ru"></a>

# hilbert_space_lab — Комната линейки и транспортира: от евклидова пространства до гильбертова

Серия пояснений от лаборатории. Стажёрки Сия и Моа проходят комнаты в коридоре лаборатории, созданной доктором, и по одной учатся читать искусственный интеллект и машинное обучение через точки данных, расстояния, углы и тени. Следует стилю лаборатории (ai-lab-explainer-plain, дневная лаборатория, белый фон) и [Руководству по созданию пояснений о координатах пространства](docs/SPACE_COORDINATE_GUIDE.md).

- Сайт: https://adminmrobo.github.io/hilbert_space_lab/index.ru.html
- Серия, которую стоит посмотреть раньше: [Сосуды на осях координат — оптимизация моделей на 3D-карте](https://adminmrobo.github.io/optimization_3d_map/)
- Текст · Ан Сансон (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Евклидова часть находится в отдельном репозитории [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 языков), а гильбертова часть этого репозитория ведёт на её страницу.

| Часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Евклидово пространство · Гильбертово пространство | — |
| Евклид, часть 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Проверка багажа — координатная плоскость, Пифагор, sin и cos, таблица соответствия стрелок серии о сосудах, 3 итоговых вопроса | — |
| Евклид ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Комната n-мерного пространства (пространство признаков) · 2 Точка и стрелка (эмбеддинг) · 3 Расстояние (KNN) · 4 Оценка совпадения и угол (косинусное сходство) · 5 Набор линеек (one-hot · PCA) | — |
| Евклид ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Тень (проведение линии прогноза · среднее) · 7 Разделительная доска (SVM) · 8 Движение (увеличение данных) · 9 Шар (проклятие размерности) · 10 Выравнивание единиц · дуга и хорда · Бесконечный зал в конце коридора (предвосхищение Гильберта) | Поиск ближайшего соседа — Сия (единицы как есть) против Моа (единицы выровнены) → победа Моа |
| Гильберт ① | `h1_arrow_rooms.html` | Входной зал (краткий пересказ Евклида) · 1 Трёхслойная коробка · 2 Оценка совпадения кривых · 3 Длина, расстояние, прямой угол · 4 Зал без пустот (дыра √2, пандус → лестница) · 5 Три вида комнат (ℝⁿ · ℓ² · L²) | — |
| Гильберт ② | `h2_wave_rooms.html` | 6 Набор линеек · 7 Тень · 8 Кусочки волны (Фурье, выступ квадратной волны) · 9 Расширение Пифагора (Парсеваль) · 10 Где применяется (эксперимент в комнате ядер) | Подгонка кривой — Сия (сначала низкие волны) против Моа (сначала крупные куски) → победа Моа (3 : 7 кусков) |
| Гильберт ③ Практика | `h3_practice_rooms.html` | 11 Кабинет сигналов (координаты волн · фильтры, π/4) · 12 Кабинет квантовых измерений (тень² = вероятность, 25% и 75%) · 13 Кабинет калибровки (наименьшие квадраты, (2, 3, 4) → 3) · 14 Кабинет ядер (ядерная гребневая регрессия, σ и λ) — исходный материал «PRACTICAL HILBERT SPACE» 1/4–4/4 | — |

Каждая страница — один HTML-файл (внешний запрос — один шрифт). В конце есть Указатель знаний (`#kg`) и Пакет онтологии и библиографии (`#export`).

## Языки

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите в верхнем меню в окне 🌐 языка или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права
- Инфографики eeanimation «EUCLIDEAN SPACE 01–10», «HILBERT SPACE 01–10», «PRACTICAL HILBERT SPACE 1/4–4/4» — материалы, предоставленные пользователем. Оригинальные рисунки в этот репозиторий не включены; все диаграммы перерисованы заново, с сохранением только композиции и координат. Адрес и дата исходной публикации пока не получены, поэтому указано «не подтверждено».
- Школьная программа по математике и геометрии Министерства образования (сверка названий разделов), Mikolov и др. (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani и др. (2017), Nielsen·Chuang (2010).
- Имена персонажей, сеттинг и иллюстрации не могут использоваться без разрешения правообладателя Ан Сансона.

## Папка
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Пересборка: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="vi"></a>

# hilbert_space_lab — Căn phòng thước kẻ và thước đo góc: từ không gian Euclid đến không gian Hilbert

Loạt giải thích phòng thí nghiệm. Thực tập sinh Sia và Moa lần lượt đi qua các căn phòng trong hành lang do Tiến sĩ dựng, đặt dữ liệu thành các điểm và học cách đọc AI·học máy qua khoảng cách, góc và bóng. Tuân theo kỹ năng của phòng thí nghiệm (ai-lab-explainer-plain, ban ngày·nền trắng) và [Hướng dẫn soạn giải thích tọa độ không gian](docs/SPACE_COORDINATE_GUIDE.md).

- Trang: https://adminmrobo.github.io/hilbert_space_lab/index.vi.html
- Loạt nên xem trước: [Cái bát trên trục tọa độ — Tối ưu mô hình qua bản đồ 3D](https://adminmrobo.github.io/optimization_3d_map/)
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Phần Euclid nằm ở kho lưu trữ độc lập [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 ngôn ngữ), và phần Hilbert trong kho này liên kết tới trang đó.

| Phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Không gian Euclid · Không gian Hilbert | — |
| Euclid 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Kiểm tra hành trang — mặt phẳng tọa độ, Pythagoras, sin·cos, bảng ánh xạ mũi tên loạt Cái bát, 3 câu kiểm tra cuối | — |
| Euclid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Căn phòng n chiều (không gian đặc trưng) · 2 Điểm và mũi tên (embedding) · 3 Khoảng cách (KNN) · 4 Điểm chồng lấn và góc (độ tương đồng cosine) · 5 Bộ thước (one-hot·PCA) | — |
| Euclid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Bóng (kẻ đường dự đoán·trung bình) · 7 Tấm ngăn (SVM) · 8 Chuyển động (tăng dữ liệu) · 9 Quả cầu (lời nguyền chiều cao) · 10 Đồng nhất đơn vị·cung và dây · Căn phòng vô tận cuối hành lang (báo trước Hilbert) | Tìm láng giềng gần nhất — Sia (giữ nguyên đơn vị) vs Moa (đồng nhất đơn vị) → Moa thắng |
| Hilbert ① | `h1_arrow_rooms.html` | Phòng lối vào (tóm tắt Euclid) · 1 Hộp ba tầng · 2 Điểm chồng lấn của đường cong · 3 Độ dài·khoảng cách·góc vuông · 4 Căn phòng không lỗ hổng (lỗ √2, dốc → bậc thang) · 5 Ba loại phòng (ℝⁿ·ℓ²·L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 Bộ thước · 7 Bóng · 8 Mảnh sóng (Fourier, phần nhô ra của sóng vuông) · 9 Pythagoras mở rộng (Parseval) · 10 Nơi ứng dụng (thí nghiệm phòng hạt nhân) | Khớp đường cong — Sia (từ sóng tần thấp) vs Moa (từ mảnh lớn) → Moa thắng (3 : 7 mảnh) |
| Hilbert ③ Thực hành | `h3_practice_rooms.html` | 11 Phòng tín hiệu (tọa độ sóng·bộ lọc, π/4) · 12 Phòng đo lượng tử (bóng² = xác suất, 25%·75%) · 13 Phòng hiệu chỉnh (bình phương tối thiểu, (2, 3, 4) → 3) · 14 Phòng hạt nhân (hồi quy ridge hạt nhân, σ·λ) — dữ liệu gốc 「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

Mọi trang đều là một file HTML đơn (chỉ một yêu cầu ra ngoài là phông chữ), cuối trang có Chỉ mục tri thức (`#kg`) và Gói bản thể học · thư mục (`#export`).

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên trạng.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền
- Infographic của eeanimation 「EUCLIDEAN SPACE 01~10」, 「HILBERT SPACE 01~10」, 「PRACTICAL HILBERT SPACE 1/4~4/4」 — tài liệu do người dùng cung cấp. Hình gốc không đưa vào kho này; các biểu đồ đều được vẽ lại theo bố cục và tọa độ. Địa chỉ và ngày đăng bài gốc chưa nhận được nên ghi là "chưa xác nhận".
- Chương trình toán·hình học phổ thông của Bộ Giáo dục Hàn Quốc (đối chiếu tên đơn nguyên), Mikolov và cộng sự (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani và cộng sự (2017), Nielsen·Chuang (2010).
- Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

## Thư mục
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Tạo lại: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# hilbert_space_lab — 定規と分度器の部屋：ユークリッド空間からヒルベルト空間まで

研究室の解説シリーズ。インターンのシアとモアが、博士が作った研究室の廊下の部屋を一つずつ通り抜け、データを点として置き、距離・角度・影で人工知能・機械学習を読む方法を学びます。研究室のスキル（ai-lab-explainer-plain、昼の研究室・白い背景）と[空間座標解説の制作指針書](docs/SPACE_COORDINATE_GUIDE.md)に従っています。

- サイト：https://adminmrobo.github.io/hilbert_space_lab/index.ja.html
- 先に見るとよいシリーズ：[座標軸の上の器 — 3Dマップで見るモデル最適化](https://adminmrobo.github.io/optimization_3d_map/)
- 執筆・アン・サンソン（(株)M-Robo 代表）· [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

ユークリッド編は独立リポジトリ [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7言語）にあり、このリポジトリのヒルベルト編がそのページへリンクしています。

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | ユークリッド空間 · ヒルベルト空間 | — |
| ユークリッド0編 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 持ち物チェック — 座標平面・ピタゴラス・sin・cos、器シリーズの矢印対応表、最後の確認3問 | — |
| ユークリッド① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n次元の部屋（特徴空間）· 2 点と矢印（埋め込み）· 3 距離（KNN）· 4 重なりスコアと角度（コサイン類似度）· 5 定規セット（ワンホット・PCA） | — |
| ユークリッド② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 影（予測線を引く・平均）· 7 仕切り板（SVM）· 8 動き（データを増やす）· 9 球（次元の呪い）· 10 単位合わせ・弧と弦 · 廊下の果ての果てしない部屋（ヒルベルト予告） | 最も近い隣人探し — シア（単位のまま）対 モア（単位を合わせる）→ モアの勝ち |
| ヒルベルト① | `h1_arrow_rooms.html` | 入口の部屋（ユークリッドの要約）· 1 三重の箱 · 2 曲線の重なりスコア · 3 長さ・距離・直角 · 4 隙間のない部屋（√2の穴、スロープ→階段）· 5 三種類の部屋（ℝⁿ・ℓ²・L²） | — |
| ヒルベルト② | `h2_wave_rooms.html` | 6 定規セット · 7 影 · 8 波の断片（フーリエ、矩形波の出っ張り）· 9 ピタゴラスの拡張（パーセヴァル）· 10 使われる場所（カーネルの部屋の実験） | 曲線当て — シア（低い波から）対 モア（大きな断片から）→ モアの勝ち（3：7の断片） |
| ヒルベルト③ 実践 | `h3_practice_rooms.html` | 11 信号室（波の座標・フィルター、π/4）· 12 量子測定室（影² = 確率、25%・75%）· 13 補正室（最小二乗法、(2, 3, 4) → 3）· 14 カーネル作業室（カーネルリッジ回帰、σ・λ）— 原資料「PRACTICAL HILBERT SPACE」1/4〜4/4 | — |

すべてのページは単一のHTML（外部リクエストはフォント一つ）で、末尾に知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開いて見る |
|---|---|---|
| 한국어 | `index.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 元資料と著作権
- eeanimation のインフォグラフィック「EUCLIDEAN SPACE 01〜10」「HILBERT SPACE 01〜10」「PRACTICAL HILBERT SPACE 1/4〜4/4」——ユーザーが提供した資料です。原画はこのリポジトリに入れておらず、図は構図と座標に沿ってすべて描き直しました。元の投稿アドレス・掲載日はまだ受け取っていないため「未確認」と記しています。
- 教育部の高等学校数学・幾何教育課程（単元名の照合）、Mikolov ほか（2013）、Cortes・Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf・Smola（2002）、Vaswani ほか（2017）、Nielsen・Chuang（2010）。
- キャラクター名・設定・絵は、著作権者のアン・サンソンの許可なく使用できません。

## フォルダ
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
作り直し：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="en"></a>

# hilbert_space_lab — The room of ruler and protractor: from Euclidean space to Hilbert space

A lab explainer series. Intern Sia and Moa pass through the rooms along the corridor of the Doctor's lab one by one, learning to read AI and machine learning through distance, angle, and shadow by placing data as points. Follows the lab skill (ai-lab-explainer-plain, daytime lab, white background) and the [Spatial coordinate explainer production guide](docs/SPACE_COORDINATE_GUIDE.md).

- Site: https://adminmrobo.github.io/hilbert_space_lab/index.en.html
- Recommended series to read first: [A bowl on the coordinate axes — model optimization through a 3D map](https://adminmrobo.github.io/optimization_3d_map/)
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

The Euclidean part lives in a standalone repository, [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 languages), and the Hilbert part in this repository links to that page.

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | Euclidean space · Hilbert space | — |
| Euclidean Part 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Bag check — coordinate plane, Pythagoras, sin/cos, the arrow correspondence table from the bowl series, and 3 final check questions | — |
| Euclidean ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 The n-dimensional room (feature space) · 2 Points and arrows (embedding) · 3 Distance (KNN) · 4 Overlap score and angle (cosine similarity) · 5 The ruler set (one-hot, PCA) | — |
| Euclidean ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Shadows (drawing prediction lines, averages) · 7 The dividing board (SVM) · 8 Movement (data augmentation) · 9 The ball (curse of dimensionality) · 10 Matching units, arcs and chords · The endless room at the end of the corridor (preview of Hilbert) | Finding the nearest neighbor — Sia (raw units) vs Moa (units matched) → Moa wins |
| Hilbert ① | `h1_arrow_rooms.html` | Entrance room (Euclidean summary) · 1 The three-layer box · 2 Overlap score of curves · 3 Length, distance, right angles · 4 The room with no gaps (the √2 hole, ramp → stairs) · 5 Three kinds of rooms (ℝⁿ, ℓ², L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 The ruler set · 7 Shadows · 8 Wave pieces (Fourier, the bumps of a square wave) · 9 Extension of Pythagoras (Parseval) · 10 Where it is used (the kernel room experiment) | Fitting a curve — Sia (start with low waves) vs Moa (start with big pieces) → Moa wins (3 : 7 pieces) |
| Hilbert ③ Practice | `h3_practice_rooms.html` | 11 Signal room (wave coordinates & filters, π/4) · 12 Quantum measurement room (shadow² = probability, 25% and 75%) · 13 Calibration room (least squares, (2, 3, 4) → 3) · 14 Kernel workroom (kernel ridge regression, σ and λ) — source "PRACTICAL HILBERT SPACE" 1/4–4/4 | — |

Every page is a single HTML file (one external request for the font), and at the end there are the knowledge index (`#kg`) and the ontology & bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you open a translation URL directly, it opens as is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source materials and copyright
- The eeanimation infographics "EUCLIDEAN SPACE 01–10", "HILBERT SPACE 01–10", and "PRACTICAL HILBERT SPACE 1/4–4/4" were supplied by the user. The original images are not included in this repository; all diagrams were redrawn following only their composition and coordinates. The original post address and date have not been received yet, so they are marked "unconfirmed".
- Korean Ministry of Education high school mathematics and geometry curriculum (unit name cross-check), Mikolov et al. (2013), Cortes & Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf & Smola (2002), Vaswani et al. (2017), Nielsen & Chuang (2010).
- The character names, settings, and illustrations cannot be used without permission from the copyright holder, Ahn Sangsun.

## Folder
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Rebuild: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="zh"></a>

# hilbert_space_lab — 尺与量角器的房间：从欧几里得空间到希尔伯特空间

实验室讲解系列。实习生西娅与茉雅依次穿过博士建造的实验室走廊房间，把数据看作点，用距离、角度与阴影来理解人工智能与机器学习。遵循实验室技能（ai-lab-explainer-plain，白天的实验室、白底）以及[空间坐标讲解制作指南](docs/SPACE_COORDINATE_GUIDE.md)。

- 站点：https://adminmrobo.github.io/hilbert_space_lab/index.zh.html
- 建议先看的系列：[坐标轴上的容器——用三维地图看模型优化](https://adminmrobo.github.io/optimization_3d_map/)
- 撰文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

欧几里得篇位于独立仓库 [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7种语言），本仓库的希尔伯特篇会链接到那里。

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 欧几里得空间 · 希尔伯特空间 | — |
| 欧几里得第0篇 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 行囊检查——坐标平面·勾股定理·sin·cos，容器系列箭头对照表，最后3道检查题 | — |
| 欧几里得 ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n维房间（特征空间）· 2 点与箭头（嵌入）· 3 距离（KNN）· 4 重叠分数与角度（余弦相似度）· 5 尺子组（独热·PCA） | — |
| 欧几里得 ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 阴影（画预测线·平均）· 7 分界板（SVM）· 8 移动（增加数据）· 9 球（维数灾难）· 10 统一单位·弧与弦 · 走廊尽头的无尽房间（希尔伯特预告） | 寻找最近邻——西娅（保持原单位）vs 茉雅（统一单位）→ 茉雅胜 |
| 希尔伯特 ① | `h1_arrow_rooms.html` | 入口房间（欧几里得概要）· 1 三层箱子 · 2 曲线的重叠分数 · 3 长度·距离·直角 · 4 没有空隙的房间（√2 的洞，坡道 → 台阶）· 5 三种房间（ℝⁿ·ℓ²·L²） | — |
| 希尔伯特 ② | `h2_wave_rooms.html` | 6 尺子组 · 7 阴影 · 8 波形碎片（傅里叶，方波的凸起）· 9 勾股定理的扩展（帕塞瓦尔）· 10 应用场景（核方法房间实验） | 拟合曲线——西娅（从低频波开始）vs 茉雅（从大碎片开始）→ 茉雅胜（3：7 碎片） |
| 希尔伯特 ③ 实战 | `h3_practice_rooms.html` | 11 信号室（波形坐标·滤波，π/4）· 12 量子测量室（阴影² = 概率，25%·75%）· 13 校正室（最小二乘，(2, 3, 4) → 3）· 14 核工作室（核岭回归，σ·λ）——原始资料「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

每个页面都是单一 HTML（外部请求仅一个字体），末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩语原版及6种外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等形式，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权
- eeanimation 信息图「EUCLIDEAN SPACE 01~10」「HILBERT SPACE 01~10」「PRACTICAL HILBERT SPACE 1/4~4/4」——为用户提供的资料。本仓库未收录原图，所有示意图均仅依据构图与坐标重新绘制。原帖地址与发布日期尚未获得，记为“未确认”。
- 教育部高中数学·几何课程标准（单元名称对照）、Mikolov 等（2013）、Cortes·Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf·Smola（2002）、Vaswani 等（2017）、Nielsen·Chuang（2010）。
- 角色名、设定与插图未经版权所有者安相善许可，不得使用。

## 文件夹
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
重新构建：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ja"></a>

# hilbert_space_lab — 定規と分度器の部屋：ユークリッド空間からヒルベルト空間まで

研究室の解説シリーズ。インターンのシアとモアが、博士が作った研究室の廊下の部屋を一つずつ通り抜け、データを点として置き、距離・角度・影で人工知能・機械学習を読む方法を学びます。研究室のスキル（ai-lab-explainer-plain、昼の研究室・白い背景）と[空間座標解説の制作指針書](docs/SPACE_COORDINATE_GUIDE.md)に従っています。

- サイト：https://adminmrobo.github.io/hilbert_space_lab/index.ja.html
- 先に見るとよいシリーズ：[座標軸の上の器 — 3Dマップで見るモデル最適化](https://adminmrobo.github.io/optimization_3d_map/)
- 執筆・アン・サンソン（(株)M-Robo 代表）· [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

ユークリッド編は独立リポジトリ [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7言語）にあり、このリポジトリのヒルベルト編がそのページへリンクしています。

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | ユークリッド空間 · ヒルベルト空間 | — |
| ユークリッド0編 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 持ち物チェック — 座標平面・ピタゴラス・sin・cos、器シリーズの矢印対応表、最後の確認3問 | — |
| ユークリッド① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n次元の部屋（特徴空間）· 2 点と矢印（埋め込み）· 3 距離（KNN）· 4 重なりスコアと角度（コサイン類似度）· 5 定規セット（ワンホット・PCA） | — |
| ユークリッド② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 影（予測線を引く・平均）· 7 仕切り板（SVM）· 8 動き（データを増やす）· 9 球（次元の呪い）· 10 単位合わせ・弧と弦 · 廊下の果ての果てしない部屋（ヒルベルト予告） | 最も近い隣人探し — シア（単位のまま）対 モア（単位を合わせる）→ モアの勝ち |
| ヒルベルト① | `h1_arrow_rooms.html` | 入口の部屋（ユークリッドの要約）· 1 三重の箱 · 2 曲線の重なりスコア · 3 長さ・距離・直角 · 4 隙間のない部屋（√2の穴、スロープ→階段）· 5 三種類の部屋（ℝⁿ・ℓ²・L²） | — |
| ヒルベルト② | `h2_wave_rooms.html` | 6 定規セット · 7 影 · 8 波の断片（フーリエ、矩形波の出っ張り）· 9 ピタゴラスの拡張（パーセヴァル）· 10 使われる場所（カーネルの部屋の実験） | 曲線当て — シア（低い波から）対 モア（大きな断片から）→ モアの勝ち（3：7の断片） |
| ヒルベルト③ 実践 | `h3_practice_rooms.html` | 11 信号室（波の座標・フィルター、π/4）· 12 量子測定室（影² = 確率、25%・75%）· 13 補正室（最小二乗法、(2, 3, 4) → 3）· 14 カーネル作業室（カーネルリッジ回帰、σ・λ）— 原資料「PRACTICAL HILBERT SPACE」1/4〜4/4 | — |

すべてのページは単一のHTML（外部リクエストはフォント一つ）で、末尾に知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開いて見る |
|---|---|---|
| 한국어 | `index.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 元資料と著作権
- eeanimation のインフォグラフィック「EUCLIDEAN SPACE 01〜10」「HILBERT SPACE 01〜10」「PRACTICAL HILBERT SPACE 1/4〜4/4」——ユーザーが提供した資料です。原画はこのリポジトリに入れておらず、図は構図と座標に沿ってすべて描き直しました。元の投稿アドレス・掲載日はまだ受け取っていないため「未確認」と記しています。
- 教育部の高等学校数学・幾何教育課程（単元名の照合）、Mikolov ほか（2013）、Cortes・Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf・Smola（2002）、Vaswani ほか（2017）、Nielsen・Chuang（2010）。
- キャラクター名・設定・絵は、著作権者のアン・サンソンの許可なく使用できません。

## フォルダ
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
作り直し：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="uz"></a>

# hilbert_space_lab — Chizgʻich va transportir xonasi: Evklid fazosidan Hilbert fazosigacha

Laboratoriya izohlari seriyasi. Stajyorlar Sia va Moa doktor yaratgan laboratoriya koridoridagi xonalarni birma-bir kezib, maʼlumotlarni nuqta sifatida joylashtiradi va masofa, burchak hamda soyalar orqali sunʼiy intellekt va mashinaviy oʻqitishni qanday oʻqishni oʻrganadi. Laboratoriya koʻnikmasi (ai-lab-explainer-plain, kunduzgi laboratoriya, oq fon) va [Fazoviy koordinata izohi ishlab chiqish qoʻllanmasi](docs/SPACE_COORDINATE_GUIDE.md) asosida yaratilgan.

- Sayt: https://adminmrobo.github.io/hilbert_space_lab/index.uz.html
- Avval koʻrish tavsiya etiladigan seriya: [Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish](https://adminmrobo.github.io/optimization_3d_map/)
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Evklid qismi mustaqil omborda [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 tilda) joylashgan, bu omboridagi Hilbert qismi oʻsha sahifaga havola beradi.

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Evklid fazosi · Gilbert fazosi | — |
| Evklid 0-qism | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Sumka tekshiruvi — koordinata tekisligi, Pifagor, sin va cos, idish seriyasi strelkalari jadvali, yakuniy 3 savol | — |
| Evklid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n oʻlchovli xona (xususiyatlar fazosi) · 2 nuqta va strelka (embedding) · 3 masofa (KNN) · 4 oʻxshashlik bali va burchak (kosinus oʻxshashligi) · 5 oʻlchov toʻplami (one-hot · PCA) | — |
| Evklid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 soya (bashorat chizigʻi · oʻrtacha) · 7 boʻluvchi taxta (SVM) · 8 harakat (maʼlumotni koʻpaytirish) · 9 shar (oʻlchovlar lanati) · 10 birlikni moslash, yoy va vatar · Koridor oxiridagi cheksiz xona (Hilbert uchun ogohlantirish) | Eng yaqin qoʻshnini topish — Sia (birlik oʻzgarishsiz) va Moa (birlik moslangan) → Moa gʻalaba qozonadi |
| Hilbert ① | `h1_arrow_rooms.html` | Kirish xonasi (Evklidning qisqacha bayoni) · 1 uch qatlamli quti · 2 egri chiziqning oʻxshashlik bali · 3 uzunlik, masofa va toʻgʻri burchak · 4 boʻshliqsiz xona (√2 teshigi, qiyalik → zinapoya) · 5 uch xil xona (ℝⁿ · ℓ² · L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 oʻlchov toʻplami · 7 soya · 8 toʻlqin boʻlaklari (Furye, toʻrtburchak toʻlqinning chiqib turishi) · 9 Pifagorning kengaytmasi (Parseval) · 10 qoʻllanish joylari (yadro xonasi tajribasi) | Egri chiziqni taxminlash — Sia (past toʻlqindan) va Moa (katta boʻlakdan) → Moa gʻalaba qozonadi (3 : 7 boʻlak) |
| Hilbert ③ amaliy | `h3_practice_rooms.html` | 11 signal xonasi (toʻlqin koordinatalari, filtr, π/4) · 12 kvant oʻlchash xonasi (soya², ehtimollik, 25% va 75%) · 13 tuzatish xonasi (eng kichik kvadratlar, (2, 3, 4) → 3) · 14 yadro ish xonasi (yadro hijriy regressiyasi, σ va λ) — manba «PRACTICAL HILBERT SPACE» 1/4~4/4 | — |

Har bir sahifa bitta HTML fayl (tashqi soʻrov — bitta shrift), oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya toʻplami (`#export`) bor.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqoridagi menyusidagi 🌐 til tanlash oynasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba materiallari va mualliflik huquqi
- eeanimation infografikalari «EUCLIDEAN SPACE 01~10», «HILBERT SPACE 01~10», «PRACTICAL HILBERT SPACE 1/4~4/4» — foydalanuvchi taqdim etgan materiallar. Asl rasmlar bu omborga joylashtirilmagan, sxemalar esa faqat kompozitsiya va koordinatalar boʻyicha qayta chizilgan. Asl post manzili va sanasi hali olinmagani uchun «Nomaʼlum» deb yozilgan.
- Koreya Respublikasi Taʼlim vazirligining oʻrta maktab matematikasi va geometriya oʻquv dasturi (bob nomlarini solishtirish), Mikolov va boshqalar (2013), Cortes va Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf va Smola (2002), Vaswani va boshqalar (2017), Nielsen va Chuang (2010).
- Personaj nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

## Papka
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Qayta yaratish: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ru"></a>

# hilbert_space_lab — Комната линейки и транспортира: от евклидова пространства до гильбертова

Серия пояснений от лаборатории. Стажёрки Сия и Моа проходят комнаты в коридоре лаборатории, созданной доктором, и по одной учатся читать искусственный интеллект и машинное обучение через точки данных, расстояния, углы и тени. Следует стилю лаборатории (ai-lab-explainer-plain, дневная лаборатория, белый фон) и [Руководству по созданию пояснений о координатах пространства](docs/SPACE_COORDINATE_GUIDE.md).

- Сайт: https://adminmrobo.github.io/hilbert_space_lab/index.ru.html
- Серия, которую стоит посмотреть раньше: [Сосуды на осях координат — оптимизация моделей на 3D-карте](https://adminmrobo.github.io/optimization_3d_map/)
- Текст · Ан Сансон (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Евклидова часть находится в отдельном репозитории [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 языков), а гильбертова часть этого репозитория ведёт на её страницу.

| Часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Евклидово пространство · Гильбертово пространство | — |
| Евклид, часть 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Проверка багажа — координатная плоскость, Пифагор, sin и cos, таблица соответствия стрелок серии о сосудах, 3 итоговых вопроса | — |
| Евклид ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Комната n-мерного пространства (пространство признаков) · 2 Точка и стрелка (эмбеддинг) · 3 Расстояние (KNN) · 4 Оценка совпадения и угол (косинусное сходство) · 5 Набор линеек (one-hot · PCA) | — |
| Евклид ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Тень (проведение линии прогноза · среднее) · 7 Разделительная доска (SVM) · 8 Движение (увеличение данных) · 9 Шар (проклятие размерности) · 10 Выравнивание единиц · дуга и хорда · Бесконечный зал в конце коридора (предвосхищение Гильберта) | Поиск ближайшего соседа — Сия (единицы как есть) против Моа (единицы выровнены) → победа Моа |
| Гильберт ① | `h1_arrow_rooms.html` | Входной зал (краткий пересказ Евклида) · 1 Трёхслойная коробка · 2 Оценка совпадения кривых · 3 Длина, расстояние, прямой угол · 4 Зал без пустот (дыра √2, пандус → лестница) · 5 Три вида комнат (ℝⁿ · ℓ² · L²) | — |
| Гильберт ② | `h2_wave_rooms.html` | 6 Набор линеек · 7 Тень · 8 Кусочки волны (Фурье, выступ квадратной волны) · 9 Расширение Пифагора (Парсеваль) · 10 Где применяется (эксперимент в комнате ядер) | Подгонка кривой — Сия (сначала низкие волны) против Моа (сначала крупные куски) → победа Моа (3 : 7 кусков) |
| Гильберт ③ Практика | `h3_practice_rooms.html` | 11 Кабинет сигналов (координаты волн · фильтры, π/4) · 12 Кабинет квантовых измерений (тень² = вероятность, 25% и 75%) · 13 Кабинет калибровки (наименьшие квадраты, (2, 3, 4) → 3) · 14 Кабинет ядер (ядерная гребневая регрессия, σ и λ) — исходный материал «PRACTICAL HILBERT SPACE» 1/4–4/4 | — |

Каждая страница — один HTML-файл (внешний запрос — один шрифт). В конце есть Указатель знаний (`#kg`) и Пакет онтологии и библиографии (`#export`).

## Языки

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите в верхнем меню в окне 🌐 языка или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права
- Инфографики eeanimation «EUCLIDEAN SPACE 01–10», «HILBERT SPACE 01–10», «PRACTICAL HILBERT SPACE 1/4–4/4» — материалы, предоставленные пользователем. Оригинальные рисунки в этот репозиторий не включены; все диаграммы перерисованы заново, с сохранением только композиции и координат. Адрес и дата исходной публикации пока не получены, поэтому указано «не подтверждено».
- Школьная программа по математике и геометрии Министерства образования (сверка названий разделов), Mikolov и др. (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani и др. (2017), Nielsen·Chuang (2010).
- Имена персонажей, сеттинг и иллюстрации не могут использоваться без разрешения правообладателя Ан Сансона.

## Папка
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Пересборка: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="vi"></a>

# hilbert_space_lab — Căn phòng thước kẻ và thước đo góc: từ không gian Euclid đến không gian Hilbert

Loạt giải thích phòng thí nghiệm. Thực tập sinh Sia và Moa lần lượt đi qua các căn phòng trong hành lang do Tiến sĩ dựng, đặt dữ liệu thành các điểm và học cách đọc AI·học máy qua khoảng cách, góc và bóng. Tuân theo kỹ năng của phòng thí nghiệm (ai-lab-explainer-plain, ban ngày·nền trắng) và [Hướng dẫn soạn giải thích tọa độ không gian](docs/SPACE_COORDINATE_GUIDE.md).

- Trang: https://adminmrobo.github.io/hilbert_space_lab/index.vi.html
- Loạt nên xem trước: [Cái bát trên trục tọa độ — Tối ưu mô hình qua bản đồ 3D](https://adminmrobo.github.io/optimization_3d_map/)
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Phần Euclid nằm ở kho lưu trữ độc lập [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 ngôn ngữ), và phần Hilbert trong kho này liên kết tới trang đó.

| Phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Không gian Euclid · Không gian Hilbert | — |
| Euclid 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Kiểm tra hành trang — mặt phẳng tọa độ, Pythagoras, sin·cos, bảng ánh xạ mũi tên loạt Cái bát, 3 câu kiểm tra cuối | — |
| Euclid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Căn phòng n chiều (không gian đặc trưng) · 2 Điểm và mũi tên (embedding) · 3 Khoảng cách (KNN) · 4 Điểm chồng lấn và góc (độ tương đồng cosine) · 5 Bộ thước (one-hot·PCA) | — |
| Euclid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Bóng (kẻ đường dự đoán·trung bình) · 7 Tấm ngăn (SVM) · 8 Chuyển động (tăng dữ liệu) · 9 Quả cầu (lời nguyền chiều cao) · 10 Đồng nhất đơn vị·cung và dây · Căn phòng vô tận cuối hành lang (báo trước Hilbert) | Tìm láng giềng gần nhất — Sia (giữ nguyên đơn vị) vs Moa (đồng nhất đơn vị) → Moa thắng |
| Hilbert ① | `h1_arrow_rooms.html` | Phòng lối vào (tóm tắt Euclid) · 1 Hộp ba tầng · 2 Điểm chồng lấn của đường cong · 3 Độ dài·khoảng cách·góc vuông · 4 Căn phòng không lỗ hổng (lỗ √2, dốc → bậc thang) · 5 Ba loại phòng (ℝⁿ·ℓ²·L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 Bộ thước · 7 Bóng · 8 Mảnh sóng (Fourier, phần nhô ra của sóng vuông) · 9 Pythagoras mở rộng (Parseval) · 10 Nơi ứng dụng (thí nghiệm phòng hạt nhân) | Khớp đường cong — Sia (từ sóng tần thấp) vs Moa (từ mảnh lớn) → Moa thắng (3 : 7 mảnh) |
| Hilbert ③ Thực hành | `h3_practice_rooms.html` | 11 Phòng tín hiệu (tọa độ sóng·bộ lọc, π/4) · 12 Phòng đo lượng tử (bóng² = xác suất, 25%·75%) · 13 Phòng hiệu chỉnh (bình phương tối thiểu, (2, 3, 4) → 3) · 14 Phòng hạt nhân (hồi quy ridge hạt nhân, σ·λ) — dữ liệu gốc 「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

Mọi trang đều là một file HTML đơn (chỉ một yêu cầu ra ngoài là phông chữ), cuối trang có Chỉ mục tri thức (`#kg`) và Gói bản thể học · thư mục (`#export`).

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên trạng.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền
- Infographic của eeanimation 「EUCLIDEAN SPACE 01~10」, 「HILBERT SPACE 01~10」, 「PRACTICAL HILBERT SPACE 1/4~4/4」 — tài liệu do người dùng cung cấp. Hình gốc không đưa vào kho này; các biểu đồ đều được vẽ lại theo bố cục và tọa độ. Địa chỉ và ngày đăng bài gốc chưa nhận được nên ghi là "chưa xác nhận".
- Chương trình toán·hình học phổ thông của Bộ Giáo dục Hàn Quốc (đối chiếu tên đơn nguyên), Mikolov và cộng sự (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani và cộng sự (2017), Nielsen·Chuang (2010).
- Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

## Thư mục
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Tạo lại: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# hilbert_space_lab — Chizgʻich va transportir xonasi: Evklid fazosidan Hilbert fazosigacha

Laboratoriya izohlari seriyasi. Stajyorlar Sia va Moa doktor yaratgan laboratoriya koridoridagi xonalarni birma-bir kezib, maʼlumotlarni nuqta sifatida joylashtiradi va masofa, burchak hamda soyalar orqali sunʼiy intellekt va mashinaviy oʻqitishni qanday oʻqishni oʻrganadi. Laboratoriya koʻnikmasi (ai-lab-explainer-plain, kunduzgi laboratoriya, oq fon) va [Fazoviy koordinata izohi ishlab chiqish qoʻllanmasi](docs/SPACE_COORDINATE_GUIDE.md) asosida yaratilgan.

- Sayt: https://adminmrobo.github.io/hilbert_space_lab/index.uz.html
- Avval koʻrish tavsiya etiladigan seriya: [Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish](https://adminmrobo.github.io/optimization_3d_map/)
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Evklid qismi mustaqil omborda [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 tilda) joylashgan, bu omboridagi Hilbert qismi oʻsha sahifaga havola beradi.

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Evklid fazosi · Gilbert fazosi | — |
| Evklid 0-qism | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Sumka tekshiruvi — koordinata tekisligi, Pifagor, sin va cos, idish seriyasi strelkalari jadvali, yakuniy 3 savol | — |
| Evklid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n oʻlchovli xona (xususiyatlar fazosi) · 2 nuqta va strelka (embedding) · 3 masofa (KNN) · 4 oʻxshashlik bali va burchak (kosinus oʻxshashligi) · 5 oʻlchov toʻplami (one-hot · PCA) | — |
| Evklid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 soya (bashorat chizigʻi · oʻrtacha) · 7 boʻluvchi taxta (SVM) · 8 harakat (maʼlumotni koʻpaytirish) · 9 shar (oʻlchovlar lanati) · 10 birlikni moslash, yoy va vatar · Koridor oxiridagi cheksiz xona (Hilbert uchun ogohlantirish) | Eng yaqin qoʻshnini topish — Sia (birlik oʻzgarishsiz) va Moa (birlik moslangan) → Moa gʻalaba qozonadi |
| Hilbert ① | `h1_arrow_rooms.html` | Kirish xonasi (Evklidning qisqacha bayoni) · 1 uch qatlamli quti · 2 egri chiziqning oʻxshashlik bali · 3 uzunlik, masofa va toʻgʻri burchak · 4 boʻshliqsiz xona (√2 teshigi, qiyalik → zinapoya) · 5 uch xil xona (ℝⁿ · ℓ² · L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 oʻlchov toʻplami · 7 soya · 8 toʻlqin boʻlaklari (Furye, toʻrtburchak toʻlqinning chiqib turishi) · 9 Pifagorning kengaytmasi (Parseval) · 10 qoʻllanish joylari (yadro xonasi tajribasi) | Egri chiziqni taxminlash — Sia (past toʻlqindan) va Moa (katta boʻlakdan) → Moa gʻalaba qozonadi (3 : 7 boʻlak) |
| Hilbert ③ amaliy | `h3_practice_rooms.html` | 11 signal xonasi (toʻlqin koordinatalari, filtr, π/4) · 12 kvant oʻlchash xonasi (soya², ehtimollik, 25% va 75%) · 13 tuzatish xonasi (eng kichik kvadratlar, (2, 3, 4) → 3) · 14 yadro ish xonasi (yadro hijriy regressiyasi, σ va λ) — manba «PRACTICAL HILBERT SPACE» 1/4~4/4 | — |

Har bir sahifa bitta HTML fayl (tashqi soʻrov — bitta shrift), oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya toʻplami (`#export`) bor.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqoridagi menyusidagi 🌐 til tanlash oynasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba materiallari va mualliflik huquqi
- eeanimation infografikalari «EUCLIDEAN SPACE 01~10», «HILBERT SPACE 01~10», «PRACTICAL HILBERT SPACE 1/4~4/4» — foydalanuvchi taqdim etgan materiallar. Asl rasmlar bu omborga joylashtirilmagan, sxemalar esa faqat kompozitsiya va koordinatalar boʻyicha qayta chizilgan. Asl post manzili va sanasi hali olinmagani uchun «Nomaʼlum» deb yozilgan.
- Koreya Respublikasi Taʼlim vazirligining oʻrta maktab matematikasi va geometriya oʻquv dasturi (bob nomlarini solishtirish), Mikolov va boshqalar (2013), Cortes va Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf va Smola (2002), Vaswani va boshqalar (2017), Nielsen va Chuang (2010).
- Personaj nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

## Papka
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Qayta yaratish: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="en"></a>

# hilbert_space_lab — The room of ruler and protractor: from Euclidean space to Hilbert space

A lab explainer series. Intern Sia and Moa pass through the rooms along the corridor of the Doctor's lab one by one, learning to read AI and machine learning through distance, angle, and shadow by placing data as points. Follows the lab skill (ai-lab-explainer-plain, daytime lab, white background) and the [Spatial coordinate explainer production guide](docs/SPACE_COORDINATE_GUIDE.md).

- Site: https://adminmrobo.github.io/hilbert_space_lab/index.en.html
- Recommended series to read first: [A bowl on the coordinate axes — model optimization through a 3D map](https://adminmrobo.github.io/optimization_3d_map/)
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

The Euclidean part lives in a standalone repository, [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 languages), and the Hilbert part in this repository links to that page.

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | Euclidean space · Hilbert space | — |
| Euclidean Part 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Bag check — coordinate plane, Pythagoras, sin/cos, the arrow correspondence table from the bowl series, and 3 final check questions | — |
| Euclidean ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 The n-dimensional room (feature space) · 2 Points and arrows (embedding) · 3 Distance (KNN) · 4 Overlap score and angle (cosine similarity) · 5 The ruler set (one-hot, PCA) | — |
| Euclidean ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Shadows (drawing prediction lines, averages) · 7 The dividing board (SVM) · 8 Movement (data augmentation) · 9 The ball (curse of dimensionality) · 10 Matching units, arcs and chords · The endless room at the end of the corridor (preview of Hilbert) | Finding the nearest neighbor — Sia (raw units) vs Moa (units matched) → Moa wins |
| Hilbert ① | `h1_arrow_rooms.html` | Entrance room (Euclidean summary) · 1 The three-layer box · 2 Overlap score of curves · 3 Length, distance, right angles · 4 The room with no gaps (the √2 hole, ramp → stairs) · 5 Three kinds of rooms (ℝⁿ, ℓ², L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 The ruler set · 7 Shadows · 8 Wave pieces (Fourier, the bumps of a square wave) · 9 Extension of Pythagoras (Parseval) · 10 Where it is used (the kernel room experiment) | Fitting a curve — Sia (start with low waves) vs Moa (start with big pieces) → Moa wins (3 : 7 pieces) |
| Hilbert ③ Practice | `h3_practice_rooms.html` | 11 Signal room (wave coordinates & filters, π/4) · 12 Quantum measurement room (shadow² = probability, 25% and 75%) · 13 Calibration room (least squares, (2, 3, 4) → 3) · 14 Kernel workroom (kernel ridge regression, σ and λ) — source "PRACTICAL HILBERT SPACE" 1/4–4/4 | — |

Every page is a single HTML file (one external request for the font), and at the end there are the knowledge index (`#kg`) and the ontology & bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you open a translation URL directly, it opens as is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source materials and copyright
- The eeanimation infographics "EUCLIDEAN SPACE 01–10", "HILBERT SPACE 01–10", and "PRACTICAL HILBERT SPACE 1/4–4/4" were supplied by the user. The original images are not included in this repository; all diagrams were redrawn following only their composition and coordinates. The original post address and date have not been received yet, so they are marked "unconfirmed".
- Korean Ministry of Education high school mathematics and geometry curriculum (unit name cross-check), Mikolov et al. (2013), Cortes & Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf & Smola (2002), Vaswani et al. (2017), Nielsen & Chuang (2010).
- The character names, settings, and illustrations cannot be used without permission from the copyright holder, Ahn Sangsun.

## Folder
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Rebuild: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="zh"></a>

# hilbert_space_lab — 尺与量角器的房间：从欧几里得空间到希尔伯特空间

实验室讲解系列。实习生西娅与茉雅依次穿过博士建造的实验室走廊房间，把数据看作点，用距离、角度与阴影来理解人工智能与机器学习。遵循实验室技能（ai-lab-explainer-plain，白天的实验室、白底）以及[空间坐标讲解制作指南](docs/SPACE_COORDINATE_GUIDE.md)。

- 站点：https://adminmrobo.github.io/hilbert_space_lab/index.zh.html
- 建议先看的系列：[坐标轴上的容器——用三维地图看模型优化](https://adminmrobo.github.io/optimization_3d_map/)
- 撰文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

欧几里得篇位于独立仓库 [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7种语言），本仓库的希尔伯特篇会链接到那里。

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 欧几里得空间 · 希尔伯特空间 | — |
| 欧几里得第0篇 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 行囊检查——坐标平面·勾股定理·sin·cos，容器系列箭头对照表，最后3道检查题 | — |
| 欧几里得 ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n维房间（特征空间）· 2 点与箭头（嵌入）· 3 距离（KNN）· 4 重叠分数与角度（余弦相似度）· 5 尺子组（独热·PCA） | — |
| 欧几里得 ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 阴影（画预测线·平均）· 7 分界板（SVM）· 8 移动（增加数据）· 9 球（维数灾难）· 10 统一单位·弧与弦 · 走廊尽头的无尽房间（希尔伯特预告） | 寻找最近邻——西娅（保持原单位）vs 茉雅（统一单位）→ 茉雅胜 |
| 希尔伯特 ① | `h1_arrow_rooms.html` | 入口房间（欧几里得概要）· 1 三层箱子 · 2 曲线的重叠分数 · 3 长度·距离·直角 · 4 没有空隙的房间（√2 的洞，坡道 → 台阶）· 5 三种房间（ℝⁿ·ℓ²·L²） | — |
| 希尔伯特 ② | `h2_wave_rooms.html` | 6 尺子组 · 7 阴影 · 8 波形碎片（傅里叶，方波的凸起）· 9 勾股定理的扩展（帕塞瓦尔）· 10 应用场景（核方法房间实验） | 拟合曲线——西娅（从低频波开始）vs 茉雅（从大碎片开始）→ 茉雅胜（3：7 碎片） |
| 希尔伯特 ③ 实战 | `h3_practice_rooms.html` | 11 信号室（波形坐标·滤波，π/4）· 12 量子测量室（阴影² = 概率，25%·75%）· 13 校正室（最小二乘，(2, 3, 4) → 3）· 14 核工作室（核岭回归，σ·λ）——原始资料「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

每个页面都是单一 HTML（外部请求仅一个字体），末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩语原版及6种外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等形式，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权
- eeanimation 信息图「EUCLIDEAN SPACE 01~10」「HILBERT SPACE 01~10」「PRACTICAL HILBERT SPACE 1/4~4/4」——为用户提供的资料。本仓库未收录原图，所有示意图均仅依据构图与坐标重新绘制。原帖地址与发布日期尚未获得，记为“未确认”。
- 教育部高中数学·几何课程标准（单元名称对照）、Mikolov 等（2013）、Cortes·Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf·Smola（2002）、Vaswani 等（2017）、Nielsen·Chuang（2010）。
- 角色名、设定与插图未经版权所有者安相善许可，不得使用。

## 文件夹
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
重新构建：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ja"></a>

# hilbert_space_lab — 定規と分度器の部屋：ユークリッド空間からヒルベルト空間まで

研究室の解説シリーズ。インターンのシアとモアが、博士が作った研究室の廊下の部屋を一つずつ通り抜け、データを点として置き、距離・角度・影で人工知能・機械学習を読む方法を学びます。研究室のスキル（ai-lab-explainer-plain、昼の研究室・白い背景）と[空間座標解説の制作指針書](docs/SPACE_COORDINATE_GUIDE.md)に従っています。

- サイト：https://adminmrobo.github.io/hilbert_space_lab/index.ja.html
- 先に見るとよいシリーズ：[座標軸の上の器 — 3Dマップで見るモデル最適化](https://adminmrobo.github.io/optimization_3d_map/)
- 執筆・アン・サンソン（(株)M-Robo 代表）· [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

ユークリッド編は独立リポジトリ [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7言語）にあり、このリポジトリのヒルベルト編がそのページへリンクしています。

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | ユークリッド空間 · ヒルベルト空間 | — |
| ユークリッド0編 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 持ち物チェック — 座標平面・ピタゴラス・sin・cos、器シリーズの矢印対応表、最後の確認3問 | — |
| ユークリッド① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n次元の部屋（特徴空間）· 2 点と矢印（埋め込み）· 3 距離（KNN）· 4 重なりスコアと角度（コサイン類似度）· 5 定規セット（ワンホット・PCA） | — |
| ユークリッド② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 影（予測線を引く・平均）· 7 仕切り板（SVM）· 8 動き（データを増やす）· 9 球（次元の呪い）· 10 単位合わせ・弧と弦 · 廊下の果ての果てしない部屋（ヒルベルト予告） | 最も近い隣人探し — シア（単位のまま）対 モア（単位を合わせる）→ モアの勝ち |
| ヒルベルト① | `h1_arrow_rooms.html` | 入口の部屋（ユークリッドの要約）· 1 三重の箱 · 2 曲線の重なりスコア · 3 長さ・距離・直角 · 4 隙間のない部屋（√2の穴、スロープ→階段）· 5 三種類の部屋（ℝⁿ・ℓ²・L²） | — |
| ヒルベルト② | `h2_wave_rooms.html` | 6 定規セット · 7 影 · 8 波の断片（フーリエ、矩形波の出っ張り）· 9 ピタゴラスの拡張（パーセヴァル）· 10 使われる場所（カーネルの部屋の実験） | 曲線当て — シア（低い波から）対 モア（大きな断片から）→ モアの勝ち（3：7の断片） |
| ヒルベルト③ 実践 | `h3_practice_rooms.html` | 11 信号室（波の座標・フィルター、π/4）· 12 量子測定室（影² = 確率、25%・75%）· 13 補正室（最小二乗法、(2, 3, 4) → 3）· 14 カーネル作業室（カーネルリッジ回帰、σ・λ）— 原資料「PRACTICAL HILBERT SPACE」1/4〜4/4 | — |

すべてのページは単一のHTML（外部リクエストはフォント一つ）で、末尾に知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開いて見る |
|---|---|---|
| 한국어 | `index.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 元資料と著作権
- eeanimation のインフォグラフィック「EUCLIDEAN SPACE 01〜10」「HILBERT SPACE 01〜10」「PRACTICAL HILBERT SPACE 1/4〜4/4」——ユーザーが提供した資料です。原画はこのリポジトリに入れておらず、図は構図と座標に沿ってすべて描き直しました。元の投稿アドレス・掲載日はまだ受け取っていないため「未確認」と記しています。
- 教育部の高等学校数学・幾何教育課程（単元名の照合）、Mikolov ほか（2013）、Cortes・Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf・Smola（2002）、Vaswani ほか（2017）、Nielsen・Chuang（2010）。
- キャラクター名・設定・絵は、著作権者のアン・サンソンの許可なく使用できません。

## フォルダ
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
作り直し：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="uz"></a>

# hilbert_space_lab — Chizgʻich va transportir xonasi: Evklid fazosidan Hilbert fazosigacha

Laboratoriya izohlari seriyasi. Stajyorlar Sia va Moa doktor yaratgan laboratoriya koridoridagi xonalarni birma-bir kezib, maʼlumotlarni nuqta sifatida joylashtiradi va masofa, burchak hamda soyalar orqali sunʼiy intellekt va mashinaviy oʻqitishni qanday oʻqishni oʻrganadi. Laboratoriya koʻnikmasi (ai-lab-explainer-plain, kunduzgi laboratoriya, oq fon) va [Fazoviy koordinata izohi ishlab chiqish qoʻllanmasi](docs/SPACE_COORDINATE_GUIDE.md) asosida yaratilgan.

- Sayt: https://adminmrobo.github.io/hilbert_space_lab/index.uz.html
- Avval koʻrish tavsiya etiladigan seriya: [Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish](https://adminmrobo.github.io/optimization_3d_map/)
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Evklid qismi mustaqil omborda [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 tilda) joylashgan, bu omboridagi Hilbert qismi oʻsha sahifaga havola beradi.

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Evklid fazosi · Gilbert fazosi | — |
| Evklid 0-qism | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Sumka tekshiruvi — koordinata tekisligi, Pifagor, sin va cos, idish seriyasi strelkalari jadvali, yakuniy 3 savol | — |
| Evklid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n oʻlchovli xona (xususiyatlar fazosi) · 2 nuqta va strelka (embedding) · 3 masofa (KNN) · 4 oʻxshashlik bali va burchak (kosinus oʻxshashligi) · 5 oʻlchov toʻplami (one-hot · PCA) | — |
| Evklid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 soya (bashorat chizigʻi · oʻrtacha) · 7 boʻluvchi taxta (SVM) · 8 harakat (maʼlumotni koʻpaytirish) · 9 shar (oʻlchovlar lanati) · 10 birlikni moslash, yoy va vatar · Koridor oxiridagi cheksiz xona (Hilbert uchun ogohlantirish) | Eng yaqin qoʻshnini topish — Sia (birlik oʻzgarishsiz) va Moa (birlik moslangan) → Moa gʻalaba qozonadi |
| Hilbert ① | `h1_arrow_rooms.html` | Kirish xonasi (Evklidning qisqacha bayoni) · 1 uch qatlamli quti · 2 egri chiziqning oʻxshashlik bali · 3 uzunlik, masofa va toʻgʻri burchak · 4 boʻshliqsiz xona (√2 teshigi, qiyalik → zinapoya) · 5 uch xil xona (ℝⁿ · ℓ² · L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 oʻlchov toʻplami · 7 soya · 8 toʻlqin boʻlaklari (Furye, toʻrtburchak toʻlqinning chiqib turishi) · 9 Pifagorning kengaytmasi (Parseval) · 10 qoʻllanish joylari (yadro xonasi tajribasi) | Egri chiziqni taxminlash — Sia (past toʻlqindan) va Moa (katta boʻlakdan) → Moa gʻalaba qozonadi (3 : 7 boʻlak) |
| Hilbert ③ amaliy | `h3_practice_rooms.html` | 11 signal xonasi (toʻlqin koordinatalari, filtr, π/4) · 12 kvant oʻlchash xonasi (soya², ehtimollik, 25% va 75%) · 13 tuzatish xonasi (eng kichik kvadratlar, (2, 3, 4) → 3) · 14 yadro ish xonasi (yadro hijriy regressiyasi, σ va λ) — manba «PRACTICAL HILBERT SPACE» 1/4~4/4 | — |

Har bir sahifa bitta HTML fayl (tashqi soʻrov — bitta shrift), oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya toʻplami (`#export`) bor.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqoridagi menyusidagi 🌐 til tanlash oynasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba materiallari va mualliflik huquqi
- eeanimation infografikalari «EUCLIDEAN SPACE 01~10», «HILBERT SPACE 01~10», «PRACTICAL HILBERT SPACE 1/4~4/4» — foydalanuvchi taqdim etgan materiallar. Asl rasmlar bu omborga joylashtirilmagan, sxemalar esa faqat kompozitsiya va koordinatalar boʻyicha qayta chizilgan. Asl post manzili va sanasi hali olinmagani uchun «Nomaʼlum» deb yozilgan.
- Koreya Respublikasi Taʼlim vazirligining oʻrta maktab matematikasi va geometriya oʻquv dasturi (bob nomlarini solishtirish), Mikolov va boshqalar (2013), Cortes va Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf va Smola (2002), Vaswani va boshqalar (2017), Nielsen va Chuang (2010).
- Personaj nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

## Papka
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Qayta yaratish: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ru"></a>

# hilbert_space_lab — Комната линейки и транспортира: от евклидова пространства до гильбертова

Серия пояснений от лаборатории. Стажёрки Сия и Моа проходят комнаты в коридоре лаборатории, созданной доктором, и по одной учатся читать искусственный интеллект и машинное обучение через точки данных, расстояния, углы и тени. Следует стилю лаборатории (ai-lab-explainer-plain, дневная лаборатория, белый фон) и [Руководству по созданию пояснений о координатах пространства](docs/SPACE_COORDINATE_GUIDE.md).

- Сайт: https://adminmrobo.github.io/hilbert_space_lab/index.ru.html
- Серия, которую стоит посмотреть раньше: [Сосуды на осях координат — оптимизация моделей на 3D-карте](https://adminmrobo.github.io/optimization_3d_map/)
- Текст · Ан Сансон (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Евклидова часть находится в отдельном репозитории [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 языков), а гильбертова часть этого репозитория ведёт на её страницу.

| Часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Евклидово пространство · Гильбертово пространство | — |
| Евклид, часть 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Проверка багажа — координатная плоскость, Пифагор, sin и cos, таблица соответствия стрелок серии о сосудах, 3 итоговых вопроса | — |
| Евклид ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Комната n-мерного пространства (пространство признаков) · 2 Точка и стрелка (эмбеддинг) · 3 Расстояние (KNN) · 4 Оценка совпадения и угол (косинусное сходство) · 5 Набор линеек (one-hot · PCA) | — |
| Евклид ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Тень (проведение линии прогноза · среднее) · 7 Разделительная доска (SVM) · 8 Движение (увеличение данных) · 9 Шар (проклятие размерности) · 10 Выравнивание единиц · дуга и хорда · Бесконечный зал в конце коридора (предвосхищение Гильберта) | Поиск ближайшего соседа — Сия (единицы как есть) против Моа (единицы выровнены) → победа Моа |
| Гильберт ① | `h1_arrow_rooms.html` | Входной зал (краткий пересказ Евклида) · 1 Трёхслойная коробка · 2 Оценка совпадения кривых · 3 Длина, расстояние, прямой угол · 4 Зал без пустот (дыра √2, пандус → лестница) · 5 Три вида комнат (ℝⁿ · ℓ² · L²) | — |
| Гильберт ② | `h2_wave_rooms.html` | 6 Набор линеек · 7 Тень · 8 Кусочки волны (Фурье, выступ квадратной волны) · 9 Расширение Пифагора (Парсеваль) · 10 Где применяется (эксперимент в комнате ядер) | Подгонка кривой — Сия (сначала низкие волны) против Моа (сначала крупные куски) → победа Моа (3 : 7 кусков) |
| Гильберт ③ Практика | `h3_practice_rooms.html` | 11 Кабинет сигналов (координаты волн · фильтры, π/4) · 12 Кабинет квантовых измерений (тень² = вероятность, 25% и 75%) · 13 Кабинет калибровки (наименьшие квадраты, (2, 3, 4) → 3) · 14 Кабинет ядер (ядерная гребневая регрессия, σ и λ) — исходный материал «PRACTICAL HILBERT SPACE» 1/4–4/4 | — |

Каждая страница — один HTML-файл (внешний запрос — один шрифт). В конце есть Указатель знаний (`#kg`) и Пакет онтологии и библиографии (`#export`).

## Языки

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите в верхнем меню в окне 🌐 языка или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права
- Инфографики eeanimation «EUCLIDEAN SPACE 01–10», «HILBERT SPACE 01–10», «PRACTICAL HILBERT SPACE 1/4–4/4» — материалы, предоставленные пользователем. Оригинальные рисунки в этот репозиторий не включены; все диаграммы перерисованы заново, с сохранением только композиции и координат. Адрес и дата исходной публикации пока не получены, поэтому указано «не подтверждено».
- Школьная программа по математике и геометрии Министерства образования (сверка названий разделов), Mikolov и др. (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani и др. (2017), Nielsen·Chuang (2010).
- Имена персонажей, сеттинг и иллюстрации не могут использоваться без разрешения правообладателя Ан Сансона.

## Папка
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Пересборка: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="vi"></a>

# hilbert_space_lab — Căn phòng thước kẻ và thước đo góc: từ không gian Euclid đến không gian Hilbert

Loạt giải thích phòng thí nghiệm. Thực tập sinh Sia và Moa lần lượt đi qua các căn phòng trong hành lang do Tiến sĩ dựng, đặt dữ liệu thành các điểm và học cách đọc AI·học máy qua khoảng cách, góc và bóng. Tuân theo kỹ năng của phòng thí nghiệm (ai-lab-explainer-plain, ban ngày·nền trắng) và [Hướng dẫn soạn giải thích tọa độ không gian](docs/SPACE_COORDINATE_GUIDE.md).

- Trang: https://adminmrobo.github.io/hilbert_space_lab/index.vi.html
- Loạt nên xem trước: [Cái bát trên trục tọa độ — Tối ưu mô hình qua bản đồ 3D](https://adminmrobo.github.io/optimization_3d_map/)
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Phần Euclid nằm ở kho lưu trữ độc lập [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 ngôn ngữ), và phần Hilbert trong kho này liên kết tới trang đó.

| Phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Không gian Euclid · Không gian Hilbert | — |
| Euclid 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Kiểm tra hành trang — mặt phẳng tọa độ, Pythagoras, sin·cos, bảng ánh xạ mũi tên loạt Cái bát, 3 câu kiểm tra cuối | — |
| Euclid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Căn phòng n chiều (không gian đặc trưng) · 2 Điểm và mũi tên (embedding) · 3 Khoảng cách (KNN) · 4 Điểm chồng lấn và góc (độ tương đồng cosine) · 5 Bộ thước (one-hot·PCA) | — |
| Euclid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Bóng (kẻ đường dự đoán·trung bình) · 7 Tấm ngăn (SVM) · 8 Chuyển động (tăng dữ liệu) · 9 Quả cầu (lời nguyền chiều cao) · 10 Đồng nhất đơn vị·cung và dây · Căn phòng vô tận cuối hành lang (báo trước Hilbert) | Tìm láng giềng gần nhất — Sia (giữ nguyên đơn vị) vs Moa (đồng nhất đơn vị) → Moa thắng |
| Hilbert ① | `h1_arrow_rooms.html` | Phòng lối vào (tóm tắt Euclid) · 1 Hộp ba tầng · 2 Điểm chồng lấn của đường cong · 3 Độ dài·khoảng cách·góc vuông · 4 Căn phòng không lỗ hổng (lỗ √2, dốc → bậc thang) · 5 Ba loại phòng (ℝⁿ·ℓ²·L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 Bộ thước · 7 Bóng · 8 Mảnh sóng (Fourier, phần nhô ra của sóng vuông) · 9 Pythagoras mở rộng (Parseval) · 10 Nơi ứng dụng (thí nghiệm phòng hạt nhân) | Khớp đường cong — Sia (từ sóng tần thấp) vs Moa (từ mảnh lớn) → Moa thắng (3 : 7 mảnh) |
| Hilbert ③ Thực hành | `h3_practice_rooms.html` | 11 Phòng tín hiệu (tọa độ sóng·bộ lọc, π/4) · 12 Phòng đo lượng tử (bóng² = xác suất, 25%·75%) · 13 Phòng hiệu chỉnh (bình phương tối thiểu, (2, 3, 4) → 3) · 14 Phòng hạt nhân (hồi quy ridge hạt nhân, σ·λ) — dữ liệu gốc 「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

Mọi trang đều là một file HTML đơn (chỉ một yêu cầu ra ngoài là phông chữ), cuối trang có Chỉ mục tri thức (`#kg`) và Gói bản thể học · thư mục (`#export`).

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên trạng.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền
- Infographic của eeanimation 「EUCLIDEAN SPACE 01~10」, 「HILBERT SPACE 01~10」, 「PRACTICAL HILBERT SPACE 1/4~4/4」 — tài liệu do người dùng cung cấp. Hình gốc không đưa vào kho này; các biểu đồ đều được vẽ lại theo bố cục và tọa độ. Địa chỉ và ngày đăng bài gốc chưa nhận được nên ghi là "chưa xác nhận".
- Chương trình toán·hình học phổ thông của Bộ Giáo dục Hàn Quốc (đối chiếu tên đơn nguyên), Mikolov và cộng sự (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani và cộng sự (2017), Nielsen·Chuang (2010).
- Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

## Thư mục
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Tạo lại: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# hilbert_space_lab — Комната линейки и транспортира: от евклидова пространства до гильбертова

Серия пояснений от лаборатории. Стажёрки Сия и Моа проходят комнаты в коридоре лаборатории, созданной доктором, и по одной учатся читать искусственный интеллект и машинное обучение через точки данных, расстояния, углы и тени. Следует стилю лаборатории (ai-lab-explainer-plain, дневная лаборатория, белый фон) и [Руководству по созданию пояснений о координатах пространства](docs/SPACE_COORDINATE_GUIDE.md).

- Сайт: https://adminmrobo.github.io/hilbert_space_lab/index.ru.html
- Серия, которую стоит посмотреть раньше: [Сосуды на осях координат — оптимизация моделей на 3D-карте](https://adminmrobo.github.io/optimization_3d_map/)
- Текст · Ан Сансон (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Евклидова часть находится в отдельном репозитории [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 языков), а гильбертова часть этого репозитория ведёт на её страницу.

| Часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Евклидово пространство · Гильбертово пространство | — |
| Евклид, часть 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Проверка багажа — координатная плоскость, Пифагор, sin и cos, таблица соответствия стрелок серии о сосудах, 3 итоговых вопроса | — |
| Евклид ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Комната n-мерного пространства (пространство признаков) · 2 Точка и стрелка (эмбеддинг) · 3 Расстояние (KNN) · 4 Оценка совпадения и угол (косинусное сходство) · 5 Набор линеек (one-hot · PCA) | — |
| Евклид ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Тень (проведение линии прогноза · среднее) · 7 Разделительная доска (SVM) · 8 Движение (увеличение данных) · 9 Шар (проклятие размерности) · 10 Выравнивание единиц · дуга и хорда · Бесконечный зал в конце коридора (предвосхищение Гильберта) | Поиск ближайшего соседа — Сия (единицы как есть) против Моа (единицы выровнены) → победа Моа |
| Гильберт ① | `h1_arrow_rooms.html` | Входной зал (краткий пересказ Евклида) · 1 Трёхслойная коробка · 2 Оценка совпадения кривых · 3 Длина, расстояние, прямой угол · 4 Зал без пустот (дыра √2, пандус → лестница) · 5 Три вида комнат (ℝⁿ · ℓ² · L²) | — |
| Гильберт ② | `h2_wave_rooms.html` | 6 Набор линеек · 7 Тень · 8 Кусочки волны (Фурье, выступ квадратной волны) · 9 Расширение Пифагора (Парсеваль) · 10 Где применяется (эксперимент в комнате ядер) | Подгонка кривой — Сия (сначала низкие волны) против Моа (сначала крупные куски) → победа Моа (3 : 7 кусков) |
| Гильберт ③ Практика | `h3_practice_rooms.html` | 11 Кабинет сигналов (координаты волн · фильтры, π/4) · 12 Кабинет квантовых измерений (тень² = вероятность, 25% и 75%) · 13 Кабинет калибровки (наименьшие квадраты, (2, 3, 4) → 3) · 14 Кабинет ядер (ядерная гребневая регрессия, σ и λ) — исходный материал «PRACTICAL HILBERT SPACE» 1/4–4/4 | — |

Каждая страница — один HTML-файл (внешний запрос — один шрифт). В конце есть Указатель знаний (`#kg`) и Пакет онтологии и библиографии (`#export`).

## Языки

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите в верхнем меню в окне 🌐 языка или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права
- Инфографики eeanimation «EUCLIDEAN SPACE 01–10», «HILBERT SPACE 01–10», «PRACTICAL HILBERT SPACE 1/4–4/4» — материалы, предоставленные пользователем. Оригинальные рисунки в этот репозиторий не включены; все диаграммы перерисованы заново, с сохранением только композиции и координат. Адрес и дата исходной публикации пока не получены, поэтому указано «не подтверждено».
- Школьная программа по математике и геометрии Министерства образования (сверка названий разделов), Mikolov и др. (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani и др. (2017), Nielsen·Chuang (2010).
- Имена персонажей, сеттинг и иллюстрации не могут использоваться без разрешения правообладателя Ан Сансона.

## Папка
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Пересборка: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="en"></a>

# hilbert_space_lab — The room of ruler and protractor: from Euclidean space to Hilbert space

A lab explainer series. Intern Sia and Moa pass through the rooms along the corridor of the Doctor's lab one by one, learning to read AI and machine learning through distance, angle, and shadow by placing data as points. Follows the lab skill (ai-lab-explainer-plain, daytime lab, white background) and the [Spatial coordinate explainer production guide](docs/SPACE_COORDINATE_GUIDE.md).

- Site: https://adminmrobo.github.io/hilbert_space_lab/index.en.html
- Recommended series to read first: [A bowl on the coordinate axes — model optimization through a 3D map](https://adminmrobo.github.io/optimization_3d_map/)
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

The Euclidean part lives in a standalone repository, [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 languages), and the Hilbert part in this repository links to that page.

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | Euclidean space · Hilbert space | — |
| Euclidean Part 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Bag check — coordinate plane, Pythagoras, sin/cos, the arrow correspondence table from the bowl series, and 3 final check questions | — |
| Euclidean ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 The n-dimensional room (feature space) · 2 Points and arrows (embedding) · 3 Distance (KNN) · 4 Overlap score and angle (cosine similarity) · 5 The ruler set (one-hot, PCA) | — |
| Euclidean ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Shadows (drawing prediction lines, averages) · 7 The dividing board (SVM) · 8 Movement (data augmentation) · 9 The ball (curse of dimensionality) · 10 Matching units, arcs and chords · The endless room at the end of the corridor (preview of Hilbert) | Finding the nearest neighbor — Sia (raw units) vs Moa (units matched) → Moa wins |
| Hilbert ① | `h1_arrow_rooms.html` | Entrance room (Euclidean summary) · 1 The three-layer box · 2 Overlap score of curves · 3 Length, distance, right angles · 4 The room with no gaps (the √2 hole, ramp → stairs) · 5 Three kinds of rooms (ℝⁿ, ℓ², L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 The ruler set · 7 Shadows · 8 Wave pieces (Fourier, the bumps of a square wave) · 9 Extension of Pythagoras (Parseval) · 10 Where it is used (the kernel room experiment) | Fitting a curve — Sia (start with low waves) vs Moa (start with big pieces) → Moa wins (3 : 7 pieces) |
| Hilbert ③ Practice | `h3_practice_rooms.html` | 11 Signal room (wave coordinates & filters, π/4) · 12 Quantum measurement room (shadow² = probability, 25% and 75%) · 13 Calibration room (least squares, (2, 3, 4) → 3) · 14 Kernel workroom (kernel ridge regression, σ and λ) — source "PRACTICAL HILBERT SPACE" 1/4–4/4 | — |

Every page is a single HTML file (one external request for the font), and at the end there are the knowledge index (`#kg`) and the ontology & bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you open a translation URL directly, it opens as is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source materials and copyright
- The eeanimation infographics "EUCLIDEAN SPACE 01–10", "HILBERT SPACE 01–10", and "PRACTICAL HILBERT SPACE 1/4–4/4" were supplied by the user. The original images are not included in this repository; all diagrams were redrawn following only their composition and coordinates. The original post address and date have not been received yet, so they are marked "unconfirmed".
- Korean Ministry of Education high school mathematics and geometry curriculum (unit name cross-check), Mikolov et al. (2013), Cortes & Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf & Smola (2002), Vaswani et al. (2017), Nielsen & Chuang (2010).
- The character names, settings, and illustrations cannot be used without permission from the copyright holder, Ahn Sangsun.

## Folder
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Rebuild: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="zh"></a>

# hilbert_space_lab — 尺与量角器的房间：从欧几里得空间到希尔伯特空间

实验室讲解系列。实习生西娅与茉雅依次穿过博士建造的实验室走廊房间，把数据看作点，用距离、角度与阴影来理解人工智能与机器学习。遵循实验室技能（ai-lab-explainer-plain，白天的实验室、白底）以及[空间坐标讲解制作指南](docs/SPACE_COORDINATE_GUIDE.md)。

- 站点：https://adminmrobo.github.io/hilbert_space_lab/index.zh.html
- 建议先看的系列：[坐标轴上的容器——用三维地图看模型优化](https://adminmrobo.github.io/optimization_3d_map/)
- 撰文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

欧几里得篇位于独立仓库 [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7种语言），本仓库的希尔伯特篇会链接到那里。

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 欧几里得空间 · 希尔伯特空间 | — |
| 欧几里得第0篇 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 行囊检查——坐标平面·勾股定理·sin·cos，容器系列箭头对照表，最后3道检查题 | — |
| 欧几里得 ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n维房间（特征空间）· 2 点与箭头（嵌入）· 3 距离（KNN）· 4 重叠分数与角度（余弦相似度）· 5 尺子组（独热·PCA） | — |
| 欧几里得 ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 阴影（画预测线·平均）· 7 分界板（SVM）· 8 移动（增加数据）· 9 球（维数灾难）· 10 统一单位·弧与弦 · 走廊尽头的无尽房间（希尔伯特预告） | 寻找最近邻——西娅（保持原单位）vs 茉雅（统一单位）→ 茉雅胜 |
| 希尔伯特 ① | `h1_arrow_rooms.html` | 入口房间（欧几里得概要）· 1 三层箱子 · 2 曲线的重叠分数 · 3 长度·距离·直角 · 4 没有空隙的房间（√2 的洞，坡道 → 台阶）· 5 三种房间（ℝⁿ·ℓ²·L²） | — |
| 希尔伯特 ② | `h2_wave_rooms.html` | 6 尺子组 · 7 阴影 · 8 波形碎片（傅里叶，方波的凸起）· 9 勾股定理的扩展（帕塞瓦尔）· 10 应用场景（核方法房间实验） | 拟合曲线——西娅（从低频波开始）vs 茉雅（从大碎片开始）→ 茉雅胜（3：7 碎片） |
| 希尔伯特 ③ 实战 | `h3_practice_rooms.html` | 11 信号室（波形坐标·滤波，π/4）· 12 量子测量室（阴影² = 概率，25%·75%）· 13 校正室（最小二乘，(2, 3, 4) → 3）· 14 核工作室（核岭回归，σ·λ）——原始资料「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

每个页面都是单一 HTML（外部请求仅一个字体），末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩语原版及6种外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等形式，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权
- eeanimation 信息图「EUCLIDEAN SPACE 01~10」「HILBERT SPACE 01~10」「PRACTICAL HILBERT SPACE 1/4~4/4」——为用户提供的资料。本仓库未收录原图，所有示意图均仅依据构图与坐标重新绘制。原帖地址与发布日期尚未获得，记为“未确认”。
- 教育部高中数学·几何课程标准（单元名称对照）、Mikolov 等（2013）、Cortes·Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf·Smola（2002）、Vaswani 等（2017）、Nielsen·Chuang（2010）。
- 角色名、设定与插图未经版权所有者安相善许可，不得使用。

## 文件夹
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
重新构建：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ja"></a>

# hilbert_space_lab — 定規と分度器の部屋：ユークリッド空間からヒルベルト空間まで

研究室の解説シリーズ。インターンのシアとモアが、博士が作った研究室の廊下の部屋を一つずつ通り抜け、データを点として置き、距離・角度・影で人工知能・機械学習を読む方法を学びます。研究室のスキル（ai-lab-explainer-plain、昼の研究室・白い背景）と[空間座標解説の制作指針書](docs/SPACE_COORDINATE_GUIDE.md)に従っています。

- サイト：https://adminmrobo.github.io/hilbert_space_lab/index.ja.html
- 先に見るとよいシリーズ：[座標軸の上の器 — 3Dマップで見るモデル最適化](https://adminmrobo.github.io/optimization_3d_map/)
- 執筆・アン・サンソン（(株)M-Robo 代表）· [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

ユークリッド編は独立リポジトリ [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7言語）にあり、このリポジトリのヒルベルト編がそのページへリンクしています。

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | ユークリッド空間 · ヒルベルト空間 | — |
| ユークリッド0編 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 持ち物チェック — 座標平面・ピタゴラス・sin・cos、器シリーズの矢印対応表、最後の確認3問 | — |
| ユークリッド① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n次元の部屋（特徴空間）· 2 点と矢印（埋め込み）· 3 距離（KNN）· 4 重なりスコアと角度（コサイン類似度）· 5 定規セット（ワンホット・PCA） | — |
| ユークリッド② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 影（予測線を引く・平均）· 7 仕切り板（SVM）· 8 動き（データを増やす）· 9 球（次元の呪い）· 10 単位合わせ・弧と弦 · 廊下の果ての果てしない部屋（ヒルベルト予告） | 最も近い隣人探し — シア（単位のまま）対 モア（単位を合わせる）→ モアの勝ち |
| ヒルベルト① | `h1_arrow_rooms.html` | 入口の部屋（ユークリッドの要約）· 1 三重の箱 · 2 曲線の重なりスコア · 3 長さ・距離・直角 · 4 隙間のない部屋（√2の穴、スロープ→階段）· 5 三種類の部屋（ℝⁿ・ℓ²・L²） | — |
| ヒルベルト② | `h2_wave_rooms.html` | 6 定規セット · 7 影 · 8 波の断片（フーリエ、矩形波の出っ張り）· 9 ピタゴラスの拡張（パーセヴァル）· 10 使われる場所（カーネルの部屋の実験） | 曲線当て — シア（低い波から）対 モア（大きな断片から）→ モアの勝ち（3：7の断片） |
| ヒルベルト③ 実践 | `h3_practice_rooms.html` | 11 信号室（波の座標・フィルター、π/4）· 12 量子測定室（影² = 確率、25%・75%）· 13 補正室（最小二乗法、(2, 3, 4) → 3）· 14 カーネル作業室（カーネルリッジ回帰、σ・λ）— 原資料「PRACTICAL HILBERT SPACE」1/4〜4/4 | — |

すべてのページは単一のHTML（外部リクエストはフォント一つ）で、末尾に知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開いて見る |
|---|---|---|
| 한국어 | `index.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 元資料と著作権
- eeanimation のインフォグラフィック「EUCLIDEAN SPACE 01〜10」「HILBERT SPACE 01〜10」「PRACTICAL HILBERT SPACE 1/4〜4/4」——ユーザーが提供した資料です。原画はこのリポジトリに入れておらず、図は構図と座標に沿ってすべて描き直しました。元の投稿アドレス・掲載日はまだ受け取っていないため「未確認」と記しています。
- 教育部の高等学校数学・幾何教育課程（単元名の照合）、Mikolov ほか（2013）、Cortes・Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf・Smola（2002）、Vaswani ほか（2017）、Nielsen・Chuang（2010）。
- キャラクター名・設定・絵は、著作権者のアン・サンソンの許可なく使用できません。

## フォルダ
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
作り直し：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="uz"></a>

# hilbert_space_lab — Chizgʻich va transportir xonasi: Evklid fazosidan Hilbert fazosigacha

Laboratoriya izohlari seriyasi. Stajyorlar Sia va Moa doktor yaratgan laboratoriya koridoridagi xonalarni birma-bir kezib, maʼlumotlarni nuqta sifatida joylashtiradi va masofa, burchak hamda soyalar orqali sunʼiy intellekt va mashinaviy oʻqitishni qanday oʻqishni oʻrganadi. Laboratoriya koʻnikmasi (ai-lab-explainer-plain, kunduzgi laboratoriya, oq fon) va [Fazoviy koordinata izohi ishlab chiqish qoʻllanmasi](docs/SPACE_COORDINATE_GUIDE.md) asosida yaratilgan.

- Sayt: https://adminmrobo.github.io/hilbert_space_lab/index.uz.html
- Avval koʻrish tavsiya etiladigan seriya: [Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish](https://adminmrobo.github.io/optimization_3d_map/)
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Evklid qismi mustaqil omborda [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 tilda) joylashgan, bu omboridagi Hilbert qismi oʻsha sahifaga havola beradi.

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Evklid fazosi · Gilbert fazosi | — |
| Evklid 0-qism | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Sumka tekshiruvi — koordinata tekisligi, Pifagor, sin va cos, idish seriyasi strelkalari jadvali, yakuniy 3 savol | — |
| Evklid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n oʻlchovli xona (xususiyatlar fazosi) · 2 nuqta va strelka (embedding) · 3 masofa (KNN) · 4 oʻxshashlik bali va burchak (kosinus oʻxshashligi) · 5 oʻlchov toʻplami (one-hot · PCA) | — |
| Evklid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 soya (bashorat chizigʻi · oʻrtacha) · 7 boʻluvchi taxta (SVM) · 8 harakat (maʼlumotni koʻpaytirish) · 9 shar (oʻlchovlar lanati) · 10 birlikni moslash, yoy va vatar · Koridor oxiridagi cheksiz xona (Hilbert uchun ogohlantirish) | Eng yaqin qoʻshnini topish — Sia (birlik oʻzgarishsiz) va Moa (birlik moslangan) → Moa gʻalaba qozonadi |
| Hilbert ① | `h1_arrow_rooms.html` | Kirish xonasi (Evklidning qisqacha bayoni) · 1 uch qatlamli quti · 2 egri chiziqning oʻxshashlik bali · 3 uzunlik, masofa va toʻgʻri burchak · 4 boʻshliqsiz xona (√2 teshigi, qiyalik → zinapoya) · 5 uch xil xona (ℝⁿ · ℓ² · L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 oʻlchov toʻplami · 7 soya · 8 toʻlqin boʻlaklari (Furye, toʻrtburchak toʻlqinning chiqib turishi) · 9 Pifagorning kengaytmasi (Parseval) · 10 qoʻllanish joylari (yadro xonasi tajribasi) | Egri chiziqni taxminlash — Sia (past toʻlqindan) va Moa (katta boʻlakdan) → Moa gʻalaba qozonadi (3 : 7 boʻlak) |
| Hilbert ③ amaliy | `h3_practice_rooms.html` | 11 signal xonasi (toʻlqin koordinatalari, filtr, π/4) · 12 kvant oʻlchash xonasi (soya², ehtimollik, 25% va 75%) · 13 tuzatish xonasi (eng kichik kvadratlar, (2, 3, 4) → 3) · 14 yadro ish xonasi (yadro hijriy regressiyasi, σ va λ) — manba «PRACTICAL HILBERT SPACE» 1/4~4/4 | — |

Har bir sahifa bitta HTML fayl (tashqi soʻrov — bitta shrift), oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya toʻplami (`#export`) bor.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqoridagi menyusidagi 🌐 til tanlash oynasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba materiallari va mualliflik huquqi
- eeanimation infografikalari «EUCLIDEAN SPACE 01~10», «HILBERT SPACE 01~10», «PRACTICAL HILBERT SPACE 1/4~4/4» — foydalanuvchi taqdim etgan materiallar. Asl rasmlar bu omborga joylashtirilmagan, sxemalar esa faqat kompozitsiya va koordinatalar boʻyicha qayta chizilgan. Asl post manzili va sanasi hali olinmagani uchun «Nomaʼlum» deb yozilgan.
- Koreya Respublikasi Taʼlim vazirligining oʻrta maktab matematikasi va geometriya oʻquv dasturi (bob nomlarini solishtirish), Mikolov va boshqalar (2013), Cortes va Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf va Smola (2002), Vaswani va boshqalar (2017), Nielsen va Chuang (2010).
- Personaj nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

## Papka
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Qayta yaratish: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ru"></a>

# hilbert_space_lab — Комната линейки и транспортира: от евклидова пространства до гильбертова

Серия пояснений от лаборатории. Стажёрки Сия и Моа проходят комнаты в коридоре лаборатории, созданной доктором, и по одной учатся читать искусственный интеллект и машинное обучение через точки данных, расстояния, углы и тени. Следует стилю лаборатории (ai-lab-explainer-plain, дневная лаборатория, белый фон) и [Руководству по созданию пояснений о координатах пространства](docs/SPACE_COORDINATE_GUIDE.md).

- Сайт: https://adminmrobo.github.io/hilbert_space_lab/index.ru.html
- Серия, которую стоит посмотреть раньше: [Сосуды на осях координат — оптимизация моделей на 3D-карте](https://adminmrobo.github.io/optimization_3d_map/)
- Текст · Ан Сансон (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Евклидова часть находится в отдельном репозитории [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 языков), а гильбертова часть этого репозитория ведёт на её страницу.

| Часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Евклидово пространство · Гильбертово пространство | — |
| Евклид, часть 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Проверка багажа — координатная плоскость, Пифагор, sin и cos, таблица соответствия стрелок серии о сосудах, 3 итоговых вопроса | — |
| Евклид ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Комната n-мерного пространства (пространство признаков) · 2 Точка и стрелка (эмбеддинг) · 3 Расстояние (KNN) · 4 Оценка совпадения и угол (косинусное сходство) · 5 Набор линеек (one-hot · PCA) | — |
| Евклид ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Тень (проведение линии прогноза · среднее) · 7 Разделительная доска (SVM) · 8 Движение (увеличение данных) · 9 Шар (проклятие размерности) · 10 Выравнивание единиц · дуга и хорда · Бесконечный зал в конце коридора (предвосхищение Гильберта) | Поиск ближайшего соседа — Сия (единицы как есть) против Моа (единицы выровнены) → победа Моа |
| Гильберт ① | `h1_arrow_rooms.html` | Входной зал (краткий пересказ Евклида) · 1 Трёхслойная коробка · 2 Оценка совпадения кривых · 3 Длина, расстояние, прямой угол · 4 Зал без пустот (дыра √2, пандус → лестница) · 5 Три вида комнат (ℝⁿ · ℓ² · L²) | — |
| Гильберт ② | `h2_wave_rooms.html` | 6 Набор линеек · 7 Тень · 8 Кусочки волны (Фурье, выступ квадратной волны) · 9 Расширение Пифагора (Парсеваль) · 10 Где применяется (эксперимент в комнате ядер) | Подгонка кривой — Сия (сначала низкие волны) против Моа (сначала крупные куски) → победа Моа (3 : 7 кусков) |
| Гильберт ③ Практика | `h3_practice_rooms.html` | 11 Кабинет сигналов (координаты волн · фильтры, π/4) · 12 Кабинет квантовых измерений (тень² = вероятность, 25% и 75%) · 13 Кабинет калибровки (наименьшие квадраты, (2, 3, 4) → 3) · 14 Кабинет ядер (ядерная гребневая регрессия, σ и λ) — исходный материал «PRACTICAL HILBERT SPACE» 1/4–4/4 | — |

Каждая страница — один HTML-файл (внешний запрос — один шрифт). В конце есть Указатель знаний (`#kg`) и Пакет онтологии и библиографии (`#export`).

## Языки

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите в верхнем меню в окне 🌐 языка или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права
- Инфографики eeanimation «EUCLIDEAN SPACE 01–10», «HILBERT SPACE 01–10», «PRACTICAL HILBERT SPACE 1/4–4/4» — материалы, предоставленные пользователем. Оригинальные рисунки в этот репозиторий не включены; все диаграммы перерисованы заново, с сохранением только композиции и координат. Адрес и дата исходной публикации пока не получены, поэтому указано «не подтверждено».
- Школьная программа по математике и геометрии Министерства образования (сверка названий разделов), Mikolov и др. (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani и др. (2017), Nielsen·Chuang (2010).
- Имена персонажей, сеттинг и иллюстрации не могут использоваться без разрешения правообладателя Ан Сансона.

## Папка
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Пересборка: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="vi"></a>

# hilbert_space_lab — Căn phòng thước kẻ và thước đo góc: từ không gian Euclid đến không gian Hilbert

Loạt giải thích phòng thí nghiệm. Thực tập sinh Sia và Moa lần lượt đi qua các căn phòng trong hành lang do Tiến sĩ dựng, đặt dữ liệu thành các điểm và học cách đọc AI·học máy qua khoảng cách, góc và bóng. Tuân theo kỹ năng của phòng thí nghiệm (ai-lab-explainer-plain, ban ngày·nền trắng) và [Hướng dẫn soạn giải thích tọa độ không gian](docs/SPACE_COORDINATE_GUIDE.md).

- Trang: https://adminmrobo.github.io/hilbert_space_lab/index.vi.html
- Loạt nên xem trước: [Cái bát trên trục tọa độ — Tối ưu mô hình qua bản đồ 3D](https://adminmrobo.github.io/optimization_3d_map/)
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Phần Euclid nằm ở kho lưu trữ độc lập [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 ngôn ngữ), và phần Hilbert trong kho này liên kết tới trang đó.

| Phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Không gian Euclid · Không gian Hilbert | — |
| Euclid 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Kiểm tra hành trang — mặt phẳng tọa độ, Pythagoras, sin·cos, bảng ánh xạ mũi tên loạt Cái bát, 3 câu kiểm tra cuối | — |
| Euclid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Căn phòng n chiều (không gian đặc trưng) · 2 Điểm và mũi tên (embedding) · 3 Khoảng cách (KNN) · 4 Điểm chồng lấn và góc (độ tương đồng cosine) · 5 Bộ thước (one-hot·PCA) | — |
| Euclid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Bóng (kẻ đường dự đoán·trung bình) · 7 Tấm ngăn (SVM) · 8 Chuyển động (tăng dữ liệu) · 9 Quả cầu (lời nguyền chiều cao) · 10 Đồng nhất đơn vị·cung và dây · Căn phòng vô tận cuối hành lang (báo trước Hilbert) | Tìm láng giềng gần nhất — Sia (giữ nguyên đơn vị) vs Moa (đồng nhất đơn vị) → Moa thắng |
| Hilbert ① | `h1_arrow_rooms.html` | Phòng lối vào (tóm tắt Euclid) · 1 Hộp ba tầng · 2 Điểm chồng lấn của đường cong · 3 Độ dài·khoảng cách·góc vuông · 4 Căn phòng không lỗ hổng (lỗ √2, dốc → bậc thang) · 5 Ba loại phòng (ℝⁿ·ℓ²·L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 Bộ thước · 7 Bóng · 8 Mảnh sóng (Fourier, phần nhô ra của sóng vuông) · 9 Pythagoras mở rộng (Parseval) · 10 Nơi ứng dụng (thí nghiệm phòng hạt nhân) | Khớp đường cong — Sia (từ sóng tần thấp) vs Moa (từ mảnh lớn) → Moa thắng (3 : 7 mảnh) |
| Hilbert ③ Thực hành | `h3_practice_rooms.html` | 11 Phòng tín hiệu (tọa độ sóng·bộ lọc, π/4) · 12 Phòng đo lượng tử (bóng² = xác suất, 25%·75%) · 13 Phòng hiệu chỉnh (bình phương tối thiểu, (2, 3, 4) → 3) · 14 Phòng hạt nhân (hồi quy ridge hạt nhân, σ·λ) — dữ liệu gốc 「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

Mọi trang đều là một file HTML đơn (chỉ một yêu cầu ra ngoài là phông chữ), cuối trang có Chỉ mục tri thức (`#kg`) và Gói bản thể học · thư mục (`#export`).

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên trạng.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền
- Infographic của eeanimation 「EUCLIDEAN SPACE 01~10」, 「HILBERT SPACE 01~10」, 「PRACTICAL HILBERT SPACE 1/4~4/4」 — tài liệu do người dùng cung cấp. Hình gốc không đưa vào kho này; các biểu đồ đều được vẽ lại theo bố cục và tọa độ. Địa chỉ và ngày đăng bài gốc chưa nhận được nên ghi là "chưa xác nhận".
- Chương trình toán·hình học phổ thông của Bộ Giáo dục Hàn Quốc (đối chiếu tên đơn nguyên), Mikolov và cộng sự (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani và cộng sự (2017), Nielsen·Chuang (2010).
- Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

## Thư mục
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Tạo lại: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# hilbert_space_lab — Căn phòng thước kẻ và thước đo góc: từ không gian Euclid đến không gian Hilbert

Loạt giải thích phòng thí nghiệm. Thực tập sinh Sia và Moa lần lượt đi qua các căn phòng trong hành lang do Tiến sĩ dựng, đặt dữ liệu thành các điểm và học cách đọc AI·học máy qua khoảng cách, góc và bóng. Tuân theo kỹ năng của phòng thí nghiệm (ai-lab-explainer-plain, ban ngày·nền trắng) và [Hướng dẫn soạn giải thích tọa độ không gian](docs/SPACE_COORDINATE_GUIDE.md).

- Trang: https://adminmrobo.github.io/hilbert_space_lab/index.vi.html
- Loạt nên xem trước: [Cái bát trên trục tọa độ — Tối ưu mô hình qua bản đồ 3D](https://adminmrobo.github.io/optimization_3d_map/)
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Phần Euclid nằm ở kho lưu trữ độc lập [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 ngôn ngữ), và phần Hilbert trong kho này liên kết tới trang đó.

| Phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Không gian Euclid · Không gian Hilbert | — |
| Euclid 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Kiểm tra hành trang — mặt phẳng tọa độ, Pythagoras, sin·cos, bảng ánh xạ mũi tên loạt Cái bát, 3 câu kiểm tra cuối | — |
| Euclid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Căn phòng n chiều (không gian đặc trưng) · 2 Điểm và mũi tên (embedding) · 3 Khoảng cách (KNN) · 4 Điểm chồng lấn và góc (độ tương đồng cosine) · 5 Bộ thước (one-hot·PCA) | — |
| Euclid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Bóng (kẻ đường dự đoán·trung bình) · 7 Tấm ngăn (SVM) · 8 Chuyển động (tăng dữ liệu) · 9 Quả cầu (lời nguyền chiều cao) · 10 Đồng nhất đơn vị·cung và dây · Căn phòng vô tận cuối hành lang (báo trước Hilbert) | Tìm láng giềng gần nhất — Sia (giữ nguyên đơn vị) vs Moa (đồng nhất đơn vị) → Moa thắng |
| Hilbert ① | `h1_arrow_rooms.html` | Phòng lối vào (tóm tắt Euclid) · 1 Hộp ba tầng · 2 Điểm chồng lấn của đường cong · 3 Độ dài·khoảng cách·góc vuông · 4 Căn phòng không lỗ hổng (lỗ √2, dốc → bậc thang) · 5 Ba loại phòng (ℝⁿ·ℓ²·L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 Bộ thước · 7 Bóng · 8 Mảnh sóng (Fourier, phần nhô ra của sóng vuông) · 9 Pythagoras mở rộng (Parseval) · 10 Nơi ứng dụng (thí nghiệm phòng hạt nhân) | Khớp đường cong — Sia (từ sóng tần thấp) vs Moa (từ mảnh lớn) → Moa thắng (3 : 7 mảnh) |
| Hilbert ③ Thực hành | `h3_practice_rooms.html` | 11 Phòng tín hiệu (tọa độ sóng·bộ lọc, π/4) · 12 Phòng đo lượng tử (bóng² = xác suất, 25%·75%) · 13 Phòng hiệu chỉnh (bình phương tối thiểu, (2, 3, 4) → 3) · 14 Phòng hạt nhân (hồi quy ridge hạt nhân, σ·λ) — dữ liệu gốc 「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

Mọi trang đều là một file HTML đơn (chỉ một yêu cầu ra ngoài là phông chữ), cuối trang có Chỉ mục tri thức (`#kg`) và Gói bản thể học · thư mục (`#export`).

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên trạng.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền
- Infographic của eeanimation 「EUCLIDEAN SPACE 01~10」, 「HILBERT SPACE 01~10」, 「PRACTICAL HILBERT SPACE 1/4~4/4」 — tài liệu do người dùng cung cấp. Hình gốc không đưa vào kho này; các biểu đồ đều được vẽ lại theo bố cục và tọa độ. Địa chỉ và ngày đăng bài gốc chưa nhận được nên ghi là "chưa xác nhận".
- Chương trình toán·hình học phổ thông của Bộ Giáo dục Hàn Quốc (đối chiếu tên đơn nguyên), Mikolov và cộng sự (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani và cộng sự (2017), Nielsen·Chuang (2010).
- Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

## Thư mục
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Tạo lại: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="en"></a>

# hilbert_space_lab — The room of ruler and protractor: from Euclidean space to Hilbert space

A lab explainer series. Intern Sia and Moa pass through the rooms along the corridor of the Doctor's lab one by one, learning to read AI and machine learning through distance, angle, and shadow by placing data as points. Follows the lab skill (ai-lab-explainer-plain, daytime lab, white background) and the [Spatial coordinate explainer production guide](docs/SPACE_COORDINATE_GUIDE.md).

- Site: https://adminmrobo.github.io/hilbert_space_lab/index.en.html
- Recommended series to read first: [A bowl on the coordinate axes — model optimization through a 3D map](https://adminmrobo.github.io/optimization_3d_map/)
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

The Euclidean part lives in a standalone repository, [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 languages), and the Hilbert part in this repository links to that page.

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | Euclidean space · Hilbert space | — |
| Euclidean Part 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Bag check — coordinate plane, Pythagoras, sin/cos, the arrow correspondence table from the bowl series, and 3 final check questions | — |
| Euclidean ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 The n-dimensional room (feature space) · 2 Points and arrows (embedding) · 3 Distance (KNN) · 4 Overlap score and angle (cosine similarity) · 5 The ruler set (one-hot, PCA) | — |
| Euclidean ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Shadows (drawing prediction lines, averages) · 7 The dividing board (SVM) · 8 Movement (data augmentation) · 9 The ball (curse of dimensionality) · 10 Matching units, arcs and chords · The endless room at the end of the corridor (preview of Hilbert) | Finding the nearest neighbor — Sia (raw units) vs Moa (units matched) → Moa wins |
| Hilbert ① | `h1_arrow_rooms.html` | Entrance room (Euclidean summary) · 1 The three-layer box · 2 Overlap score of curves · 3 Length, distance, right angles · 4 The room with no gaps (the √2 hole, ramp → stairs) · 5 Three kinds of rooms (ℝⁿ, ℓ², L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 The ruler set · 7 Shadows · 8 Wave pieces (Fourier, the bumps of a square wave) · 9 Extension of Pythagoras (Parseval) · 10 Where it is used (the kernel room experiment) | Fitting a curve — Sia (start with low waves) vs Moa (start with big pieces) → Moa wins (3 : 7 pieces) |
| Hilbert ③ Practice | `h3_practice_rooms.html` | 11 Signal room (wave coordinates & filters, π/4) · 12 Quantum measurement room (shadow² = probability, 25% and 75%) · 13 Calibration room (least squares, (2, 3, 4) → 3) · 14 Kernel workroom (kernel ridge regression, σ and λ) — source "PRACTICAL HILBERT SPACE" 1/4–4/4 | — |

Every page is a single HTML file (one external request for the font), and at the end there are the knowledge index (`#kg`) and the ontology & bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you open a translation URL directly, it opens as is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source materials and copyright
- The eeanimation infographics "EUCLIDEAN SPACE 01–10", "HILBERT SPACE 01–10", and "PRACTICAL HILBERT SPACE 1/4–4/4" were supplied by the user. The original images are not included in this repository; all diagrams were redrawn following only their composition and coordinates. The original post address and date have not been received yet, so they are marked "unconfirmed".
- Korean Ministry of Education high school mathematics and geometry curriculum (unit name cross-check), Mikolov et al. (2013), Cortes & Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf & Smola (2002), Vaswani et al. (2017), Nielsen & Chuang (2010).
- The character names, settings, and illustrations cannot be used without permission from the copyright holder, Ahn Sangsun.

## Folder
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Rebuild: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="zh"></a>

# hilbert_space_lab — 尺与量角器的房间：从欧几里得空间到希尔伯特空间

实验室讲解系列。实习生西娅与茉雅依次穿过博士建造的实验室走廊房间，把数据看作点，用距离、角度与阴影来理解人工智能与机器学习。遵循实验室技能（ai-lab-explainer-plain，白天的实验室、白底）以及[空间坐标讲解制作指南](docs/SPACE_COORDINATE_GUIDE.md)。

- 站点：https://adminmrobo.github.io/hilbert_space_lab/index.zh.html
- 建议先看的系列：[坐标轴上的容器——用三维地图看模型优化](https://adminmrobo.github.io/optimization_3d_map/)
- 撰文 · 安相善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

欧几里得篇位于独立仓库 [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7种语言），本仓库的希尔伯特篇会链接到那里。

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 欧几里得空间 · 希尔伯特空间 | — |
| 欧几里得第0篇 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 行囊检查——坐标平面·勾股定理·sin·cos，容器系列箭头对照表，最后3道检查题 | — |
| 欧几里得 ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n维房间（特征空间）· 2 点与箭头（嵌入）· 3 距离（KNN）· 4 重叠分数与角度（余弦相似度）· 5 尺子组（独热·PCA） | — |
| 欧几里得 ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 阴影（画预测线·平均）· 7 分界板（SVM）· 8 移动（增加数据）· 9 球（维数灾难）· 10 统一单位·弧与弦 · 走廊尽头的无尽房间（希尔伯特预告） | 寻找最近邻——西娅（保持原单位）vs 茉雅（统一单位）→ 茉雅胜 |
| 希尔伯特 ① | `h1_arrow_rooms.html` | 入口房间（欧几里得概要）· 1 三层箱子 · 2 曲线的重叠分数 · 3 长度·距离·直角 · 4 没有空隙的房间（√2 的洞，坡道 → 台阶）· 5 三种房间（ℝⁿ·ℓ²·L²） | — |
| 希尔伯特 ② | `h2_wave_rooms.html` | 6 尺子组 · 7 阴影 · 8 波形碎片（傅里叶，方波的凸起）· 9 勾股定理的扩展（帕塞瓦尔）· 10 应用场景（核方法房间实验） | 拟合曲线——西娅（从低频波开始）vs 茉雅（从大碎片开始）→ 茉雅胜（3：7 碎片） |
| 希尔伯特 ③ 实战 | `h3_practice_rooms.html` | 11 信号室（波形坐标·滤波，π/4）· 12 量子测量室（阴影² = 概率，25%·75%）· 13 校正室（最小二乘，(2, 3, 4) → 3）· 14 核工作室（核岭回归，σ·λ）——原始资料「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

每个页面都是单一 HTML（外部请求仅一个字体），末尾有知识索引（`#kg`）与本体·文献包（`#export`）。

## 语言

本系列有韩语原版及6种外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 等形式，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权
- eeanimation 信息图「EUCLIDEAN SPACE 01~10」「HILBERT SPACE 01~10」「PRACTICAL HILBERT SPACE 1/4~4/4」——为用户提供的资料。本仓库未收录原图，所有示意图均仅依据构图与坐标重新绘制。原帖地址与发布日期尚未获得，记为“未确认”。
- 教育部高中数学·几何课程标准（单元名称对照）、Mikolov 等（2013）、Cortes·Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf·Smola（2002）、Vaswani 等（2017）、Nielsen·Chuang（2010）。
- 角色名、设定与插图未经版权所有者安相善许可，不得使用。

## 文件夹
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
重新构建：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ja"></a>

# hilbert_space_lab — 定規と分度器の部屋：ユークリッド空間からヒルベルト空間まで

研究室の解説シリーズ。インターンのシアとモアが、博士が作った研究室の廊下の部屋を一つずつ通り抜け、データを点として置き、距離・角度・影で人工知能・機械学習を読む方法を学びます。研究室のスキル（ai-lab-explainer-plain、昼の研究室・白い背景）と[空間座標解説の制作指針書](docs/SPACE_COORDINATE_GUIDE.md)に従っています。

- サイト：https://adminmrobo.github.io/hilbert_space_lab/index.ja.html
- 先に見るとよいシリーズ：[座標軸の上の器 — 3Dマップで見るモデル最適化](https://adminmrobo.github.io/optimization_3d_map/)
- 執筆・アン・サンソン（(株)M-Robo 代表）· [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

ユークリッド編は独立リポジトリ [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab)（7言語）にあり、このリポジトリのヒルベルト編がそのページへリンクしています。

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | ユークリッド空間 · ヒルベルト空間 | — |
| ユークリッド0編 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | 持ち物チェック — 座標平面・ピタゴラス・sin・cos、器シリーズの矢印対応表、最後の確認3問 | — |
| ユークリッド① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n次元の部屋（特徴空間）· 2 点と矢印（埋め込み）· 3 距離（KNN）· 4 重なりスコアと角度（コサイン類似度）· 5 定規セット（ワンホット・PCA） | — |
| ユークリッド② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 影（予測線を引く・平均）· 7 仕切り板（SVM）· 8 動き（データを増やす）· 9 球（次元の呪い）· 10 単位合わせ・弧と弦 · 廊下の果ての果てしない部屋（ヒルベルト予告） | 最も近い隣人探し — シア（単位のまま）対 モア（単位を合わせる）→ モアの勝ち |
| ヒルベルト① | `h1_arrow_rooms.html` | 入口の部屋（ユークリッドの要約）· 1 三重の箱 · 2 曲線の重なりスコア · 3 長さ・距離・直角 · 4 隙間のない部屋（√2の穴、スロープ→階段）· 5 三種類の部屋（ℝⁿ・ℓ²・L²） | — |
| ヒルベルト② | `h2_wave_rooms.html` | 6 定規セット · 7 影 · 8 波の断片（フーリエ、矩形波の出っ張り）· 9 ピタゴラスの拡張（パーセヴァル）· 10 使われる場所（カーネルの部屋の実験） | 曲線当て — シア（低い波から）対 モア（大きな断片から）→ モアの勝ち（3：7の断片） |
| ヒルベルト③ 実践 | `h3_practice_rooms.html` | 11 信号室（波の座標・フィルター、π/4）· 12 量子測定室（影² = 確率、25%・75%）· 13 補正室（最小二乗法、(2, 3, 4) → 3）· 14 カーネル作業室（カーネルリッジ回帰、σ・λ）— 原資料「PRACTICAL HILBERT SPACE」1/4〜4/4 | — |

すべてのページは単一のHTML（外部リクエストはフォント一つ）で、末尾に知識索引（`#kg`）とオントロジー・書誌パッケージ（`#export`）があります。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開いて見る |
|---|---|---|
| 한국어 | `index.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開いて見る](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 元資料と著作権
- eeanimation のインフォグラフィック「EUCLIDEAN SPACE 01〜10」「HILBERT SPACE 01〜10」「PRACTICAL HILBERT SPACE 1/4〜4/4」——ユーザーが提供した資料です。原画はこのリポジトリに入れておらず、図は構図と座標に沿ってすべて描き直しました。元の投稿アドレス・掲載日はまだ受け取っていないため「未確認」と記しています。
- 教育部の高等学校数学・幾何教育課程（単元名の照合）、Mikolov ほか（2013）、Cortes・Vapnik（1995）、Bellman（1961）、Kreyszig（1978）、Schölkopf・Smola（2002）、Vaswani ほか（2017）、Nielsen・Chuang（2010）。
- キャラクター名・設定・絵は、著作権者のアン・サンソンの許可なく使用できません。

## フォルダ
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
作り直し：`python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="uz"></a>

# hilbert_space_lab — Chizgʻich va transportir xonasi: Evklid fazosidan Hilbert fazosigacha

Laboratoriya izohlari seriyasi. Stajyorlar Sia va Moa doktor yaratgan laboratoriya koridoridagi xonalarni birma-bir kezib, maʼlumotlarni nuqta sifatida joylashtiradi va masofa, burchak hamda soyalar orqali sunʼiy intellekt va mashinaviy oʻqitishni qanday oʻqishni oʻrganadi. Laboratoriya koʻnikmasi (ai-lab-explainer-plain, kunduzgi laboratoriya, oq fon) va [Fazoviy koordinata izohi ishlab chiqish qoʻllanmasi](docs/SPACE_COORDINATE_GUIDE.md) asosida yaratilgan.

- Sayt: https://adminmrobo.github.io/hilbert_space_lab/index.uz.html
- Avval koʻrish tavsiya etiladigan seriya: [Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish](https://adminmrobo.github.io/optimization_3d_map/)
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Evklid qismi mustaqil omborda [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 tilda) joylashgan, bu omboridagi Hilbert qismi oʻsha sahifaga havola beradi.

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Evklid fazosi · Gilbert fazosi | — |
| Evklid 0-qism | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Sumka tekshiruvi — koordinata tekisligi, Pifagor, sin va cos, idish seriyasi strelkalari jadvali, yakuniy 3 savol | — |
| Evklid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 n oʻlchovli xona (xususiyatlar fazosi) · 2 nuqta va strelka (embedding) · 3 masofa (KNN) · 4 oʻxshashlik bali va burchak (kosinus oʻxshashligi) · 5 oʻlchov toʻplami (one-hot · PCA) | — |
| Evklid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 soya (bashorat chizigʻi · oʻrtacha) · 7 boʻluvchi taxta (SVM) · 8 harakat (maʼlumotni koʻpaytirish) · 9 shar (oʻlchovlar lanati) · 10 birlikni moslash, yoy va vatar · Koridor oxiridagi cheksiz xona (Hilbert uchun ogohlantirish) | Eng yaqin qoʻshnini topish — Sia (birlik oʻzgarishsiz) va Moa (birlik moslangan) → Moa gʻalaba qozonadi |
| Hilbert ① | `h1_arrow_rooms.html` | Kirish xonasi (Evklidning qisqacha bayoni) · 1 uch qatlamli quti · 2 egri chiziqning oʻxshashlik bali · 3 uzunlik, masofa va toʻgʻri burchak · 4 boʻshliqsiz xona (√2 teshigi, qiyalik → zinapoya) · 5 uch xil xona (ℝⁿ · ℓ² · L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 oʻlchov toʻplami · 7 soya · 8 toʻlqin boʻlaklari (Furye, toʻrtburchak toʻlqinning chiqib turishi) · 9 Pifagorning kengaytmasi (Parseval) · 10 qoʻllanish joylari (yadro xonasi tajribasi) | Egri chiziqni taxminlash — Sia (past toʻlqindan) va Moa (katta boʻlakdan) → Moa gʻalaba qozonadi (3 : 7 boʻlak) |
| Hilbert ③ amaliy | `h3_practice_rooms.html` | 11 signal xonasi (toʻlqin koordinatalari, filtr, π/4) · 12 kvant oʻlchash xonasi (soya², ehtimollik, 25% va 75%) · 13 tuzatish xonasi (eng kichik kvadratlar, (2, 3, 4) → 3) · 14 yadro ish xonasi (yadro hijriy regressiyasi, σ va λ) — manba «PRACTICAL HILBERT SPACE» 1/4~4/4 | — |

Har bir sahifa bitta HTML fayl (tashqi soʻrov — bitta shrift), oxirida bilimlar indeksi (`#kg`) va ontologiya va bibliografiya toʻplami (`#export`) bor.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqoridagi menyusidagi 🌐 til tanlash oynasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba materiallari va mualliflik huquqi
- eeanimation infografikalari «EUCLIDEAN SPACE 01~10», «HILBERT SPACE 01~10», «PRACTICAL HILBERT SPACE 1/4~4/4» — foydalanuvchi taqdim etgan materiallar. Asl rasmlar bu omborga joylashtirilmagan, sxemalar esa faqat kompozitsiya va koordinatalar boʻyicha qayta chizilgan. Asl post manzili va sanasi hali olinmagani uchun «Nomaʼlum» deb yozilgan.
- Koreya Respublikasi Taʼlim vazirligining oʻrta maktab matematikasi va geometriya oʻquv dasturi (bob nomlarini solishtirish), Mikolov va boshqalar (2013), Cortes va Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf va Smola (2002), Vaswani va boshqalar (2017), Nielsen va Chuang (2010).
- Personaj nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

## Papka
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Qayta yaratish: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="ru"></a>

# hilbert_space_lab — Комната линейки и транспортира: от евклидова пространства до гильбертова

Серия пояснений от лаборатории. Стажёрки Сия и Моа проходят комнаты в коридоре лаборатории, созданной доктором, и по одной учатся читать искусственный интеллект и машинное обучение через точки данных, расстояния, углы и тени. Следует стилю лаборатории (ai-lab-explainer-plain, дневная лаборатория, белый фон) и [Руководству по созданию пояснений о координатах пространства](docs/SPACE_COORDINATE_GUIDE.md).

- Сайт: https://adminmrobo.github.io/hilbert_space_lab/index.ru.html
- Серия, которую стоит посмотреть раньше: [Сосуды на осях координат — оптимизация моделей на 3D-карте](https://adminmrobo.github.io/optimization_3d_map/)
- Текст · Ан Сансон (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Евклидова часть находится в отдельном репозитории [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 языков), а гильбертова часть этого репозитория ведёт на её страницу.

| Часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Евклидово пространство · Гильбертово пространство | — |
| Евклид, часть 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Проверка багажа — координатная плоскость, Пифагор, sin и cos, таблица соответствия стрелок серии о сосудах, 3 итоговых вопроса | — |
| Евклид ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Комната n-мерного пространства (пространство признаков) · 2 Точка и стрелка (эмбеддинг) · 3 Расстояние (KNN) · 4 Оценка совпадения и угол (косинусное сходство) · 5 Набор линеек (one-hot · PCA) | — |
| Евклид ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Тень (проведение линии прогноза · среднее) · 7 Разделительная доска (SVM) · 8 Движение (увеличение данных) · 9 Шар (проклятие размерности) · 10 Выравнивание единиц · дуга и хорда · Бесконечный зал в конце коридора (предвосхищение Гильберта) | Поиск ближайшего соседа — Сия (единицы как есть) против Моа (единицы выровнены) → победа Моа |
| Гильберт ① | `h1_arrow_rooms.html` | Входной зал (краткий пересказ Евклида) · 1 Трёхслойная коробка · 2 Оценка совпадения кривых · 3 Длина, расстояние, прямой угол · 4 Зал без пустот (дыра √2, пандус → лестница) · 5 Три вида комнат (ℝⁿ · ℓ² · L²) | — |
| Гильберт ② | `h2_wave_rooms.html` | 6 Набор линеек · 7 Тень · 8 Кусочки волны (Фурье, выступ квадратной волны) · 9 Расширение Пифагора (Парсеваль) · 10 Где применяется (эксперимент в комнате ядер) | Подгонка кривой — Сия (сначала низкие волны) против Моа (сначала крупные куски) → победа Моа (3 : 7 кусков) |
| Гильберт ③ Практика | `h3_practice_rooms.html` | 11 Кабинет сигналов (координаты волн · фильтры, π/4) · 12 Кабинет квантовых измерений (тень² = вероятность, 25% и 75%) · 13 Кабинет калибровки (наименьшие квадраты, (2, 3, 4) → 3) · 14 Кабинет ядер (ядерная гребневая регрессия, σ и λ) — исходный материал «PRACTICAL HILBERT SPACE» 1/4–4/4 | — |

Каждая страница — один HTML-файл (внешний запрос — один шрифт). В конце есть Указатель знаний (`#kg`) и Пакет онтологии и библиографии (`#export`).

## Языки

Эту серию можно читать в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: выберите в верхнем меню в окне 🌐 языка или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переводной версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права
- Инфографики eeanimation «EUCLIDEAN SPACE 01–10», «HILBERT SPACE 01–10», «PRACTICAL HILBERT SPACE 1/4–4/4» — материалы, предоставленные пользователем. Оригинальные рисунки в этот репозиторий не включены; все диаграммы перерисованы заново, с сохранением только композиции и координат. Адрес и дата исходной публикации пока не получены, поэтому указано «не подтверждено».
- Школьная программа по математике и геометрии Министерства образования (сверка названий разделов), Mikolov и др. (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani и др. (2017), Nielsen·Chuang (2010).
- Имена персонажей, сеттинг и иллюстрации не могут использоваться без разрешения правообладателя Ан Сансона.

## Папка
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Пересборка: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`

---

<a id="vi"></a>

# hilbert_space_lab — Căn phòng thước kẻ và thước đo góc: từ không gian Euclid đến không gian Hilbert

Loạt giải thích phòng thí nghiệm. Thực tập sinh Sia và Moa lần lượt đi qua các căn phòng trong hành lang do Tiến sĩ dựng, đặt dữ liệu thành các điểm và học cách đọc AI·học máy qua khoảng cách, góc và bóng. Tuân theo kỹ năng của phòng thí nghiệm (ai-lab-explainer-plain, ban ngày·nền trắng) và [Hướng dẫn soạn giải thích tọa độ không gian](docs/SPACE_COORDINATE_GUIDE.md).

- Trang: https://adminmrobo.github.io/hilbert_space_lab/index.vi.html
- Loạt nên xem trước: [Cái bát trên trục tọa độ — Tối ưu mô hình qua bản đồ 3D](https://adminmrobo.github.io/optimization_3d_map/)
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

Phần Euclid nằm ở kho lưu trữ độc lập [adminmrobo/euclidean_space_lab](https://github.com/adminmrobo/euclidean_space_lab) (7 ngôn ngữ), và phần Hilbert trong kho này liên kết tới trang đó.

| Phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Không gian Euclid · Không gian Hilbert | — |
| Euclid 0 | [euclidean_space_lab `00_orientation.html`](https://adminmrobo.github.io/euclidean_space_lab/00_orientation.html) | Kiểm tra hành trang — mặt phẳng tọa độ, Pythagoras, sin·cos, bảng ánh xạ mũi tên loạt Cái bát, 3 câu kiểm tra cuối | — |
| Euclid ① | [euclidean_space_lab `01_ruler_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/01_ruler_rooms.html) | 1 Căn phòng n chiều (không gian đặc trưng) · 2 Điểm và mũi tên (embedding) · 3 Khoảng cách (KNN) · 4 Điểm chồng lấn và góc (độ tương đồng cosine) · 5 Bộ thước (one-hot·PCA) | — |
| Euclid ② | [euclidean_space_lab `02_shadow_rooms.html`](https://adminmrobo.github.io/euclidean_space_lab/02_shadow_rooms.html) | 6 Bóng (kẻ đường dự đoán·trung bình) · 7 Tấm ngăn (SVM) · 8 Chuyển động (tăng dữ liệu) · 9 Quả cầu (lời nguyền chiều cao) · 10 Đồng nhất đơn vị·cung và dây · Căn phòng vô tận cuối hành lang (báo trước Hilbert) | Tìm láng giềng gần nhất — Sia (giữ nguyên đơn vị) vs Moa (đồng nhất đơn vị) → Moa thắng |
| Hilbert ① | `h1_arrow_rooms.html` | Phòng lối vào (tóm tắt Euclid) · 1 Hộp ba tầng · 2 Điểm chồng lấn của đường cong · 3 Độ dài·khoảng cách·góc vuông · 4 Căn phòng không lỗ hổng (lỗ √2, dốc → bậc thang) · 5 Ba loại phòng (ℝⁿ·ℓ²·L²) | — |
| Hilbert ② | `h2_wave_rooms.html` | 6 Bộ thước · 7 Bóng · 8 Mảnh sóng (Fourier, phần nhô ra của sóng vuông) · 9 Pythagoras mở rộng (Parseval) · 10 Nơi ứng dụng (thí nghiệm phòng hạt nhân) | Khớp đường cong — Sia (từ sóng tần thấp) vs Moa (từ mảnh lớn) → Moa thắng (3 : 7 mảnh) |
| Hilbert ③ Thực hành | `h3_practice_rooms.html` | 11 Phòng tín hiệu (tọa độ sóng·bộ lọc, π/4) · 12 Phòng đo lượng tử (bóng² = xác suất, 25%·75%) · 13 Phòng hiệu chỉnh (bình phương tối thiểu, (2, 3, 4) → 3) · 14 Phòng hạt nhân (hồi quy ridge hạt nhân, σ·λ) — dữ liệu gốc 「PRACTICAL HILBERT SPACE」 1/4~4/4 | — |

Mọi trang đều là một file HTML đơn (chỉ một yêu cầu ra ngoài là phông chữ), cuối trang có Chỉ mục tri thức (`#kg`) và Gói bản thể học · thư mục (`#export`).

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên trạng.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/hilbert_space_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền
- Infographic của eeanimation 「EUCLIDEAN SPACE 01~10」, 「HILBERT SPACE 01~10」, 「PRACTICAL HILBERT SPACE 1/4~4/4」 — tài liệu do người dùng cung cấp. Hình gốc không đưa vào kho này; các biểu đồ đều được vẽ lại theo bố cục và tọa độ. Địa chỉ và ngày đăng bài gốc chưa nhận được nên ghi là "chưa xác nhận".
- Chương trình toán·hình học phổ thông của Bộ Giáo dục Hàn Quốc (đối chiếu tên đơn nguyên), Mikolov và cộng sự (2013), Cortes·Vapnik (1995), Bellman (1961), Kreyszig (1978), Schölkopf·Smola (2002), Vaswani và cộng sự (2017), Nielsen·Chuang (2010).
- Tên nhân vật, thiết lập và hình vẽ không được sử dụng khi chưa có sự cho phép của tác giả bản quyền Ahn Sangsun.

## Thư mục
```
.
├─ index.html · h1_arrow_rooms.html · h2_wave_rooms.html · h3_practice_rooms.html (힐베르트)   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ idx·h1·h2·h3 .src.html   페이지 원본
│  ├─ common.css · common.js   공용 디자인·모듈 (optimization_3d_map에서 가져와 방 짜임 추가)
│  ├─ plane.js                 2D 좌표평면 도우미 (점 끌기)
│  ├─ geo.js                   유클리드 계산 모듈 (거리·내적·그림자·가름판·껍질 비율·대결 데이터)
│  ├─ hgeo.js                  힐베르트 계산 모듈 (곡선 내적·경사로·급수·푸리에·파스발·커널·대결)
│  ├─ kg_defs.py → kg_*/refs_*/meta_*.json   지식 색인·서지 정의
│  ├─ kgx.js · backbone.json · sprites96.js   꾸러미 모듈·AI 영역 뼈대·캐릭터 그림
│  └─ build.js                 조립: node build/build.js
├─ code/
│  ├─ check_euclid.js          geo.js(힐베르트 편도 씀) 숫자 검산 (node code/check_euclid.js)
│  ├─ check_hilbert.js         힐베르트 숫자 검산 (node code/check_hilbert.js)
│  └─ shot.py                  화면 점검 390·1280px (python3 code/shot.py 파일 390 1280)
└─ docs/
   ├─ SPACE_COORDINATE_GUIDE.md   공간 좌표 해설 제작 지침서 (범용)
   ├─ PLAN_euclidean_space.md     유클리드 편 기획·제작 기록
   ├─ PLAN_hilbert_space.md       힐베르트 편 기획안 v1.4
   └─ COVER_PROMPTS.md            표지 그림 지시문 (유클리드·힐베르트)
```
Tạo lại: `python3 build/kg_defs.py && node build/build.js && node code/check_euclid.js && node code/check_hilbert.js && node code/check_ext.js`
