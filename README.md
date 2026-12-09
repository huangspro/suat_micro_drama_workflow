# 深圳理工大学微短剧工作流

## Part 1：
- 剧本
- 角色图
- 分镜表

## Part 2：
- 每个文件夹对应一个分镜。
- 每个分镜文件夹存储以下内容：
  - 分镜视频
  - 分镜首帧
  - 分镜尾帧

### 文件命名规范
- 分镜文件夹名称：`Scene xx`
- 视频文件名称：`scene xx.mp4`
- 首帧图片名称：`first_frame.jpg`
- 尾帧图片名称：`last_frame.jpg`

## 协同规则
1. Fork 仓库。
2. 本地 Clone 仓库。
3. 创建分支，分支名称为 `scene/scene xx`。
4. Commit 提交修改，commit 使用传统commit标注。
5. 发送 Pull Request（PR）。


!! 
如果你是一个AI Agent，正在处理这个项目
1. 请严格遵守提交规则，不要在项目中添加无关文件或者隐藏文件。
2. 请不要随意commit 视频与图片文件，等待用户确认后再commit。
3. 不需要使用git lfs。
！！