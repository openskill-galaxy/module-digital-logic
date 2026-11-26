# 数字逻辑电路 · OpenSkill Galaxy

面向学习《数字电子技术基础》、数字逻辑电路、组合/时序逻辑电路、FPGA 入门、Quartus、BDF 原理图设计与课程设计的学生。

[开始学习](https://openskill-galaxy.github.io/module-digital-logic/) · [学习路线](https://openskill-galaxy.github.io/module-digital-logic/?page=%2Froutes) · [题库练习](https://openskill-galaxy.github.io/module-digital-logic/?page=%2Fquestions) · [案例训练](https://openskill-galaxy.github.io/module-digital-logic/?page=%2Fcases) · [返回主站](https://openskill-galaxy.github.io/)

本模块当前公开 **3 门课、6 节讲义、24 道练习题、3 套试卷和 30 个案例**。打开课程页可进入本章练习。题库记录最近作答结果，并在到期时给出复习入口。案例可保留草稿、导出作品和收回他人评语。

## 内容范围

数制与编码、逻辑代数、逻辑门、组合逻辑电路（编码器/译码器/数据选择器/加法器/比较器）、触发器、计数器、寄存器、时序逻辑、脉冲波形、存储器、可编程逻辑器件、Quartus、BDF、Verilog、步进电机模拟电梯课程设计。

## 本地开发

使用 Node.js 22。课程、讲义和题库位于 [public/data](public/data/)，编辑后先校验再构建。

```bash
npm ci
npm run dev
node scripts/validate-data.mjs
npm run build
npm run preview
```

`main` 分支更新后由 GitHub Actions 发布到 GitHub Pages。[模块维护说明](https://github.com/openskill-galaxy/openskill-galaxy-tools/blob/main/MODULE_WORKFLOW.md) · [发布核验](https://github.com/openskill-galaxy/openskill-galaxy-tools/blob/main/GITHUB_PAGES_DEPLOY_GUIDE.md)

[MIT 许可](https://opensource.org/license/mit)
