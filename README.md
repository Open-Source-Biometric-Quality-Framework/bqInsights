# BQInsights

## Development

### Setup

```sh
bun install
bun run build:openbq
```

### Run

```sh
bun run dev:openbq
```

### Build

#### Windows (exe)

```sh
bun run dist:openbq:win
```

#### macOS (dmg)

```sh
bun run dist:openbq:unsigned
```

> macOS Gatekeeper may block the app with the message: “OpenBQ” is damaged and can’t be opened. This is caused by an operating-system bug that incorrectly applies a quarantine flag. The app itself is not damaged.

```sh
# Remove the quarantine attribute in the metadata added by macOS.
xattr -cr /Applications/OpenBQ.app
```

#### Linux (deb)

```sh
bun run dist:openbq:linux
```

## Start LLM service via Docker container

### Start service

```sh
docker run -d --gpus=all -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```

### Pull model

```sh
curl http://localhost:11434/api/pull -d '{"model": "gpt-oss:20b"}'
```

| Model | Size |
| --- | --- |
| gpt-oss:20b | 14GB |
| gemma4:31b | 20GB |
| qwen4:35b-a3b-dflash2-nvfp4 | 37GB |

### Test endpoint

```sh
curl http://localhost:11434/api/generate -d '{
  "model": "gpt-oss:20b",
  "prompt": "Why is the sky blue?",
  "stream": false
}'
```
