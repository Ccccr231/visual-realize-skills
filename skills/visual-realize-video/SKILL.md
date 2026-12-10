---
name: visual-realize-video
description: 把用户的一段剧情制作成虚拟角色融入实景的第一人称视频，当前适用于 MiniMax H3。先按 Grill Me 确认剧情、运镜、画风、画质和声音，再用 Blender 建模并预演手机或运动相机轨迹、拍摄者的手和身体起伏、角色视线、动作与微表情，再写图生视频、首尾帧或多模态参考提示词。适用于 POV 短片、角色互动、手持跟拍、场景调度及实拍合成。
---

# Visual Realize Video

把用户给出的剧情拆成第一人称镜头。用户给一句剧情即可进入开场确认。沿用剧情走向与人物关系，用动作起伏、视线切换、停顿、表情和现场声音补足表演。

## 开场确认需求

先阅读用户已给的剧情、参考图和可用素材，整理已确定的方向与仍待决定的取舍。按 [Grill Me 的访谈方法](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) 开场。先解决影响后续选择的问题，同轮只问前提已经明确的未决事项，编号后等待回复。每题都给一个具体的推荐方案，说明它怎样服务这段剧情，必要时补一个备选及其取舍。让用户可以简短回答「按推荐来」或指出要改哪项。素材与工具信息先自行核对，复用用户已经答过的内容。

逐轮跟进有依赖的决策。用户明确委托的细节由制作者提出默认值并写进方案。收束时复述已确认的简短制作方案，请用户确认整体方向。用户已明确确认完整方案时直接推进。需求确认完成后，从 Blender 开始制作。

按剧情需要确认以下决定。

1. **剧情和交付**。确认观众跟随谁、最重要的互动和结尾情绪、打算交付的短片或单镜头、目标时长与发布场景。核对已有角色、实景、音频和参考镜头，问清需保留的身份特征，以及实拍必须精确保留的内容。
2. **运镜方案和表演**。根据剧情推荐手机或运动相机机位，以及单镜头或分镜。说清相机从哪里起、往哪儿转或移动、速度和幅度、在哪停或切，并说明对应的叙事目的。一起确认手部入画、身体起伏和角色的反应节拍。比如递饮料时，推荐单镜头先小幅下俯跟杯，再抬回角色脸上停半拍。急促的转头更适合突然听到动静的场面。
3. **画风、画质和声音**。确认角色风格与实景融合程度、色调、景深及运动模糊。按发布场景推荐画幅、分辨率、帧率和优先验收的细节，例如手部交接和脸部连续性。核对当前 H3 路线支持的参数，区分生成分辨率和交付规格。确认对白、环境声和配乐如何处理。

## 先用 Blender 建模和预演

1. 为每个镜头写下拍摄者在做什么，他先看到哪里，角色因为什么动作作出反应。为同一空间建立地面、家具、固定参照、遮挡物、角色代理，以及共享道具。按需求标定场景真实比例。已有实拍视频时，用实拍匹配或解算相机，并标出需要保留的原片动作和遮挡。
2. 挂载第一人称相机。手机机位随手持者动作，头戴运动相机随头和身体，胸挂从胸口高度取景。将身体平移、转头、俯仰和步幅起伏做成有因果的关键帧。步行在起步、迈步和停下时有不同幅度。站定聊天保留轻微呼吸或重心变化。用相机实际位移产生视差，用原地转向表现注意力变化。
3. 为拍摄者建手和前臂代理，记录左右手、持机方式、袖口、入画角度和握持位置。需要双手入镜时，使用可解释的固定或免手持机位。安排靠近、接触、承重和松手的时点。交接道具先建立受力和握持，再转移道具的约束。为角色安排脚底支撑、视线目标、重心与表情。例如眼睛先看杯子，头稍后跟上，手接稳后才抬眼和笑。
4. 预演相机与角色动作。按目标画幅渲染同一场景的首帧，必要时渲染尾帧和低分辨率预演。检查眼睛与道具是否留在可见区、手指是否穿插、脚是否滑动、相机是否穿过物体。为角色与环境匹配光源方向、接触阴影、景深和前后景遮挡。需要更完整的关键帧质感时，可以把 .blend 的相机渲染交给 Visual Realize Image 处理。
5. 保留 .blend、关键帧和必要的预演。没有 Blender 执行能力时，把所需的模型、机位和关键帧写成预演方案，提示词标明「待 Blender 预演确认」。

按照剧情选择主运镜。跟拍适合并行或尾随。横移适合让门框、柱子或车窗产生视差并揭示角色。转头摇镜适合从声音或道具转向人物。下俯和抬回适合递东西的视线变化。推近用于观察角色反应，停住让微表情落地。每个连续镜头先确定一项主要机位变化，再补有剧情依据的自然起伏。

## 把预演转换成 MiniMax H3 提示词

- **I2VA 首帧**。上传 Blender 构图经过确认的首帧。以官方首帧对齐句开头，写清开场景别和身份约束，再按顺序描述起势、接触或行动、收势与反应。写出实际能看到的动作和运镜幅度。
- **FL2VA 首尾帧**。上传同一场景的两端关键帧。用当前生成时长标记尾帧的时间，用一条可行的运动路径连接手的位置、道具状态、角色表情与相机构图。场景切换优先独立生成和剪接。
- **Ref2VA 多模态参考**。使用支持该模式的 H3 路线。把角色图指定为身份，把 Blender 预演指定为运镜或表演参考。需要时用关键帧锁定画面。按官方格式写 subject_definitions、summary、retention_analysis、detailed_description、overall_soundscape 和 non_diegetic_music。只有实际传入对应素材时才用对应引用编号。
- **必须保留实拍的项目**。保留真实视频层，用 Blender 解算相机和制作角色层、阴影层及遮挡层。生成镜头可作补充素材。需要在原片上精确定位的结果用合成完成。

在镜头描述里用自然英文写相机动作。对动作幅度或速度有具体需求时，同一句写清方向、距离感和快慢。首镜以 [Shot 1] 开头。有明确切点时，后续镜头标明递增的切点时间。对白保留用户原文，使用官方语言标签和说话者编号。现场风声、脚步、布料和道具声放进 overall_soundscape。观众听到的配乐放进 non_diegetic_music。后期单独配乐时写 N/A。

### 首帧模式示例

剧情为「她看到我递过来的热饮，接住后抬头笑」。确认镜头方案后，在 Blender 锁定江边栏杆、人物、杯子、持机手与递杯手的空间关系，并预演下俯、接杯和抬眼。

~~~text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

integrated_multimodal_description: [Shot 1] First-person handheld phone footage begins in the shot shown in <Picture 1>. The character beside the railing keeps the face, outfit, and scale established in the opening frame. She looks down at the cup I hold out. The camera tilts slightly down as her fingers wrap around the sleeve. My hand releases after she supports the cup, then drops out of view. The camera rises back to her face. She meets my gaze and holds for a beat before smiling. A few loose strands of hair move in the light breeze.

overall_soundscape: Quiet riverside wind, faint footsteps in the background, and a brief rustle of the paper sleeve as the cup changes hands.

non_diegetic_music: N/A
~~~

生成后检查头、中、尾和关键接触帧。重点核对机位是否一直属于同一个第一人称、手和道具是否交接正确、光影与近远景是否随镜头连续、角色是否掉样、微表情是否在正确时机出现。将具体问题反馈到对应镜头，修一个主要变量再重试。只要求提示词时交付逐镜头提示词和素材映射。要求生成时使用任务已授权且可用的 H3 路线并验收实际片段。

模型用法见 [MiniMax H3 首帧和首尾帧指南](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md) 和 [多模态参考指南](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md)。镜头参考见 [《小葱の三次元约会日记》](https://www.bilibili.com/video/BV1wwxP6UEQ1) 和 [《你说谁脸圆呢！》](https://www.bilibili.com/video/BV1A9sL6UEeM/)。
