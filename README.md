# scientific-system-diagram

**面向科研系统图的 Agent Skill**  
专门用于生成 **Nature 综述风格** 的科学系统示意图提示词，以及可编辑矢量图（.drawio / SVG）指导。

特别适合：
- 空天地一体化场景图（含计算卸载）
- 边缘计算 / 多智能体系统架构图
- 带视觉元素的算法结构图（非纯文字框架）
- 系统总览图、Graphical Abstract 等

## 核心特点

- **科学主张优先**：先写清楚“这张图要证明什么”，再决定画面
- **颜色即信息**：蓝色=感知、紫色=推理、琥珀色=规划卸载、青绿色=协同反馈、珊瑚色=风险安全
- **双轨输出**：高质量图像模型 Prompt + 可编辑矢量结构描述
- **强约束**：纯白背景、低饱和、禁止霓虹/写实/赛博海报风格

## 安装

```bash
# Claude Code / Codex 等支持 skills 的环境
npx skills add TAIIIYI/scientific-system-diagram

# 或者直接克隆
git clone https://github.com/TAIIIYI/scientific-system-diagram.git
