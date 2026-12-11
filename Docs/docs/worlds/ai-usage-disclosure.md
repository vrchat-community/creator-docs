---
sidebar_position: 0
---
# AI Usage Disclosure

Before you can upload a world, you must tell VRChat whether you used generative AI to make it. You choose this in the **AI Usage** section of the SDK Control Panel, under your world's description.

## Choosing your AI usage

Choose every option that applies to your world:

| Option | Tag | Meaning |
| --- | --- | --- |
| **AI Assets** | `ai_assets` | Visuals or audio in this world were made with generative AI, such as textures, models, skyboxes, thumbnails, music or voice. |
| **AI Code** | `ai_code` | Scripts or shaders in this world were written with AI assistance. |
| **Other AI** | `ai_other` | AI was used for something else, such as translations, in-world text, testing or AI-made editor tools. |
| **No AI** | `ai_none` | No generative AI was used to make this world. |

**No AI** can't be combined with the other options. Choosing it clears them.

You can describe how you used AI in the optional **AI Usage Details** field, using up to 512 characters. Choosing **No AI** hides and clears this field.

## Where players see your AI usage

Your world's page shows an **AI Usage** section with the options you chose and your AI Usage Details, if you wrote any. AI usage tags don't appear in your world's tag list.

Worlds without any AI usage tags, such as worlds uploaded with an older SDK, don't show this section.

## Updating existing worlds

The SDK stores your AI usage as tags on your world. Uploading a new build doesn't change your world's tags. For an existing world, choose your AI usage and select **Save Changes** before you select **Build & Publish**. The SDK Control Panel won't upload until you do.

## Scripted uploads

If you upload worlds through `IVRCSdkWorldBuilderApi`, such as with `BuildAndUpload` or `UploadLastBuild`, add your AI usage from your script:

- For new worlds, add one or more of the tags above to `VRCWorld.Tags`. To include details, set `VRCWorld.AiDisclosure`.
- For existing worlds, add the tags to your world with `VRCApi.UpdateWorldInfo` before you upload.

Scripted uploads fail if they combine `ai_none` with any other AI usage tag.

Scripted uploads without an AI usage selection behave differently depending on your SDK version:

- In SDK 3.10.7, the upload continues and logs a warning.
- In SDK 3.11.0 and later, the upload fails.

Scripted uploads that fail because of their AI usage tags throw an `AiUsageException`, so your script can catch it separately from other upload errors. That covers combining `ai_none` with other tags, and in 3.11.0 and later, a missing selection.
