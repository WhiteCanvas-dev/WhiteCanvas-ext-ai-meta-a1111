**English** | [日本語](README.ja.md)

# AI Meta — Stable Diffusion / A1111

Reads the prompt, model and generation settings that Stable Diffusion WebUI (A1111) saves in PNG files. You can see them in the right panel and the viewer, and search by them.

![The prompt, model, LoRA and settings of an image in the right panel](docs/screenshot.webp)

## What it does

- Reads the positive and negative prompt, the model (checkpoint), LoRAs, embeddings, and settings such as steps, CFG scale, sampler, seed, clip skip and hires fix
- Shows them in the right panel and the viewer, switching between a tidy view ("Structured Data") and the original text ("Source Text")
- Highlights LoRAs, embeddings and weighting syntax such as `(word:1.2)`
- Copies a single tag when you click it, a whole prompt with its copy button, or everything with the button at the top
- Lets you search with `prompt:`, `negative:` and `model:`, and includes prompts in normal full-text search
- Works for PNG files inside archives that are expanded as virtual items, too

## Settings

Change these under Settings → Extension → AI Meta — Stable Diffusion / A1111. The labels are shown in Japanese. Changes apply right away, without rescanning.

| Setting | What it controls | Default |
|---|---|---|
| Collapse long prompts (長文プロンプトを折りたたみ表示) | Shortens long prompts with a "Show more" button | Off |
| Highlight escaped parentheses (エスケープされた括弧 \\( \\) を強調表示) | Shows literal parentheses in names, such as `artoria pendragon \(lancer\)`, in green | On |
| Show weights as badges (重み付け構文 ( ) をバッジ表示) | When off, hides the parentheses and numbers of `(word:1.4)` | On |
| Highlight LoRA / embeddings (LoRA/Embedding の強調表示) | When off, shows `<lora:name:0.8>` as a plain gray badge | On |
| Show LoRA / embedding weights (LoRA/Embedding の重みをバッジ表示) | When off, hides only the `:0.8` part | On |

All of these change the "Structured Data" view only. "Source Text" always shows the original.

## Good to know

- Only PNG files are read.
- Images made with ComfyUI are left to AI Meta — ComfyUI.
- Prompts are read when an image is imported. For images imported before this extension was installed, right-click them and choose "Rescan".

## Source

Start with `manifest.json` and `plugins/main.js`. The look of the panel is in `panel.css`.
