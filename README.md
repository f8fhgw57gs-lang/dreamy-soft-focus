# 奶油朦胧柔焦

生成或编辑整幅朦胧、奶油低反差、带轻微光晕与旧数码颗粒的梦幻摄影图。

Skill 名称：`dreamy-soft-focus`。

## 风格预览

| 奶油学习 | 粉紫梦境 | 灰调雨天 |
| --- | --- | --- |
| ![奶油学习柔焦参考](assets/cream-study.png) | ![粉紫梦境柔焦参考](assets/pastel-dream.png) | ![灰调雨天柔焦参考](assets/rain-gray.png) |

人物或动物的脸、毛发、道具与环境一起柔化，身份、表情和主要动作仍可辨认。奶油米色、粉紫与雨灰按场景选择，不统一覆盖成同一种滤镜。

## 主要能力

- 新场景生成：按角色与动作制作柔焦生活照，支持人物、动物和其他生活场景。
- 原图编辑：保留机位、构图、裁切、比例、表情与道具，按指定身份替换主体或面部。
- 系列一致性：分别使用身份与风格参考，避免把参考图的服装、动作和场景一并带入。
- 强度调整：支持更朦胧、粉紫扩散或适度恢复轮廓。

内置[白色小狗身份参考](assets/white-dog-identity.png)是可选角色；提供自己的角色图时，以新图为准。

## 安装

Codex：

```bash
git clone https://github.com/f8fhgw57gs-lang/dreamy-soft-focus.git "$HOME/.codex/skills/dreamy-soft-focus"
```

Claude Code：

```bash
git clone https://github.com/f8fhgw57gs-lang/dreamy-soft-focus.git "$HOME/.claude/skills/dreamy-soft-focus"
```

也可以下载仓库，将包含 `SKILL.md`、`agents/`、`assets/` 和 `references/` 的完整目录放入对应工具的 skill 目录。

## 使用示例

### 新场景

```text
使用 $dreamy-soft-focus 制作一张小狗在窗边听歌的照片，奶油米色，脸和环境一起柔化，主体小一些，周围保留生活场景。
```

### 原构图换脸

```text
使用 $dreamy-soft-focus 编辑图 1。图 1 是构图主图，图 2 只提供小狗身份。只替换面部，保留原图角度、裁切、表情、动作和道具，沿用原图的朦胧程度。
```

### 多图系列

```text
使用 $dreamy-soft-focus，为同一只小狗制作三张生活照：听歌、买菜、看雨。角色保持一致，颜色服从各自场景，输出三张独立图片。
```

## 工具与模型

需要运行环境提供可查看参考图的图像生成或编辑能力。按当前使用者指定的工具和模型执行；未指定时使用环境可用的默认能力。使用参考图编辑时，需要工具支持相应输入。

生成式编辑可能改变局部以外的细节。对严格局部替换，应使用支持局部约束的编辑能力，并核对原图的机位、裁切、表情和动作。

## 包含内容

- [SKILL.md](SKILL.md)：风格、编辑、新场景与系列生成规则。
- [提示词模块](references/prompt-recipes.md)：奶油、粉紫、雨灰及原构图换脸模板。
- `assets/`：三张风格图和一张可选角色身份图。
- `agents/openai.yaml`：工具界面名称与默认调用提示。
