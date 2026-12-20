# 我的技能导航

[视频创作](#视频创作) · [素材整理](#素材整理) · [技能管理](#技能管理)

选好要做的事，点中文名称看说明，或下载独立 ZIP。每个技能单独安装、单独更新。

## 视频创作

### [复刻视频提示词](https://github.com/Amywith/video-swap-15s) · [下载 ZIP](https://github.com/Amywith/video-swap-15s/archive/refs/heads/main.zip)

把超过 15 秒的参考片整段加速，每秒抽取 10 帧。结合画面检查表情、接触和笑点，写出换人及去品牌提示词。实际换人需在视频生成工具中完成。

> 用 `$video-swap-15s` 把 [视频1] 中的主角换成 [图1] 的人物，保留原片的微表情，服装换成无标识款。

### [人物替换创意](https://github.com/Amywith/swap-video-ideas) · [下载 ZIP](https://github.com/Amywith/swap-video-ideas/archive/refs/heads/main.zip)

把一个地点或一句话变成适合换人的短故事。先让观众形成预期，再用主角的动作改变结局。

> 用 `$swap-video-ideas` 以雨天公交站为场景，给我 5 个静音也能看懂的点子，每条 15 秒以内，选出最值得拍的一条。

### [人物替换提示词](https://github.com/Amywith/swap-video-prompts) · [下载 ZIP](https://github.com/Amywith/swap-video-prompts/archive/refs/heads/main.zip)

把选好的故事写成 Seedance 2.0 Mini 参考片提示词，或根据视频和照片写换人提示词。

> 用 `$swap-video-prompts` 第二阶段，把 [视频1] 里的司机换成 [图1] 中的人，穿 [图2] 的外套，保留抬车时的手部接触和镜头节奏。

### [萌宠创意](https://github.com/Amywith/pet-ideas-15s) · [下载 ZIP](https://github.com/Amywith/pet-ideas-15s/archive/refs/heads/main.zip)

为单只萌宠设计 15 秒以内的无对白故事。让场景和道具制造惊喜，即使宠物安静不动也有看点。

> 用 `$pet-ideas-15s` 一只橘猫趴在窗边，围绕局部天气设计 3 条不同的创意，给最合适的一条写分镜。

### [萌宠视频制作](https://github.com/Amywith/pet-video-15s) · [下载 ZIP](https://github.com/Amywith/pet-video-15s/archive/refs/heads/main.zip)

把已选点子做成 15 秒以内的竖屏 MP4，支持定格画面、环境拟音和成片检查。

> 用 `$pet-video-15s` 做一条 6 秒竖屏样片。猫坐在厨房里，冰箱一开就下雪，关门后只剩猫头顶一小堆雪。不要对白。

## 素材整理

### [抖音下载](https://github.com/Amywith/douyin-download) · [技能说明](https://github.com/Amywith/douyin-download/blob/main/SKILL.md) · [下载 ZIP](https://github.com/Amywith/douyin-download/archive/refs/heads/main.zip)

从已登录的浏览器处理指定视频或收藏作品，检查人声并按规则处理背景音乐。请使用有权处理的素材。

> 用 `$douyin-download` 下载我指定的作品，保留有对白的视频原声。

## 技能管理

### [技能管理中心](https://github.com/Amywith/skills-manager) · [下载 ZIP](https://github.com/Amywith/skills-manager/archive/refs/heads/main.zip)

在本地生成分类清单，找出新增、变更、同名或内容相同的技能。需要发布时，由助手核对仓库差异并更新导航。

> 用 `$skills-manager` 整理本地技能，列出变化，检查哪些公开仓库还没有加入导航。

## 安装与更新

1. 下载所需 ZIP，解压后将含 SKILL.md 的文件夹改为仓库名，去掉末尾的 `-main`。
2. 在 Codex 中放到 `~/.codex/skills/`，按对应仓库说明准备工具，再打开新会话。已有同名目录时先备份本地修改。
3. 附上所需素材，复制上面的示例调用。其他助手需要支持相应的脚本、视觉或浏览器能力。

这里只列公开仓库。导航由助手按需维护，不会自动上传本地文件。
