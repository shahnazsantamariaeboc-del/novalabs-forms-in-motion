# Forms in Motion

[下载三组完整源代码和成片 · ZIP](https://github.com/shahnazsantamariaeboc-del/novalabs-forms-in-motion/releases/download/demo-v1/FormsInMotion.zip)　|　[快速预览第一组 · 18 秒 MP4](https://raw.githubusercontent.com/shahnazsantamariaeboc-del/novalabs-forms-in-motion/main/preview.mp4)

下面的目录、渲染说明和摘要适用于上面的 **FormsInMotion.zip**。仓库首页另备三个独立 HTML，下载后可在浏览器中直接离线预览。

1. [轨道导视 · 18 秒](sample_019801.html)
2. [深海漂流 · 36 秒](sample_019841.html)
3. [山谷四季 · 64 秒](sample_019921.html)

Download the [complete dataset demo](https://github.com/shahnazsantamariaeboc-del/novalabs-forms-in-motion/releases/download/demo-v1/FormsInMotion.zip) for all three source/video pairs and the manifest. The repository preview includes the three standalone HTML files and the short film.


三个独立的 Canvas 2D 工程，共 118 秒、3,540 帧。每组包含一份可离线打开的源文件和一条由同一段绘制代码生成的完整视频。

![三行依次展示轨道导视、深海漂流、山谷四季的时间变化](preview.jpg)

| 编号 | 片名 | 时长 | 帧数 | 设计与运动 |
| --- | --- | ---: | ---: | --- |
| 019801 | Switch / Yard | 18 秒 | 540 | 让车票的斜切边遮住转场，线路、列车、站名和信号沿同一组轨迹接力。字形由线段和曲线构成。 |
| 019841 | Drift / The midnight layer | 36 秒 | 1,080 | 水母的收缩与舒张驱动伞体运动，触须随距离错相摆动。光束、鱼群与透明轮廓呈现不同水深。 |
| 019921 | One valley, four seasons | 64 秒 | 1,920 | 用不同速度掠过山脊、岸边村落和近景果树。帆船贯穿花瓣、雨水、落叶、飞雪四幕。 |

## 核对一个样本

1. 从 `meta/metadata.jsonl` 找到一行。所有路径都从 `FormsInMotion/` 目录起算。
2. 双击对应的 `data/sample_XXXXXX/project/index.html`。可在断网状态下播放。空格暂停或继续，Home 回到首帧，左右方向键逐帧查看。
3. 对照同目录上一级的 `video.mp4`。成片从第 0 帧播放一遍，浏览器预览自动循环。画布和视频均为 1920 × 1080，30 fps，视频使用 H.264、BT.709、无音轨。浏览器实时播放速度受设备影响。
4. `SHA256SUMS` 列出文件摘要。视频、HTML 的摘要也逐组写入 JSONL。请用原始解压文件验证，文本换行转换会改变摘要。

## 复现视频

HTML 内的 `artwork` 脚本保留图层绘制顺序、几何、调色、动画轨迹和时间函数。第 n 帧调用 `draw(context, n / 30)`，不依赖鼠标输入、系统时间或网络。

只看源工程无需安装插件。若需重新编码，原环境使用 Node.js 22.23.5、`@napi-rs/canvas` 0.1.100 和支持 libx264 的 FFmpeg 7.1。将 FFmpeg 放在 PATH 中，在本目录安装可选的 Node 渲染依赖，再执行其中一条或多条命令。

```sh
npm install --no-save --package-lock=false @napi-rs/canvas@0.1.100
node reproduce.cjs sample_019801
node reproduce.cjs sample_019841
node reproduce.cjs sample_019921
```

脚本先验证配对源码，再将新视频写到本目录中名为 `sample_XXXXXX-render.mp4` 的新文件，保留原片。不同系统、图形后端及编码器版本可能使抗锯齿和文件摘要略有差异。

## 来源与使用

NovaLabs 使用 AI 辅助设计、编程和校验，自主制作画面与动画。没有引入第三方字库、图片、模型、音乐或外部素材。软件工具本身不随包分发。样片和源代码供下载、运行、复现及评估，正式数据集的交付、使用及模型训练授权范围按双方另行书面约定执行。

Three self-contained, AI-assisted motion graphics studies for review. Open each HTML project offline, or render the same frame sequence using the optional local encoder. All graphic elements are defined in the source. No external media, fonts or online services are required for playback.
