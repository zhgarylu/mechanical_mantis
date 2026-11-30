# UNIT M-04 · 机械螳螂

基于 Three.js 的交互式机械生物演示。可以在 CAD 三视图里观察四足支撑，切到轨道视角绕机查看，再沿装配轴逐层展开外壳、齿轮和光学组件。

**[打开机械螳螂在线演示](https://zhgarylu.github.io/mechanical_mantis/)**

## 第一次体验

1. 选择 **3D ORBIT** 和 **STUDIO PBR**，拖动旋转模型，滚轮缩放。点击 **OPTICS STACK** 可直接查看头部光学组件。
2. 在拆解面板选择 **OPTICS**，从 **0% SEAL** 切到 **30% SHELL**、**65% CORE** 和 **100% ALL**，观察各层零件的位置。
3. 点击 **RESET ALL** 复位。先在 **1.0G** 下运行跌落测试，再切到 **MOON** 重试，比较两次落地时的悬挂压缩和机身回弹。

| 控件 | 用途 |
| --- | --- |
| 3-VIEW CAD / 3D ORBIT | 在正交三视图与自由观察视角之间切换 |
| HLR INK / STUDIO PBR / FIELD PBR | 切换工程线稿、摄影棚材质与户外场景 |
| 空格 / M | 触发跌落测试 / 切换机械音效。若焦点停在按钮或滑块上，请先点一下视口 |
| RESET ALL | 复位相机、拆解进度和物理状态 |

## 本地运行

在装有 Python 3 的电脑上执行：

```sh
git clone https://github.com/zhgarylu/mechanical_mantis.git
cd mechanical_mantis
python3 -m http.server 8000 --bind 127.0.0.1
```

打开 [本地预览](http://127.0.0.1:8000/)。项目入口是 `index.html`，无需构建。请使用支持 WebGL 2 的浏览器，并保持联网以加载 Three.js、Tailwind CSS 和字体。

## 发布预览

源码位于 `main` 分支，GitHub Pages 从 `gh-pages` 分支根目录提供演示。更新 `main` 后，将需要发布的改动合并到 `gh-pages` 即可更新预览。

---

# 纸折星海 · 可交互的纸雕三族大战

一本会打仗的立体书：人族的钢铁纸箱沿铰链折起，虫族菌毯像水彩一样晕开，神族水晶点亮后大军折跃登场，最后是雷兽冲锋、灵能风暴和战术核打击三个大招。单个 HTML 文件，Three.js 实时渲染，场景不含 3D 模型和图片贴图。

**[打开纸折星海在线演示](https://zhgarylu.github.io/mechanical_mantis/paper-starcraft/)**

| 操作 | 用途 |
| --- | --- |
| 拖动底部进度条 | 跳到任意时刻，实时渲染当前画面 |
| ① ~ ⑥ 幕按钮 | 一键跳到开卷、人族、虫族、神族、决战、大招 |
| 🎥 自由视角 | 拖拽环绕、滚轮缩放，自由观察战场 |
| 空格 / H | 播放暂停 / 隐藏界面，方便直接录屏 |
| 🔇 配乐 | 打开程序生成的背景音乐与爆炸音效 |

入口文件是 `paper-starcraft/index.html`，本地运行方式同上，打开 `http://127.0.0.1:8000/paper-starcraft/`。需要支持 WebGL 2 的浏览器。Three.js r164.1（MIT）已随页面放在 `paper-starcraft/vendor/three/`，无需联网加载。

致敬星际争霸的同人作品，与暴雪娱乐无关。
