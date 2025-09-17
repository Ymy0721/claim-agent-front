# Multi-Agent科研成果认领系统

本项目基于Vue 3 + TypeScript，结合ECharts与Vite，旨在实现多智能体协同的科研成果认领流程，支持作者消歧、学术画像生成、知识库检索与认领报告输出。

## 项目结构

- `src/`  前端源码，包括主要页面和组件
- `data/`  样例数据与特征文件
- `demo/`  演示文件与示例Excel
- `doc/`  白皮书及相关文档
- `index.html`  项目入口页面
- `package.json`  依赖与脚本配置
- `vite.config.ts`  Vite配置

## 主要功能

- 多Agent协同的作者消歧与成果认领
- LLM驱动的作者学术画像生成
- ECharts可视化全局统计与网络分析
- 支持知识库检索与认领报告自动生成

## 快速开始

1. 安装依赖：
   ```powershell
   npm install
   ```
2. 启动开发服务器：
   ```powershell
   npm run dev
   ```
3. 访问 `http://localhost:5173` 查看页面

## 相关文档

- 白皮书：`doc/Multi-Agent协同的科研成果认领白皮书.md`
- 架构与流程详见 `src/components/AgentArchitecture.vue`、`src/components/WorkflowSection.vue`

## 许可证

本项目采用 Apache License 2.0，详见 LICENSE 文件。

---
如需定制或技术支持，请联系项目维护者。
