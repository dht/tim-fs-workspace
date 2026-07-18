# TIM filesystem workspace examples

A small collection of runnable TIM watch folders. Each example is independent:
drop a correctly named source file into a folder and TIM writes the generated
artifacts beside it.

| Example | Add this file | What it does |
| --- | --- | --- |
| [`image-to-text/`](image-to-text/) | `name.input.png` | Describes and transcribes an image with several vision providers |
| [`text-to-image/`](text-to-image/) | `name.prompt.txt` | Generates an image with several image providers |
| [`speech-to-text/`](speech-to-text/) | `name.input.mp3` | Transcribes audio with several speech providers |
| [`text-to-speech/`](text-to-speech/) | `name.input.txt` | Synthesizes speech with OpenAI and ElevenLabs |
| [`text-to-video/`](text-to-video/) | `name.prompt.md` | Generates a short video from a prompt |
| [`image-to-character/`](image-to-character/) | `name.input.png` | Turns a source image into a production character card |
| [`character-sheets/`](character-sheets/) | `input.name.png` | Runs TIM's character-sheets convenience bot |
| [`summarize-text/`](summarize-text/) | `note.name.md` | Summarizes Markdown with a local prompt template |
| [`clay-character/`](clay-character/) | `input.name.png` | Restyles a character with a local image prompt |
| [`funny-ad/`](funny-ad/) | `funny.name.txt` | Turns an ad idea into a Seedance-ready script with a local prompt |

## Use

1. Configure the API keys required by the providers enabled in the example.
2. Start TIM with this directory as its workspace.
3. Add or edit a source file using the trigger filename shown above.
4. Inspect the request and generated output files written beside the source.

TIM discovers watch folders at startup. Restart it after adding or renaming an
example folder. Provider settings, models, dimensions, and output suffixes are
all intentionally visible in each folder's `config.json`.

## Local prompts

Prompt-driven examples keep templates in a `_prompts/` subfolder. A template
named `_prompts/prompt.summary.md` is selected with `"promptId": "summary"` in
the same folder's `config.json`. Convenience bots such as `character-sheets`
already bundle their workflow and prompt, so they do not need this subfolder.

The repository excludes generated media, intermediate requests, metadata, and
logs. It keeps only the configs, prompts, documentation, and minimal text inputs
that make the examples understandable.
