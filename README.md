[![英语词汇练习 · 单元练习 · 混合复习 · 模拟测试](showcase/cover.jpg)](https://delermanboy.github.io/english-vocabulary-practice/)

# 英语词汇练习

用选词填空复习 8 个单元的 246 个英语单词。

**[↗ 在线体验](https://delermanboy.github.io/english-vocabulary-practice/)**　 ·　 [界面预览](#界面预览)　 ·　 [本地运行](#本地运行)

## 从记得单词到选对单词

**第一遍**　按单元看词汇池，在句子中选词。

**第二遍**　混合多个学过的单元，减少靠顺序猜答案的机会。

**第三遍**　用 15 道题和 5 个干扰词做一次模拟测试，交卷后复习错题。

## 界面预览

| 选择单元 | 练习模式 |
| :---: | :---: |
| [![选择单元](showcase/detail.jpg)](showcase/detail.jpg) | [![练习模式](showcase/home.jpg)](showcase/home.jpg) |

## 本地运行

项目使用 React、TypeScript 和 Vite。克隆仓库并进入项目目录后，安装依赖并启动开发服务器。

~~~sh
npm ci
npm run dev
~~~

打开终端显示的本地地址。运行 `npm run build` 可生成静态站点。

### 解析Word文档（可选）

如果你想从原始Word文档解析数据：

```bash
npm run parse-data
```

> 注意：需要将Word文档放置在正确的目录中。

## 项目结构

```
english-vocabulary-practice/
├── src/
│   ├── components/       # React组件
│   ├── hooks/           # 自定义Hooks
│   ├── utils/           # 工具函数
│   ├── types/           # TypeScript类型定义
│   ├── data/            # 词汇数据
│   ├── App.tsx          # 主应用组件
│   ├── App.css          # 样式文件
│   └── main.tsx         # 入口文件
├── scripts/             # 数据解析脚本
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## 数据说明

当前包含7个单元，共70个核心词汇，每个单词配有：
- 词性
- 中文释义
- 英文例句

## 技术栈

- React 18
- TypeScript
- Vite
- CSS3 (渐变色、动画)

## 使用说明

1. 在主页选择练习模式
2. 根据模式选择相应的单元
3. 点击选项填入空格
4. 完成后提交查看成绩
5. 查看错题解析，巩固学习

## 许可证

MIT
