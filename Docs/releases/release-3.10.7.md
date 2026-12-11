---
slug: release-3-10-7
date: 2026-12-04
title: Release 3.10.7
authors: [momo]
tags: [release]
---
## Summary

SDK Version `3.10.7` adds AI usage disclosure to the world upload flow.

:::warning

**This SDK version still uses Unity 2022.3!**

Do NOT upgrade your projects to Unity 6!

:::

<!--truncate-->

## AI Usage Disclosure

Worlds now need an AI usage selection before you can upload them from the SDK Control Panel. You'll find the new **AI Usage** section under your world's description.

- Choose each of **AI Assets**, **AI Code** and **Other AI** that applies, or choose **No AI** if no generative AI was used to make the world.

  | Option | Meaning |
  | --- | --- |
  | **AI Assets** | Visuals or audio in this world were made with generative AI, such as textures, models, skyboxes, thumbnails, music or voice. |
  | **AI Code** | Scripts or shaders in this world were written with AI assistance. |
  | **Other AI** | AI was used for something else, such as translations, in-world text, testing or AI-made editor tools. |
  | **No AI** | No generative AI was used to make this world. |

- Use the optional **AI Usage Details** field to describe how you used AI, using up to 512 characters. Choosing **No AI** hides and clears it.
- Select the **?** button next to AI Usage to open the [AI Usage Disclosure](/worlds/ai-usage-disclosure) documentation.
- For existing worlds, select **Save Changes** after choosing your AI usage. Uploading a new build doesn't change your world's tags, so the SDK Control Panel won't upload until your selection is saved.

### Scripted Uploads

Uploads through `IVRCSdkWorldBuilderApi`, such as `BuildAndUpload` and `UploadLastBuild`, still work without a selection, but log a warning. This will become an error in a future SDK version.

To add a selection from a script:

- For new worlds, add `ai_assets`, `ai_code`, `ai_other` or `ai_none` to `VRCWorld.Tags`. Uploads fail with an `AiUsageException` if `ai_none` is combined with the others.
- For existing worlds, add the tag to the world's tags with `VRCApi.UpdateWorldInfo`.
