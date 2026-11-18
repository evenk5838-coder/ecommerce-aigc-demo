# 物料间 · 电商 AIGC 创作工作台

**把商品与想法，逐步做成图片、分镜和视频。**

面向电商内容创作的 Web 项目：目标明确时，在快捷工作台直接生成素材；需要打磨创意时，在导演台通过对话完成脚本、分镜、视频与成片。

[体验交互原型](https://evenk5838-coder.github.io/ecommerce-aigc-demo/) · [同步播放修复前后视频](https://evenk5838-coder.github.io/ecommerce-aigc-demo/showcase/bad-cases/)

![项目实际首页](docs/showcase/product/home-light.jpg)

> 这里展示项目截图、实际生成样例与交互原型。原型使用固定内容，无需账号和模型 API Key。

## 项目演示

### 1. 产品操作演示

[打开可交互原型 →](https://evenk5838-coder.github.io/ecommerce-aigc-demo/)

体验四种生成模式、编剧→导演→摄影师→剪辑师的阶段推进，以及画布节点添加、拖动、设置、框选、删除与撤销。原型回复和结果为预置内容。以下为实际产品截图。

| 快捷工作台：描述与参数 | 导演台：对话与自由画布 |
| --- | --- |
| ![快捷工作台](docs/showcase/product/workbench.jpg) | ![导演台](docs/showcase/product/director-current.jpg) |


### 2. 参考图与生成结果

白杯为无品牌虚构商品。左图来自此前文生图实测，作为右侧图生图的输入。

| 输入参考图 | 图生图结果 |
| --- | --- |
| ![白杯参考图](docs/showcase/reference-results/reference.jpg) | ![蓝背景生成结果](docs/showcase/reference-results/image-result.jpg) |

**真实视频原片：** [文生视频 MP4](docs/showcase/reference-results/text-to-video.mp4) · [最新图生视频 MP4](docs/showcase/reference-results/image-to-video-retest-1.mp4)。两条约5秒，可在[在线原型](https://evenk5838-coder.github.io/ecommerce-aigc-demo/)的快捷台切换视频模式后播放。


### 3. Bad Case 修正前后对照

**最新结果：原白杯阴影竖缝，两次真实复验均未复现。**

同一原图、模型、有效提示词与规格，两条视频共242帧左侧阴影局部均未见旧短竖缝。全景抽帧商品完整，未见新增物体或可见水印；原片完整播放通过。下图依次为旧v2结果、复验1、复验2，只裁出相同区域作对照，没有修补视频。

![原白杯阴影边缝：旧结果、复验1、复验2](docs/showcase/bad-cases/shadow-seam-before-after.jpg)

[▶ 在线同步播放前后原片](https://evenk5838-coder.github.io/ecommerce-aigc-demo/showcase/bad-cases/) · [复验1原片](docs/showcase/reference-results/image-to-video-retest-1.mp4) · [复验2原片](docs/showcase/reference-results/image-to-video-retest-2.mp4)

结论限于本案例，不是同随机种子控制实验，不能推断稳定成功率。复杂背景、贴边商品和用户最终观感仍待验。本轮方图首帧与此前v3梯度延展像素相同，补齐的是原案例真实验证；同比例输入不再额外补边的v4修复另有免费回归。

<details>
<summary>查看历史阶段：杯底裁切、方框接缝与v2残余阴影接痕</summary>


**文生视频：杯底裁切 → 新版样例完整展示。**

![文生视频构图对照](docs/showcase/bad-cases/text-to-video-before-after.jpg)

**图生视频：大方框补边接缝 → 明显改善，阴影仍有局部接痕。**

![图生视频补边对照](docs/showcase/bad-cases/image-to-video-before-after.jpg)

数字化运镜要求未被模型严格遵守，供应商实际账单仍待核对。这里的阴影接痕描述属于v2历史结果，最新专项复验见上方。

</details>
