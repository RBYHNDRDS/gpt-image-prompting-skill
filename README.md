# gpt-image-prompting

A Claude Code / Claude Agent SDK **skill** for writing high-quality prompts for OpenAI's `gpt-image-2` (and `gpt-image-1.5` / `gpt-image-1` / `gpt-image-1-mini`).

Distilled from the [OpenAI Cookbook prompting guide](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-models-prompting-guide.ipynb) into a single skill file: model/size/quality decision matrix, the 10 prompting fundamentals, default negative-constraint blocks, and **20 ready-to-fill use-case templates** (infographic, photoreal portrait, logo, ad creative, comic strip, UI mockup, science diagram, pitch slide, style transfer, virtual try-on, sketch → photoreal, product mockup, billboard text, lighting/weather edit, object removal, person-in-scene, multi-image compositing, interior swap, character-consistent illustration).

The skill writes the **prompt string** — it doesn't call the API. Drop the output straight into `client.images.generate()` / `client.images.edit()` or any wrapper (fal.ai, Replicate, etc.).

## Install (Claude Code)

```bash
mkdir -p ~/.claude/skills/gpt-image-prompting
curl -sL https://raw.githubusercontent.com/RBYHNDRDS/gpt-image-prompting-skill/main/SKILL.md \
  -o ~/.claude/skills/gpt-image-prompting/SKILL.md
```

Restart Claude Code. The skill auto-loads when you ask Claude to write a gpt-image prompt (triggers: "write a gpt-image-2 prompt", "make an infographic prompt", "generate a logo with gpt-image", "translate text in this image", etc.).

## Install (Claude Agent SDK / custom agents)

Read `SKILL.md` and inline it (or load on-demand) wherever your agent assembles its system prompt. The frontmatter `name` + `description` is what Claude uses to route to the skill; the body is the actual playbook.

## What's inside

- **Section 0** — model / quality / size decisions (`gpt-image-2` vs `1.5` vs `1` vs `1-mini`, valid resolutions, `input_fidelity` rules)
- **Section 1** — the 10 prompting fundamentals (structure, format, specificity, latency/fidelity, composition, people-pose-action, change-vs-preserve, text-in-images, multi-image refs, iteration)
- **Section 2** — default negative-constraint blocks (no watermark / no logos / verbatim text / preserve list for edits)
- **Section 3** — 20 use-case templates (3.1–3.20)
- **Section 4** — 7-step workflow for assembling a new prompt
- **Section 5** — iteration rules (small single-change follow-ups, restate preserves)

## License

MIT.

Source material credit: OpenAI Cookbook, *GPT Image Generation Models Prompting Guide*.
