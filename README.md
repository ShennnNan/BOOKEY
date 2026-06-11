# BOOKEY 📚

**把一本书提炼成 Claude Skill** —— 让每本读过的书变成一位随时可以请教的顾问。

## 它解决什么问题

读完一本书,书中的方法论很快就忘了。BOOKEY 把书提炼成结构化的 skill:当你向 Claude 提出现实中的问题时,它会:

1. **匹配书中核心观点** —— 找出与你的问题相关的观点,标注章节出处
2. **辩证分析** —— 该观点在你的具体场景下是否成立?局限在哪?反对者会怎么说?
3. **给出具体解决办法** —— 不是复述书,而是把书中方法落地为可执行的步骤

## 项目结构

```
BOOKEY/
├── README.md           # 本文件
├── GUIDE.md            # 如何把一本书转换成 skill(转换流程)
└── template/           # 每本书 skill 的标准模板
    ├── SKILL.md        # 触发条件 + 回答流程
    └── references/
        ├── core-ideas.md    # 核心观点(逐条提炼,带出处)
        ├── cases.md         # 书中关键案例
        └── boundaries.md    # 适用边界与反方观点
```

## 使用方式

1. 准备书的电子版(PDF / EPUB / TXT)
2. 按 GUIDE.md 中的流程(或直接交给 Claude)提炼出三个 reference 文件
3. 基于 template/SKILL.md 填写该书的 skill 入口
4. 将生成的 skill 文件夹安装到 Claude(Settings → Capabilities → Skills)
5. 之后任何对话中提出现实问题,skill 会自动以这本书的视角辩证分析并给出方案

## 设计原则

- **应用而非复述**:skill 的目标是解决用户的现实问题,书只是分析工具
- **辩证而非布道**:每次回答必须包含书中观点的适用边界和反方声音
- **具体而非抽象**:最终输出必须是用户明天就能执行的步骤

## License

MIT
