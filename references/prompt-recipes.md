# 朦胧柔焦提示词模块

按实际任务组合模块，填入当前场景、角色与输入角色后再调用工具，不把互相冲突的选项同时提交。英文术语用来表达画面效果，不代表特定模型的参数。

## 风格模块

### 默认：奶油学习系列

```text
Match the cream-study style reference: pronounced whole-frame optical defocus, including eyes, nose, muzzle edges, white fur and surrounding props. The face is as softly out of focus as the scene, not a sharp subject against background bokeh. Milky warm-cream light with a restrained blush tint, low microcontrast, gently diffused highlights and subtle fine nostalgic digital-camera grain. Keep the character identity, expression, silhouette and main activity recognizable through the softness. Photographic materials and soft natural fur; no crisp individual hairs, sharpening halos, glossy 3D finish, motion trails or double images.
```

### 加强：粉紫梦境

```text
Increase the whole-frame optical softness and milky light diffusion together, including the subject's facial features and fur. Use the pastel-dream reference for gentle ivory, pale blush and faint lavender light, a luminous but restrained bloom and very low microcontrast. Preserve readable eye/muzzle shapes and the requested action; do not erase the subject in white haze. Take only the reference's light, color and softness, not its sleeping pose or bedding.
```

### 环境适配：灰调雨天

```text
Use the rain-gray reference for whole-frame damp optical haze, softened face and fur, low microcontrast, muted wet-gray light, soft puddle reflections and fine nostalgic grain. Keep raindrops and the main props recognizable, gently blurred rather than crisp. Preserve the scene's gray rainy palette and its existing color accents; do not add a pink or lavender color wash.
```

### 降低强度：仍有朦胧感

```text
Retain gentle diffusion across the whole subject and environment, but restore enough edge separation to make the face and main action easier to read. Keep subdued microcontrast, soft highlights and fine grain. Do not return to razor-sharp eyes or individually resolved fur.
```

## 原构图局部换脸

适用于原图已为同类动物、只需更换身份的任务。表达原图真实表情，不以通用的“可爱”替换。

```text
Use case: identity-preserve.
Image 1 is the ORIGINAL EDIT TARGET and the sole compositional master.
Image 2 is FACIAL IDENTITY ONLY: [describe the actual target identity].
Any additional style image supplies optical softness only.

Perform a local facial identity replacement on image 1. Preserve its original camera angle, perspective, crop, head position and scale, head tilt, body, clothing, limb positions, background, props and empty space. Match the face to image 2 without importing its outfit, scene, pose or lighting. Keep [specific original expression, eye direction, mouth shape and distinctive small gesture]. Replace [specific identity features] while maintaining the original pose and silhouette.

Match the original image's degree of blur and lighting across the replaced face. Do not zoom, pull back, straighten the head, reveal cropped limbs, restage the scene, sharpen the face or add objects. Produce one edited image in the original framing.
```

本系列白色小狗的可选身份描述：

```text
The same small white bichon/poodle-like puppy: broad rounded fluffy white head, soft rounded DROOPING furry dog ears, very dark round eyes, distinctive BROWN-PINK canine nose and broad two-lobed plush white muzzle. The chef reference supplies identity only; do not transfer chef hat, apron, rolling pin or kitchen.
```

换脸任务有现成柔焦时以原图为准，不因使用此 skill 额外加强失焦，也不自动加粉紫色。

## 新生活场景

```text
Create one [requested aspect ratio] photographic image of [subject] doing [requested action] in [setting].
Identity reference: [provided identity image, if any], identity only.
Style reference: [chosen bundled style image], optical softness and scene-appropriate light/color only.

Show [specific pose, expression and necessary props]. [Requested framing; if unspecified and appropriate: small subject, roughly one quarter to one third of frame height, with generous surroundings and calm breathing room.] Preserve the same recognizable identity through the softness. Use natural species-appropriate anatomy and the requested number of subjects.

[Insert the matching style module.]

Deliver one standalone image. Add no text, branding, watermarks, frames or collage unless requested. Do not copy incidental actions, clothes or settings from the identity/style references.
```

## 原图中具体表情的保留

| 用户或原图含义 | 提示词要点 |
| --- | --- |
| 耀武扬威、神气 | cocky, triumphant, playfully showing off; preserve the narrow half-lidded eyes, raised chin and smug pursed mouth; not sleepy |
| 疑惑歪头 | preserve the exact head tilt, puzzled expression, eye direction and cheek-propping paw; do not straighten the head |
| 闭眼嘟嘴 | awake, eyes intentionally closed, tiny pursed mouth; retain the requested activity, not an inferred sleeping scene |
| 生病也在学习 | preserve the tissue plugs below the nostrils, weary but determined look and writing pose; the white plugs are tissue, not teeth |

## 纠偏

- 脸太清楚：只增加脸、鼻、耳、毛发与道具的整体失焦，避免仅加背景散景。
- 泛白看不清：减弱扩散光晕和过曝，让五官与轮廓恢复分离，不靠锐化补救。
- 原构图漂移：重新使用原始编辑目标，强调发生漂移的机位、裁切、头部倾斜或主体比例。
- 表情错读：替换错误的情绪词，明确原图的小动作；不改场景补偿。
- 颜色不对：回到原图光色，只迁移光学柔焦；不把奶油、粉紫和雨灰三种模块混在一起。
