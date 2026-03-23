---
name: summarize
description: |
  Fast CLI to summarize URLs, local files, and YouTube links using AI models.
  Supports OpenAI, Anthropic, xAI, and Google Gemini models.
  
  **Quick Start:**
  - summarize "https://example.com"
  - summarize "/path/to/file.pdf" --model google/gemini-3-flash-preview
  - summarize "https://youtu.be/xxx" --youtube auto
  
  **Features:**
  - URL content extraction and summarization
  - PDF and local file processing
  - YouTube video transcript summarization
  - Multiple length options (short/medium/long/xl/xxl)
  - JSON output for machine readability
  - Firecrawl fallback for blocked sites
allowed-tools: Bash
---

# Summarize

Fast CLI to summarize URLs, local files, and YouTube links.

## Installation

```bash
brew install steipete/tap/summarize
```

## Quick Start

```bash
summarize "https://example.com" --model google/gemini-3-flash-preview
summarize "/path/to/file.pdf" --model google/gemini-3-flash-preview
summarize "https://youtu.be/dQw4w9WgXcQ" --youtube auto
```

## Model + API Keys

Set the API key for your chosen provider:

- **OpenAI**: `OPENAI_API_KEY`
- **Anthropic**: `ANTHROPIC_API_KEY`
- **xAI**: `XAI_API_KEY`
- **Google**: `GEMINI_API_KEY` (aliases: `GOOGLE_GENERATIVE_AI_API_KEY`, `GOOGLE_API_KEY`)

Default model is `google/gemini-3-flash-preview` if none is set.

## Useful Flags

| Flag | Description |
|------|-------------|
| `--length short\|medium\|long\|xl\|xxl` | Set summary length |
| `--max-output-tokens` | Limit output tokens |
| `--extract-only` | Extract content without summarizing (URLs only) |
| `--json` | Machine-readable output |
| `--firecrawl auto\|off\|always` | Fallback extraction for blocked sites |
| `--youtube auto` | YouTube transcript extraction (requires `APIFY_API_TOKEN`) |

## Configuration

Optional config file: `~/.summarize/config.json`

```json
{
  "model": "openai/gpt-5.2"
}
```

### Optional Services

- `FIRECRAWL_API_KEY` - For blocked sites
- `APIFY_API_TOKEN` - For YouTube fallback

## Examples

```bash
# Summarize a web article
summarize "https://techcrunch.com/2026/03/20/ai-news"

# Summarize with specific length
summarize "https://example.com" --length short

# Process PDF
summarize "/Users/me/Documents/report.pdf" --model google/gemini-3-flash-preview

# YouTube video
summarize "https://youtu.be/abc123" --youtube auto --length medium

# JSON output for piping
summarize "https://example.com" --json | jq '.summary'
```

## License

MIT-0 - Free to use, modify, and redistribute. No attribution required.
