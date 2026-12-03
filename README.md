<div align="center">

# Hi, I'm sol

**开发本地优先的 AI Agent、代码视频工具和日常工程技能。**
<br />
Building local-first AI agents, code-driven video tools, and practical engineering skills.

<p align="center">
  <a href="https://github.com/solplum/lzl-skill">
    <img src="https://img.shields.io/badge/lzl--skill-Agent%20Skills-FF5722?style=for-the-badge&logo=awesomelists&logoColor=white" alt="lzl-skill" />
  </a>
  <a href="#代表项目">
    <img src="https://img.shields.io/badge/Featured-Projects-4CAF50?style=for-the-badge" alt="Featured Projects" />
  </a>
  <a href="#更多工具">
    <img src="https://img.shields.io/badge/More-Tools-2196F3?style=for-the-badge" alt="More Tools" />
  </a>
</p>

</div>

---

## 代表项目

### 1. [云开 Yunkai · 本地手机 AI Agent](https://github.com/solplum/yunkai)

> 运行在手机本地的 AI 助手，提供 Android 和 HarmonyOS NEXT 双端原生实现。能读取当前屏幕内容、拆解多步操作并保存长期记忆，数据全部留在设备本地。

<div align="center">
  <img src="https://raw.githubusercontent.com/solplum/yunkai/main/docs/screenshots/demo.gif" alt="云开真机操作演示" width="340px" style="border-radius: 12px; box-shadow: 0 8px 24px rgba(0,0,0,0.12);" />
  <p><em>悬浮球唤起，读取屏幕控件结构，先展示操作计划卡再逐条确认执行。</em></p>
</div>

以下是云开在真机上的主要能力。

- **读懂屏幕再回答。** 通过无障碍与系统服务读取当前页面内容，支持跨应用提问与操作。
- **先看计划再动手。** 把自然语言拆成多步操作并展示计划预览卡，经你批准后再逐步执行。
- **数据留在设备本地。** API Key、上下文和向量记忆都保存在手机本地。

---

### 2. [anything2video v8.0 · 用代码把主题做成定制动画视频](https://github.com/solplum/anything2video)

> 给它一个主题、网页、PDF 或代码仓库，再选一种视觉风格，AI Agent 会先查阅资料并写稿，再用 Remotion 编写专属画面代码，导出带旁白、拟音、配乐和字幕的 30 fps MP4 视频。

<div align="center">
  <table>
    <tr>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/styles/anatomy/STYLE.md">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/anatomy.jpg" width="240" alt="结构解剖 3D" /><br>
          <b>结构解剖 · Three.js 3D</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/styles/shadow-puppet/STYLE.md">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/shadow-puppet.jpg" width="240" alt="皮影戏台" /><br>
          <b>皮影戏台 · 东方戏影</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/styles/jojo/STYLE.md">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/jojo.jpg" width="240" alt="硬派漫画" /><br>
          <b>硬派漫画 · 漫画与游戏</b>
        </a>
      </td>
    </tr>
    <tr>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/styles/chalkboard/STYLE.md">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/chalkboard.jpg" width="240" alt="板书讲解" /><br>
          <b>板书讲解 · 手造介质</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/styles/archive-dossier/STYLE.md">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/archive-dossier.jpg" width="240" alt="档案调查" /><br>
          <b>档案调查 · 真实档案</b>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/solplum/anything2video/blob/main/styles/diorama/STYLE.md">
          <img src="https://raw.githubusercontent.com/solplum/anything2video/main/samples/posters/diorama.jpg" width="240" alt="微缩沙盘" /><br>
          <b>微缩沙盘 · 3D 与 Blender</b>
        </a>
      </td>
    </tr>
  </table>
  <p><em>6 个视觉世界共 18 种风格，全部随库附带音频，免 API Key 即可在 Remotion Studio 播放和拖动预览。</em></p>
</div>

从输入素材到成片导出，anything2video 提供完整的本地制作流程。

- **给主题就能出片，给资料能做深。** 只说一句话和风格名，默认输出 45 到 60 秒中文 16:9 横屏成片。需要时可导入网页、PDF、Markdown、GitHub 仓库、真实截图或自带干声录音，也能制作 9:16 竖屏和 2 到 5 分钟长视频。
- **画面由代码绘制，字清图准。** 每部片按稿件单独编写 Remotion 场景代码，手写风格按真实笔顺书写，3D 风格通过 Three.js 精确运动，避免幻灯片套模板和普通 AI 视频常见的文字乱码、画面闪烁。
- **出片前自动体检，返工不用整片重渲。** 导出后自动检查音画同步、音量不爆音、黑屏静音、屏幕字号与停留可读时间、字幕防遮挡、画面节奏和帧一致性。需要把控画面时可先审分镜，后期改词也能只重渲改动的段落。
- **免 API Key 试看，免费配音上手。** 安装模板依赖后运行 `npm --prefix template run studio` 即可免 API Key 试看全部 18 部示范片。制作自己的视频默认使用联网免费的 Edge TTS 和随库自带的可商用配乐，详见 [上手指南](https://github.com/solplum/anything2video/blob/main/docs/getting-started.md) 和 [技术契约](https://github.com/solplum/anything2video/blob/main/TECHNIQUE.md)。

---

### 3. [high-confidence-mingli-skill · 三盘交叉命理分析技能](https://github.com/solplum/high-confidence-mingli-skill)

> 用八字、紫微斗数和七政四余三套盘面交叉核对的命理对话技能。输出附带置信度约束，采用克制语气，支持通用 `SKILL.md` 规范。

<div align="center">
  <img src="https://raw.githubusercontent.com/solplum/fortune-observatory/main/apps/observatory/src/assets/observatory-hero-v1.png" alt="看运观测台" width="600px" style="border-radius: 10px;" />
  <p><em>结合古籍原典与高精度天文星历排盘，不做恐吓式解读。</em></p>
</div>

配套开源网站为 [看运观测台 (fortune-observatory)](https://github.com/solplum/fortune-observatory)，集成高精度天文星历排盘与多套视觉主题。

---

## 更多工具

下面这些开源工具覆盖代码审查、工作整理、界面改造和日常复盘。

| 应用场景 | 项目 | 做什么 |
| :--- | :--- | :--- |
| 代码与内容审查 | [logic-review](https://github.com/solplum/logic-review) | 按 11 项代码维度和 7 项内容维度做清单化审查，默认只查问题不擅自改代码 |
| 工作复盘与汇报 | [log-skill](https://github.com/solplum/log-skill) | 把日常记录整理成周报、简历素材、Git 变更备忘和交接表 |
| 前端界面改版 | [glassify](https://github.com/solplum/glassify) | 把已有 CSS、Tailwind 或 Flutter 项目改造成暗色通透的毛玻璃界面 |
| Git 工作流 | [agent-git-workflow](https://github.com/solplum/agent-git-workflow-skills) | 提供本地改动留痕、防冲突推送和主干对齐规则，避免误推主干 |
| 知识整理与复盘 | [weaver-evolve](https://github.com/solplum/weaver-evolve) | 协调记忆记录、目录整理和错误复盘三项子技能，持续维护 Agent 知识 |
| 工具安装与核验 | [setup-tool](https://github.com/solplum/setup-tool) | 自动检测环境依赖、比较并安装所需工具，验证可用性并输出说明 |
| 个人决策复盘 | [Reflection](https://github.com/solplum/Reflection) | 桌面端复盘应用，用来梳理心境并记录重要决策背后的思考 |

以上项目连同表现主义作图 `lzl-canvas`、项目决策顾问、架构诊断和测试方案设计等全部技能，都汇总在 [solplum/lzl-skill](https://github.com/solplum/lzl-skill)，内含分类索引和安装步骤。

---

## 联系

- GitHub: [@solplum](https://github.com/solplum)
- Email: 2021291696@qq.com
