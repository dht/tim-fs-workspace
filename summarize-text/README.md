# Summarize text

Add or update `note.name.md`. TIM first creates an LLM request using the local
`_prompts/prompt.summary.md` template, then writes the plain Markdown summary
beside the source.

This example demonstrates `${fileContent}` interpolation and does not use a
schema because its output is Markdown rather than structured JSON.
