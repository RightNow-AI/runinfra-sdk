# RightNow open models SDK

[![npm](https://img.shields.io/npm/v/%40runinfra%2Fsdk.svg?logo=npm&label=%40runinfra%2Fsdk)](https://www.npmjs.com/package/@runinfra/sdk)
[![PyPI](https://img.shields.io/pypi/v/runinfra.svg?logo=pypi&label=runinfra)](https://pypi.org/project/runinfra/)
[![CI](https://github.com/RightNow-AI/runinfra-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/RightNow-AI/runinfra-sdk/actions/workflows/ci.yml)
[![SLSA provenance](https://img.shields.io/badge/SLSA-provenance-7eb35e?logo=sigstore)](https://docs.npmjs.com/about-package-provenance-statements)
[![License](https://img.shields.io/badge/license-Proprietary-blue.svg)](./LICENSE)

Official client SDKs for [RightNow](https://www.rightnowai.co) open models: open-weight
models served on our GPUs through one API.

The packages keep their earlier names, `@runinfra/sdk` on npm and `runinfra` on PyPI, and so
do the `RunInfra` client class and the `RUNINFRA_API_KEY` variable, so code that uses them
keeps working.

## Install

```bash
# TypeScript / JavaScript
npm install @runinfra/sdk

# Python
pip install runinfra
```

## Quick start

```ts
import { RunInfra } from "@runinfra/sdk";

const apiKey = process.env.RUNINFRA_API_KEY;
if (!apiKey) throw new Error("Set RUNINFRA_API_KEY before running this snippet.");

const client = new RunInfra({ apiKey });

const response = await client.chat.completions.create({
  model: "your-deployed-model-id",
  messages: [{ role: "user", content: "Hello!" }],
});

console.log(response.choices?.[0]?.message?.content);
```

```python
import os
from runinfra import RunInfra

api_key = os.environ.get("RUNINFRA_API_KEY")
if not api_key:
    raise RuntimeError("Set RUNINFRA_API_KEY before running this snippet.")

client = RunInfra(api_key=api_key)

response = client.chat.completions.create(
    model="your-deployed-model-id",
    messages=[{"role": "user", "content": "Hello!"}],
)

print(response["choices"][0]["message"]["content"])
```

The same key also works at `https://api.rightnowai.co/v1` through the base URL option (`baseURL` in TypeScript, `base_url` in Python) for these calls: `POST /v1/chat/completions`, `POST /v1/responses`, `POST /v1/messages`, `GET /v1/models`, `GET /v1/credits`, and `POST /v1/decisions`. Keep the default host for every other call.

## Packages

| Package | Registry | Source | Status |
|---|---|---|---|
| [`@runinfra/sdk`](https://www.npmjs.com/package/@runinfra/sdk) | npm | [`typescript/`](./typescript) | Beta |
| [`runinfra`](https://pypi.org/project/runinfra/) | PyPI | [`python/`](./python) | Beta |

See each package's own README + CHANGELOG for surface-level docs.

## Modality status (v0.3.3)

| Surface | Status |
|---|---|
| Chat completions, Responses | Beta. Typed helpers for verified LLM and vision-language deployments. |
| Embeddings | Beta. Typed helper for verified embedding deployments. |
| Images, Audio TTS/ASR | Preview. Available when the selected deployment exposes the matching route. |
| Voice pipeline | Preview. Pipeline-scoped helper for co-located audio-to-response deployments. |
| Batch | Preview, from 0.3.0. Create, list, read, and cancel batch jobs, and verify their signed webhook deliveries. |
| Webhook verification | Local signature verification helpers are available in both SDKs. Delivery management is handled outside the public SDK surface. |

See each package README and changelog for language-specific examples and exact helper names.

## Browser security

RightNow API keys are bearer secrets. Do not put `RUNINFRA_API_KEY` in browser
code. Browser apps should call your server route or backend proxy first, then
your server calls RightNow with the workspace or pipeline-scoped key. Direct
browser token flows are not supported by the public SDK.

## License

Proprietary, source-available. See [LICENSE](./LICENSE). For commercial
licensing inquiries, contact `licensing@runinfra.ai`.

## Package provenance

RightNow publishes SDK packages through trusted publishing where the registry
supports it. npm releases include provenance metadata, and PyPI releases use
the configured trusted publisher chain.

You can inspect npm provenance with:
```bash
npm view @runinfra/sdk@latest dist.attestations
```
For PyPI, open the release page at https://pypi.org/project/runinfra/ and
inspect the publishing details for the selected version.

## Issues + contributing

Open an issue or pull request against this repo. See
[`CONTRIBUTING.md`](./CONTRIBUTING.md) for the workflow + style rules.

For **security issues**, do NOT open a GitHub issue - see
[`SECURITY.md`](./SECURITY.md) for disclosure process.

For RightNow service issues (deployments, billing, account), email
`support@runinfra.ai`.

---
