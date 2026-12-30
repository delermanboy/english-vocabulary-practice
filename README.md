<a href="https://delermanboy.github.io/english-vocabulary-practice/"><img width="100%" src="public/reel/cover.jpg" alt="英语词汇练习"></a>

<p align="center"><a href="https://delermanboy.github.io/english-vocabulary-practice/"><img width="32.8%" src="public/reel/open.svg" alt="练习词汇"></a><a href="https://delermanboy.github.io/english-vocabulary-practice/reel/#demo"><img width="32.8%" src="public/reel/play.svg" alt="填明信片"></a><a href="https://delermanboy.github.io/delermanboy/watch/english-vocabulary-practice/"><img width="32.8%" src="public/reel/watch.svg" alt="短片 00:13"></a></p>

用选词填空复习 8 个单元的 246 个英语单词。

## 寄一张英文明信片

选择合适的词补全句子，再翻到下一张明信片。 [打开交互演示 ↗](https://delermanboy.github.io/english-vocabulary-practice/reel/#demo)

<a href="https://delermanboy.github.io/english-vocabulary-practice/reel/#demo"><img width="100%" src="public/reel/interaction.gif" alt="寄一张英文明信片"></a>

<sub>明信片是独立例句，完整词库见练习站。</sub>

## 把单词放回句子里

选择 Book 1 的第六单元，从词汇池中找出适合当前语境的词。 [观看 13 秒实录 ↗](https://delermanboy.github.io/english-vocabulary-practice/reel/#film)

<a href="https://delermanboy.github.io/english-vocabulary-practice/reel/#film"><img width="100%" src="public/reel/live.gif" alt="选择单元练习 · 进入 Book 1 · Unit 6 · 在词汇池中选词"></a>

## 从记得单词到选对单词

**第一遍**　按单元看词汇池，在句子中选词。

**第二遍**　混合多个学过的单元，减少靠顺序猜答案的机会。

**第三遍**　用 15 道题和 5 个干扰词做一次模拟测试，交卷后复习错题。

<details>
<summary>展开原始界面截图</summary>

| 选择单元 | 练习模式 |
| :---: | :---: |
| [![选择单元](showcase/detail.jpg)](showcase/detail.jpg) | [![练习模式](showcase/home.jpg)](showcase/home.jpg) |

</details>

## 本地运行

项目使用 React、TypeScript 和 Vite。克隆仓库并进入项目目录后，安装依赖并启动开发服务器。

~~~sh
npm ci
npm run dev
~~~

打开终端显示的本地地址。运行 `npm run build` 可生成静态站点。

### 解析Word文档（可选）

可使用解析脚本从本地 Word 文档导入数据。

```bash
npm run parse-data
```

> 请先按解析脚本中的路径放置 Word 文档。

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

当前词库包含 8 个单元、246 条词汇记录。每条记录包含以下字段。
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

---

<sub>[作品放映室](https://delermanboy.github.io/delermanboy/)　 /　 [全部 14 部短片](https://delermanboy.github.io/delermanboy/#works)　 ·　 接着看　[中国近现代史纲要 ↗](https://delermanboy.github.io/delermanboy/watch/china-history-quiz/)</sub>
