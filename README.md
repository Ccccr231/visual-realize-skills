# Visual Realize Skills

一段剧情，做成手机或运动相机拍到的第一人称画面。两份 Skill 都先用 Grill Me 把创作取舍问清楚，带着推荐方案和用户确认，再用 Blender 建模定构图或预演运镜。

| Skill | 用途 | 生成模型 |
| --- | --- | --- |
| [Visual Realize Image](skills/visual-realize-image/SKILL.md) | 第一人称静图、视频首尾帧、指定实景的角色合成 | ChatGPT Images 2.6 |
| [Visual Realize Video](skills/visual-realize-video/SKILL.md) | 第一人称跟拍、道具交接、虚拟角色与实景互动 | MiniMax H3 |

## 使用

在支持 Agent Skills 的环境中导入对应目录，或用 Skills CLI 安装。

~~~sh
npx skills add Ccccr231/visual-realize-skills --skill visual-realize-image
npx skills add Ccccr231/visual-realize-skills --skill visual-realize-video
~~~

可以直接给一句剧情，例如「我推开便利店门，她认出了我，把最后一个饭团推到我面前」。助手会先确认你要的机位、运镜或构图、画风与交付画质，然后把手部动作、视线、停顿、遮挡和光线落实到画面。有实景或角色参考图时可以一并提供。执行建模和生成需要对应的 Blender 与模型环境。

开场访谈参考 [Grill Me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) 和它调用的 [Grilling](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling)。
