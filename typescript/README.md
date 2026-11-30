# RightNow TypeScript SDK

Call [RightNow](https://www.rightnowai.co) open models and deployments through the verified public gateway.

The package keeps its earlier name, `@runinfra/sdk` on npm, and so do the `RunInfra` client class and the `RUNINFRA_API_KEY`
variable, so code that uses them keeps working. Guide: https://www.rightnowai.co/docs/sdks/open-models/native-typescript

Requires Node.js 18 or newer.

## Install

```bash
npm install @runinfra/sdk
```

## Modality status (v0.3.3)

This SDK is in **beta**. The surfaces below have different verification levels:

| Modality | Surface | Status |
|---|---|---|
| LLM | `client.chat.completions.create`, `client.responses.create` | Beta. Typed helpers for verified LLM and vision-language deployments. |
| Embeddings | `client.embeddings.create` | Beta. Typed helper for verified embedding deployments. |
| Images | `client.images.generate` | Preview. Available when the deployment exposes image generation. |
| Audio (TTS) | `client.audio.speech.create` | Preview. Available when the deployment exposes speech generation. |
| Audio (ASR) | `client.audio.transcriptions.create` | Preview. Available when the deployment exposes transcription. |
| Webhooks | `client.webhooks.verifySignature`, `client.webhooks.constructEvent`, `verifyWebhookSignature`, `constructWebhookEvent` | Local verification helpers only; delivery management is outside the public SDK surface |
| Voice pipeline | `client.voice.pipeline.create` | Preview. Pipeline-scoped helper for co-located audio-to-response deployments. |
| Batch | `client.batches.create`, `client.batches.list`, `client.batches.retrieve`, `client.batches.cancel`, `verifyBatchDelivery` | Preview, from 0.3.0. Batch jobs for models that offer batch, with signed webhook deliveries. |

The dashboard only shows snippets for operations the selected deployment
supports. If a route is unsupported for a deployment, the SDK returns a typed
error instead of silently falling back to another operation.

## Create a client

Use a workspace-scoped key to reach verified active deployments through the `model` field.
Get a workspace API key from RightNow: the quickstart shows how (https://www.rightnowai.co/docs/open-models/quickstart#get-a-workspace-api-key).

The Deploy tab can create a pipeline-scoped key for one optimized pipeline.
The one-time secret is shown once after creation. Store it as `RUNINFRA_API_KEY`
for app snippets before leaving the page.

After an optimization run finishes, open the Deploy view from the dashboard.
Deploy only shows SDK operations that the verified endpoint supports, so copy
the native or OpenAI-compatible snippet from there instead of guessing a route.

```ts
import { RunInfra } from "@runinfra/sdk";

const apiKey = process.env.RUNINFRA_API_KEY;
if (!apiKey) throw new Error("Set RUNINFRA_API_KEY before running this snippet.");

const client = new RunInfra({
  apiKey,
});
```

Use `pipelineId` when the key or integration should be locked to one optimized pipeline.

```ts
const apiKey = process.env.RUNINFRA_API_KEY;
if (!apiKey) throw new Error("Set RUNINFRA_API_KEY before running this snippet.");

const client = new RunInfra({
  apiKey,
  pipelineId: "pipe_123",
});
```

The default base URL is `https://api.runinfra.ai/v1`.
`pipelineId` is trimmed and URL-encoded before it is added to the base URL. Use either `pipelineId` with the default base URL, or a pipeline-scoped `baseURL` such as `https://api.runinfra.ai/v1/pipe_123`. If both point to the same pipeline, the SDK keeps the URL scoped once.
Generated native SDK snippets prefer `pipelineId` with the root `https://api.runinfra.ai/v1` base URL. OpenAI-compatible snippets use the pipeline-scoped base URL because the OpenAI SDK has no pipeline option.
Custom base URLs must use `http` or `https`. Other schemes and malformed URLs are rejected before a bearer API key can be sent.
Remote custom base URLs must use `https`. Plain `http` is accepted only for local development hosts: `localhost`, `127.0.0.1`, `0.0.0.0`, and `[::1]`.
Custom base URLs must not include usernames or passwords.
Custom base URLs must not include query strings or fragments.

## Server-side only

The TypeScript SDK targets Node.js 18 or newer. RightNow API keys are bearer
secrets. Do not put `RUNINFRA_API_KEY` in browser code and do not initialize
this SDK in public client bundles with a secret API key. The SDK fails closed
when it detects a browser runtime; keep calls on a Node.js server route,
backend proxy, API service, or backend job. Browser apps should call your own
server first, then your server calls RightNow with the workspace or
pipeline-scoped key. Direct browser token flows are not supported by the public
SDK. If you are deliberately using a controlled non-public browser-like runtime,
pass `dangerouslyAllowBrowser: true` and own that risk.

CI runs the unit tests on Node.js 20, 22 and 24. On Node.js 18 it type-checks, builds, packs and smoke-tests the installed package.

Unknown TypeScript client option keys are rejected so typos such as `baseUrl` or `api_key` do not silently change the gateway, authentication, timeout, retry, or runtime-safety behavior. Use `baseURL` for custom server-side gateway URLs.

## Responses and streaming

```ts
const stream = await client.responses.create({
  model: "llama-3.1-8b",
  input: "Hello",
  max_output_tokens: 512,
  stream: true,
});

for await (const event of stream) {
  if (event.type === "response.output_text.delta") {
    process.stdout.write(event.delta ?? "");
  }
}

console.log(stream.requestId);
```

Breaking out of the `for await` loop cancels the underlying SSE reader and
releases the reader lock. If you manually advance the stream iterator, call
`return()` on that iterator when you stop early so local response resources are
released. Streaming transport-level backend cancellation is best effort, and
streaming calls are not automatically retried.

### When a stream fails or is cut

A stream is complete only when it carried its end marker: `[DONE]` on a chat
stream, `response.completed` on a Responses stream. The loop ends quietly in
that case alone. Otherwise the iteration throws, after it has yielded every
event that came first:

- `RunInfraStreamError` when the API reports a failure on the open stream: a
  frame that holds an `error` object, or a `response.failed` event on a
  Responses stream. It keeps the API's `type` and `code`, the request id as
  `requestId`, and `retryable` when the API marked the failure. Its `status` is
  `0`, because the failure arrived after the HTTP status.
- `RunInfraStreamIncompleteError` when the body ends without the end marker:
  the connection was cut or the stream was closed early.

Either way the answer is not whole, even though the HTTP status was 200. Keep
what was yielded only if a partial answer is useful to you. Leaving the loop
early throws nothing. Before 0.3.1 both cases ended the loop silently, as if
the answer were complete.

```ts
import { RunInfraStreamError, RunInfraStreamIncompleteError } from "@runinfra/sdk";

const chatStream = await client.chat.completions.create({
  model: "your-deployed-model-id",
  messages: [{ role: "user", content: "Count from one to three." }],
  stream: true,
});

let answer = "";
try {
  for await (const chunk of chatStream) {
    answer += chunk.choices?.[0]?.delta?.content ?? "";
  }
} catch (error) {
  if (error instanceof RunInfraStreamError) {
    console.error("The stream failed.", error.code, error.requestId, error.retryable);
  } else if (error instanceof RunInfraStreamIncompleteError) {
    console.error("The stream was cut short.", error.requestId);
  } else {
    throw error;
  }
}
```

### When a streamed call is answered with JSON

A streamed call that repeats an `Idempotency-Key` the API has already answered gets one JSON object back instead of an event stream: `Content-Type: application/json` and `X-RunInfra-Idempotent-Replay: true`. The SDK does not read that as a cut stream. The stream yields the object once, marked `_idempotent_replay: true` as a non-streamed answer is, and the loop ends quietly. Check the mark before you read deltas from an event: a replayed answer is not a new stream of deltas. Any other successful answer that is JSON instead of an event stream is yielded once in the same way, without the mark. A JSON body that cannot be read throws `RunInfraStreamIncompleteError`. Before 0.3.1 such an answer ended the loop with no event at all.

```ts
for await (const event of chatStream) {
  if (event._idempotent_replay) {
    console.log("Already answered. This is the API's receipt for the first call.", event);
    continue;
  }
  answer += event.choices?.[0]?.delta?.content ?? "";
}
```

The `/v1/responses` route is a chat-completions compatibility adapter. The gateway converts supported `input` and `instructions` values into chat messages, forwards the supported request through the chat-completions serving path, and rewraps the result into a Responses-style envelope. It does not claim full OpenAI Responses state, include, reasoning, tool, conversation-item, or background-job semantics.

## Supported public routes

- `models.list()`
- `models.retrieve(model)`
- `responses.create()`
- `chat.completions.create()`
- `embeddings.create()`
- `audio.speech.create()`
- `audio.transcriptions.create()`
- `images.generate()`
- `voice.pipeline.create()`
- `batches.create()`
- `batches.list()`
- `batches.retrieve(batchId)`
- `batches.cancel(batchId)`

## OpenAI-compatible parameter scope

The native SDK validates the minimum request fields locally, then forwards
OpenAI-style JSON or multipart fields that preserve the typed response shape.
The typed native SDK subset is:

- Chat Completions: `model`, `messages`, `stream`, `temperature`, `top_p`,
  `max_tokens`, `stop`, `presence_penalty`, `frequency_penalty`, `user`, and
  `metadata`; streaming usage chunks are covered separately with
  `stream_options.include_usage`.
- Chat Completions also types, from 0.3.1, the other request fields the API
  documents: `top_k`, `min_p`, `repetition_penalty`, `n`, `best_of`,
  `logit_bias`, `parallel_tool_calls`, `reasoning_effort`, `reasoning`,
  `include_reasoning`, `prompt_cache_key`, `service_tier`, `store`,
  `safety_identifier`, `modalities`, `audio`, `prediction`, `verbosity`,
  `web_search_options`, `moderation`, `functions`, and `function_call`. They
  are sent as given; whether a model accepts one depends on the model. Each of
  them is still accepted in `extraBody` too, where it had to go before, as long
  as the request does not name it as well.
- Responses: `model`, `input`, `stream`, `instructions`, `temperature`,
  `top_p`, `tools`, `tool_choice`, `response_format`, and `max_output_tokens`.
- Embeddings: `model`, `input`, `encoding_format: "float"`, and `dimensions`
  when the deployed embedding backend advertises dimension control.
- Images: `model`, `prompt`, `n`, plus optional `size` and `response_format`
  when the deployed image backend advertises them.
- Image `quality`, `style`, and `user` are typed pass-through OpenAI-style
  options when the deployed image backend supports them.
- Audio speech: `model`, `input`, `voice` or `ref_audio` plus `ref_text`, and
  optional `task_type` and `response_format`.
- Audio transcriptions: `model`, `file`, `filename`, optional `language`,
  optional `prompt`, and JSON response formats only.

The native typed helpers do not claim GA support for tool calls, structured
JSON schema outputs, logprobs, seeds, service tiers, parallel tool calls,
Responses state/include/reasoning controls, embedding base64 output, image
streaming or partial images, audio streaming, audio translations, or direct
browser API-key use. Embedding
`encoding_format` values other than `"float"` and transcription
`response_format` values other than `"json"` or `"verbose_json"` are rejected
locally because they would not match the typed native SDK response objects.
Unsupported OpenAI-style body parameters must fail with a clear traced 4xx
gateway error.

LLM pass-through options are typed for parity with the Python SDK and OpenAI-style
request shapes, but actual support depends on the deployed backend.
Embedding `user`, TTS `speed`, and ASR `temperature` are typed pass-through
options for SDK parity, but actual support depends on the deployed backend.

## Tool calls

`ChatMessage` types the whole tool-calling turn. An assistant message carries
the model's calls in `tool_calls`, and its `content` is `null` or left out when
it carries nothing else. Answer each call with a `tool` message
(`ChatToolMessage`) that repeats the call's `id` as `tool_call_id`. On a
stream, `delta.tool_calls` carries the pieces of each call and
`delta.reasoning` the model's thinking.

```ts
import type { ChatMessage, ChatToolMessage } from "@runinfra/sdk";

const tools = [{
  type: "function",
  function: {
    name: "get_weather",
    description: "Get the current weather for a city",
    parameters: { type: "object", properties: { city: { type: "string" } }, required: ["city"] },
  },
}];
const messages: ChatMessage[] = [{ role: "user", content: "What is the weather in Paris?" }];

const first = await client.chat.completions.create({ model: "your-deployed-model-id", messages, tools });
const asked = first.choices?.[0]?.message;
if (asked?.tool_calls?.length) {
  // Send the whole assistant message back, then one tool message per call.
  messages.push(asked);
  for (const call of asked.tool_calls) {
    const args = JSON.parse(call.function.arguments) as { city?: string };
    const result: ChatToolMessage = {
      role: "tool",
      tool_call_id: call.id,
      content: JSON.stringify({ city: args.city, temp_c: 21 }),
    };
    messages.push(result);
  }
  const second = await client.chat.completions.create({ model: "your-deployed-model-id", messages, tools });
  console.log(second.choices?.[0]?.message?.content);
}
```

The arguments of a call arrive as a JSON string the model wrote: parse and
check them before you run anything. Tool calling depends on the model.

## Text to speech

TTS deployments can expose named voices or Base/reference-audio voice cloning.
Use `RUNINFRA_TTS_VOICE` when the deployment lists a voice or speaker. Use
`RUNINFRA_TTS_REF_AUDIO` and `RUNINFRA_TTS_REF_TEXT` when the deployment expects
reference-audio input.

```ts
const voice = process.env.RUNINFRA_TTS_VOICE?.trim();
const refAudio = process.env.RUNINFRA_TTS_REF_AUDIO?.trim();
const refText = process.env.RUNINFRA_TTS_REF_TEXT?.trim();
const taskType = process.env.RUNINFRA_TTS_TASK_TYPE?.trim() || "Base";

const speechVoice = voice
  ? { voice }
  : refAudio && refText
    ? { ref_audio: refAudio, ref_text: refText, task_type: taskType }
    : null;

if (!speechVoice) {
  throw new Error("Set RUNINFRA_TTS_VOICE, or RUNINFRA_TTS_REF_AUDIO and RUNINFRA_TTS_REF_TEXT.");
}

const audio = await client.audio.speech.create({
  model: "your-tts-model-id",
  input: "Hello from your optimized RunInfra endpoint.",
  ...speechVoice,
});
```

`RunInfraAudioResponse.stream()` exposes the native `ReadableStream<Uint8Array>`
from `fetch` without buffering it. Use it for large TTS responses when the caller
owns `getReader()`, cancellation, and slow-consumer backpressure. The SDK does
not auto-retry or replay binary TTS streams; use `arrayBuffer()` or `blob()` when
you want SDK read-timeout wrapping for a finite body.

## Batch jobs

Preview, from 0.3.0. A batch job takes a JSONL file of chat completion requests and posts each answer to your webhook address. A job has a window of 24 hours. Lines run when the model has spare capacity. A line the job has not run when its window ends is counted `expired` and is not charged. Batch needs a workspace-scoped key and a model that offers batch.

```ts
const { batch } = await client.batches.create(
  {
    model: "deepseek-v4-1-flash-1017",
    input_url: "https://example.org/batch/input.jsonl",
    destination: { type: "webhook", url: "https://example.org/batch/answers" },
    max_cost_cents: 100,
    window_hours: 24,
    name: "nightly-evals",
  },
  { idempotencyKey: "nightly-evals-2026-11-16" },
);

const job = await client.batches.retrieve(batch.id);
console.log(job.batch.batch_state, job.batch.errors, job.batch.cost_microcents);
```

Sending the same create again with the same `idempotencyKey` and the same body answers the earlier job as a normal success: no error and no second job. The same key with a different body is refused with `409`.

- `model`, `input_url`, `destination`, and `max_cost_cents` are required. `max_cost_cents` is the most the job may cost, a whole number from 1 to 100,000,000. `window_hours` is 24, the only value and the default. `name` is a label of at most 64 characters.
- `input_url` is a public HTTPS link on port 443, at most 8,192 bytes, to a JSONL file of at most 50 MiB whose host serves byte ranges (signed links from the common storage services do). A signed link must stay valid until the job's window ends. `destination.url` is a public HTTPS address on port 443.
- Each line of the file is `{"custom_id": "...", "method": "POST", "url": "/v1/chat/completions", "body": {...}}`, at most 4 MiB. `custom_id` is unique in the file (1 to 512 characters) and `body` is a text-only, non-streaming chat completion body whose `model` is the job's model.
- The job starts by itself. It is answered in `batch_state` `validating` and moves through `checked` and `queued` to `running`; `completed`, `expired`, `cancelled`, and `failed` are final, and `end_reason` says why. `batches.retrieve()` adds `errors` (the lines the file check refused, by code, with their first line numbers) and `quote`.
- `failed` never includes an undelivered line, and once a job has ended the counts `succeeded`, `failed`, `expired`, `cancelled`, `undelivered`, and `lines_invalid` add up to `lines_total`.
- `batches.list({ limit, cursor, state, model })` answers `{ batches, next_cursor }`, newest first; pass `next_cursor` as `cursor` for the next page. `batches.cancel(batchId)` answers `{ batch_id, batch_state }` with `cancelled` or `cancelling`.

Before it answers, `batches.create()` posts a signed test delivery `{ "id": "bdt_...", "test": true, "value": "..." }` to `destination.url`. The address passes only when it replies 2xx with a body that contains the posted `value`, within 20 seconds; otherwise the create is refused with `destination_unreachable`. Because of that test the call's default timeout is never below 30 seconds, whatever the client's `timeoutMs`; a per-request `timeoutMs` is used as given.

`batches.create()` is sent once unless you pass `idempotencyKey`. With a key, transient failures are retried with the same key and body. `batches.cancel()` is always sent once. A `409` from a batch route is a final refusal and is never retried. A `503` that asks for a wait above 5 seconds in `Retry-After` is raised at once with `retryAfterMs` set, so a call never blocks on a long wait; a `503` that asks for 5 seconds or less is asked again by the retry rule.

Every refusal of a batch route is a typed error that keeps the gateway's `code`, the `param` it names, `reason`, `retryAfterMs` when the gateway sent `Retry-After`, and `requestId`:

```ts
import { RunInfraError } from "@runinfra/sdk";

try {
  await client.batches.cancel(batch.id);
} catch (error) {
  if (error instanceof RunInfraError && error.code === "batch_ended") {
    // The job had already ended.
  } else if (error instanceof RunInfraError && error.code === "flex_not_available") {
    console.error(error.reason); // "model", "partner", or "price"
  } else {
    throw error;
  }
}
```

The refusal codes are `batch_not_open` (`503`: ask again after the wait the error carries), `invalid_request`, `not_found`, `model_not_sold`, `flex_not_available`, `url_not_public`, `link_expires_too_soon`, `destination_unreachable`, `needs_funds`, `key_spend_limit_reached`, `batch_ended`, and `batches_scope_violation`. `model_not_sold` is a `ModelNotFoundError`; an unknown batch id is a plain `RunInfraError` with status `404` and code `not_found`. A `402` on a batch route is an `InsufficientCreditsError`; read `code` to tell `needs_funds` (the account has never added funds) from `key_spend_limit_reached` (this API key reached its own monthly limit; raise the key's limit or use another key). A file that is refused when it is read, after the create answered, ends the job `failed` with `check_error` `url_not_public`, `link_expires_too_soon`, `file_too_large`, `link_changed`, or `link_not_supported`.

### Verify batch deliveries

Each answered line arrives at your address as one signed `POST`. Copy the workspace's batch signing secret from the dashboard and verify the exact raw body before you use it.

```ts
import { verifyBatchDelivery } from "@runinfra/sdk";

const signingSecret = process.env.RUNINFRA_BATCH_SIGNING_SECRET;
if (!signingSecret?.trim()) throw new Error("Set RUNINFRA_BATCH_SIGNING_SECRET before verifying batch deliveries.");

const delivery = verifyBatchDelivery({
  payload: rawBody,
  headers: request.headers,
  secret: signingSecret,
});

if (delivery.test) {
  // The create's test delivery: reply 2xx with a body that contains delivery.value.
  return new Response(delivery.value, { status: 200 });
}
if (delivery.error) {
  console.error(delivery.custom_id ?? `line ${delivery.line}`, delivery.error.code);
} else {
  console.log(delivery.custom_id, delivery.response, delivery.cost?.microcents);
}
return new Response(null, { status: 204 });
```

`verifyBatchDelivery` takes the raw request body (a string or bytes, never an object you parsed and serialized again) and the request's headers in any case. It checks `webhook-signature`, which is `v1,` followed by the base64 HMAC-SHA-256 of `<webhook-id>.<webhook-timestamp>.<raw body>`, in constant time. The secret is `whsec_` followed by base64, and the HMAC key is the decoded bytes, so any Standard Webhooks library verifies the same deliveries. By default the delivery's `webhook-timestamp` must be within 300 seconds of your clock, so a captured delivery cannot be replayed later. Pass a number as `toleranceSeconds` for another tolerance, or `toleranceSeconds: null` to turn the check off; `now` sets the clock in Unix seconds. A failed check throws `WebhookVerificationError`.

The helper returns one of three typed shapes: `BatchTestDelivery` (`test: true`), `BatchAnswerDelivery` with `custom_id`, `line`, `attempt`, the chat completion in `response`, `usage`, and `cost.microcents`, or `BatchErrorDelivery` with `error.code` for a line that failed after the job started. `id` is the same for the same line and attempt. Key your own writes on it. Any 2xx acknowledges a line. Each answered line is sent to the address once: if the address does not answer 2xx in time, the line is counted `undelivered`, it is not charged, and it is not sent again. So answer 2xx first and do slow work afterwards.

## Timeouts and retries

```ts
const apiKey = process.env.RUNINFRA_API_KEY;
if (!apiKey) throw new Error("Set RUNINFRA_API_KEY before running this snippet.");

const client = new RunInfra({
  apiKey,
  timeoutMs: 60_000,
  maxRetries: 2,
  retryBaseMs: 250,
});
```

### Timeouts

When you set no `timeoutMs`, a non-streamed call is given 750 seconds for the whole call, and a streamed call is given 190 seconds to its response headers and to each later read. The API allows a whole response up to 740 seconds and a stream up to 180 seconds to its first token, so the defaults sit just above both. Your own setting wins: `timeoutMs` on the client applies to every call, and `timeoutMs` in a call's options wins over the client's. Before 0.3.1 the default was 120 seconds for every call, so a long answer the API was still writing was cut off by the SDK.

On Node.js the built-in `fetch` has a limit of its own: it gives up when no response headers arrive within 300 seconds, and a non-streamed answer can keep its headers back until it is whole. So with the built-in `fetch` a non-streamed call gets at most 300 seconds to its response headers, whatever `timeoutMs` says, unless you pass the client a `fetch` that allows more. Stream an answer that may take longer.

A call is never sent again after a timeout, even when it carries an `idempotencyKey` and retries are left: the API may still be working on the first send. The call throws `RunInfraTimeoutError`. Its `clientRequestId` is the `X-Client-Request-Id` the SDK sent, so the call can be found; `requestId` is set only when a response had begun. The same holds when the runtime's `fetch` gives up on the response headers or the body by its own clock, as Node's does after 300 seconds: the SDK throws `RunInfraTimeoutError`, not `RunInfraConnectionError`, and does not send the call again. Before 0.3.1 a `GET` and a keyed call were sent again after the SDK's own timeout.

### Retries

The SDK retries transient transport failures and `408`, `409`, `429`, `500`, `502`, `503`, and `504` responses for safe `GET` requests. Charge-bearing `POST` inference requests retry only when you provide `idempotencyKey`, and automatic POST retries are limited to non-streaming JSON calls whose gateway responses can be replayed safely. Only `responses.create()` and non-streaming `chat.completions.create()` are currently auto-retry replay-safe. Embeddings, images, streaming calls, binary TTS responses, and multipart ASR uploads are sent once even when you provide an idempotency key. Keep `maxRetries: 0` for any cost-sensitive operation whose replay behavior is not documented as safe. The SDK does not retry authentication errors, insufficient credits, or unsupported operations.

For a call that is safe to send again, what the API says comes first:

- `x-should-retry` on the response and `error.retryable` in the error body are obeyed when present. `false` from either means the call is not sent again, whatever its status. `true` allows another send, whatever its status. When the API says nothing, the status decides, as listed above.
- The wait is read from `Retry-After-Ms` first, then from `Retry-After` (whole seconds or an HTTP date), and the SDK sleeps that long.
- A wait above 60 seconds is not slept. The error is raised at once with the wait as `retryAfterMs`, so the call never blocks for minutes and you can plan the next attempt yourself. Before 0.3.1 such a wait was replaced by a short backoff, and the call was sent again sooner than the API asked.
- When the API names no wait, the SDK backs off exponentially from `retryBaseMs`, with jitter, for at most 30 seconds.
- The error body of a failed response is read before the SDK decides, because the API can mark the failure inside it.

Every typed error whose response named a wait carries it as `retryAfterMs`, whatever its status, and `retryable` holds what the API said about asking again.

For replay-safe operations, if the gateway successfully finishes a request but the response body is too large to replay from the idempotency cache, later calls with the same `idempotencyKey` return `idempotency_replay_unavailable` without running or charging the inference again.

`timeoutMs` must be positive, `maxRetries` must be a non-negative integer, and `retryBaseMs` must be non-negative. Unknown per-request option keys are rejected so typos do not silently disable idempotency, tracing, timeout, or retry behavior. Invalid values throw `RunInfraError` with `type: "invalid_request_options"` before any network request is sent.

## Request validation

Required request fields are validated before any network request is sent. The model must be a non-blank string, chat messages must be a non-empty array, each chat message must be an object with a non-empty role, Responses input must be a non-empty string or array, Responses input array items must be objects, JSON request bodies must be serializable and contain only finite numbers, embedding input must be a non-empty string or array of non-empty strings, TTS input and image prompts must be non-empty strings, and ASR file must be a non-empty Blob. ASR multipart filenames are validated before the FormData body is built. Invalid request values throw `RunInfraError` with `type: "invalid_request_options"` and do not reach the gateway or billing path.

Use per-request options when a call needs a shorter timeout, a trace ID, or a retry-safe idempotency key.
TypeScript request interfaces are closed around typed fields, and unknown direct request fields are rejected before any network request is sent. Use `extraBody` in request options for deliberate JSON body extensions, such as an unsupported-parameter probe. `extraBody` is only accepted on JSON body requests. `extraBody` cannot override typed request fields and is validated before the request is sent.
Custom headers are for app metadata only. They cannot override SDK-controlled headers such as `Authorization`, `Content-Type`, `X-Client-Request-Id`, `Idempotency-Key`, `X-RunInfra-SDK`, or `X-RunInfra-SDK-Version`, and they cannot set transport or credential headers such as `Host`, `Cookie`, `Content-Length`, `Transfer-Encoding`, `Connection`, `Proxy-Authorization`, `Api-Key`, `X-API-Key`, `X-Auth-Token`, or `X-Access-Token`.

```ts
await client.responses.create(
  {
    model: "llama-3.1-8b",
    input: "Summarize this incident.",
  },
  {
    clientRequestId: crypto.randomUUID(),
    idempotencyKey: crypto.randomUUID(),
    timeoutMs: 20_000,
    maxRetries: 0,
  },
);
```

## Typed errors

The SDK exposes `AuthenticationError`, `PermissionDeniedError`, `RateLimitError`, `InsufficientCreditsError`, `DeploymentError`, `ModelNotFoundError`, `RunInfraTimeoutError`, `RunInfraConnectionError`, `RunInfraStreamParseError`, `RunInfraStreamError`, and `RunInfraStreamIncompleteError`. `UnsupportedOperationError` remains exported for compatibility with older v0.1.x code, but current public helpers do not raise it.
Every typed error includes `retryAfterMs` when its response named a wait (`Retry-After-Ms`, else `Retry-After`), and `retryable` when the API said whether asking again helps. Before 0.3.1 only `RateLimitError` and the batch routes' refusals carried the wait.
`RunInfraStreamError` and `RunInfraStreamIncompleteError` are thrown while a stream is read; see "When a stream fails or is cut".
`RunInfraTimeoutError` includes `clientRequestId`, the `X-Client-Request-Id` the SDK sent with the call that timed out.
`PermissionDeniedError.type` preserves a specific gateway discriminator on `403` responses when one is present (for example `byoc_plan_required` when a workspace below the deploy tier calls a BYOC-deployed endpoint); it falls back to `permission_denied`. Branch on `err.type` instead of matching the message string.
`InsufficientCreditsError` includes `currentBalanceCents`, `requiredCents`, and `topupUrl` when the gateway returns them on a `402` response, so you can render an exact top-up prompt without parsing the message.
`RunInfraStreamParseError` includes `requestId` when a malformed SSE frame came from a traced gateway response.
`RunInfraTimeoutError` also covers stalled streaming reads, stalled non-streaming JSON body reads, and stalled binary audio `arrayBuffer()` / `blob()` reads after headers arrive, and includes `requestId` when the response was traced. It also covers the runtime's `fetch` giving up on the response headers or the body by its own clock.
`RunInfraConnectionError` also covers streaming body transport failures, non-streaming JSON body transport failures, and binary audio `arrayBuffer()` / `blob()` transport failures after headers arrive, and includes `requestId` when the response was traced.

JSON helpers return typed response objects for the public gateway contract:
`ModelListResponse`, `ModelObject`, `EmbeddingResponse`, `ResponsesCreateResponse`,
`ChatCompletionResponse`, `TranscriptionResponse`, and `ImageGenerationResponse`.
Binary TTS returns `RunInfraAudioResponse`, and streaming calls return `RunInfraStream`.
Batch helpers return `BatchCreateResponse`, `BatchRetrieveResponse`, `BatchListResponse`, and `BatchCancelResponse` around the typed `BatchJob`.

## Traceability

Every request includes `X-RunInfra-SDK: typescript`, `X-RunInfra-SDK-Version`, and `X-Client-Request-Id`. These headers help support trace requests without changing billing or routing.

When `idempotencyKey` is provided, the SDK sends it as `Idempotency-Key`. Use a unique value for each logical retry-safe operation. Idempotency keys must be non-blank, ASCII, 255 characters or less, and must not contain secrets or personal data.

Successful JSON object responses include `_request_id` when the gateway returns `x-request-id`. Streaming responses expose the same value as `stream.requestId`, malformed stream frames raise `RunInfraStreamParseError` with that request id, and binary audio responses expose it as `response.requestId`. Gateway errors expose `requestId`, `type`, and, when returned by the API, OpenAI-style `code` and `param` metadata such as `unsupported_parameter` and `dimensions`. Log the request id with production errors and customer support reports.

## Webhook verification

Webhook delivery management is outside the public SDK surface. The SDK includes local verification helpers for signed RunInfra webhook deliveries once you receive them in your own server. Always verify the exact raw body before parsing JSON. The `RunInfra-Signature` timestamp must be a non-negative integer Unix second.

```ts
import {
  WebhookVerificationError,
  constructWebhookEvent,
  verifyWebhookSignature,
} from "@runinfra/sdk";

const webhookSecret = process.env.RUNINFRA_WEBHOOK_SECRET;
if (!webhookSecret?.trim()) throw new Error("Set RUNINFRA_WEBHOOK_SECRET before verifying webhook events.");

const event = constructWebhookEvent({
  payload: rawBody,
  signatureHeader: request.headers.get("RunInfra-Signature") ?? "",
  secret: webhookSecret,
});
```

`constructWebhookEvent` verifies the signature, checks timestamp tolerance, and parses JSON. Use `verifyWebhookSignature` when your framework parses JSON separately and you only need to validate the raw delivery. Invalid signatures, stale timestamps, and invalid webhook JSON raise `WebhookVerificationError`.

## OpenAI-compatible clients

OpenAI-compatible clients can use the same verified base URL:

```ts
import OpenAI from "openai";

const apiKey = process.env.RUNINFRA_API_KEY;
if (!apiKey) throw new Error("Set RUNINFRA_API_KEY before running this snippet.");

const client = new OpenAI({
  apiKey,
  baseURL: "https://api.runinfra.ai/v1/pipe_123",
});
```

## Voice pipelines and webhooks

Co-located voice pipelines are available through the native
`client.voice.pipeline.create()` helper on pipeline-scoped keys. The helper
posts binary audio to the pipeline-scoped `/pipeline` route and returns the JSON
transcript / response envelope.

Webhook delivery management is handled outside the public SDK surface. Local
signature verification helpers are available now.
