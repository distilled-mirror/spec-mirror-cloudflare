---
title: "Run a Workers AI model"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Run a Workers AI model

Path: API Reference › AI

`POST /accounts/{account_id}/ai/run/{model_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/run/{model_name}`

Runs the Workers AI model specified in the URL path. Send the model's inputs directly in the request body, without a model/input/options wrapper.

Accepts model-specific JSON or binary input. The response format depends on the model and the requested output.

See the [model catalog](https://developers.cloudflare.com/workers-ai/models/) for supported models and their input formats.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-post-run-model.path.account_id`; string, required) — Cloudflare account ID used for this AI model request.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `model_name` (`workers-ai-post-run-model.path.model_name`; string, required) — Workers AI model identifier, including its namespace and model name.
  - example: `"@cf/meta/llama-3.1-8b-instruct"`

## Request body

One of the following:

- `Text Classification`
  - `text` (`workers-ai-post-run-model.1.text`; string, required) — The text that you want to classify
    - minLength: `1`
- `Text To Image`
  - `prompt` (`workers-ai-post-run-model.2.prompt`; string, required) — A text description of the image you want to generate
    - minLength: `1`
  - `guidance` (`workers-ai-post-run-model.2.guidance`; number, optional) — Controls how closely the generated image should adhere to the prompt; higher values make the image more aligned with the prompt
    - default: `7.5`
  - `height` (`workers-ai-post-run-model.2.height`; integer, optional) — The height of the generated image in pixels
    - maximum: `2048` · minimum: `256`
  - `image` (`workers-ai-post-run-model.2.image`; array of number, optional) — For use with img2img tasks. An array of integers that represent the image data constrained to 8-bit unsigned integer values
  - `image_b64` (`workers-ai-post-run-model.2.image_b64`; string, optional) — For use with img2img tasks. A base64-encoded string of the input image
  - `mask` (`workers-ai-post-run-model.2.mask`; array of number, optional) — An array representing An array of integers that represent mask image data for inpainting constrained to 8-bit unsigned integer values
  - `negative_prompt` (`workers-ai-post-run-model.2.negative_prompt`; string, optional) — Text describing elements to avoid in the generated image
  - `num_steps` (`workers-ai-post-run-model.2.num_steps`; integer, optional) — The number of diffusion steps; higher values can improve quality but take longer
    - maximum: `20` · default: `20`
  - `seed` (`workers-ai-post-run-model.2.seed`; integer, optional) — Random seed for reproducibility of the image generation
  - `strength` (`workers-ai-post-run-model.2.strength`; number, optional) — A value between 0 and 1 indicating how strongly to apply the transformation during img2img tasks; lower values make the output closer to the input image
    - default: `1`
  - `width` (`workers-ai-post-run-model.2.width`; integer, optional) — The width of the generated image in pixels
    - maximum: `2048` · minimum: `256`
- `Text To Speech`
  - `prompt` (`workers-ai-post-run-model.3.prompt`; string, required) — A text description of the audio you want to generate
    - minLength: `1`
  - `lang` (`workers-ai-post-run-model.3.lang`; string, optional) — The speech language (e.g., 'en' for English, 'fr' for French). Defaults to 'en' if not specified
    - default: `"en"`
- `Text Embeddings`
  - `text` (`workers-ai-post-run-model.4.text`; one of, required)
    - one of the following:
      - `string` — The text to embed
      - `array<string>` — Batch of text values to embed
- `Automatic Speech Recognition`
  - one of the following:
    - `string`
    - `object`
      - `audio` (`workers-ai-post-run-model.5.2.audio`; array of number, required) — An array of integers that represent the audio data constrained to 8-bit unsigned integer values
      - `source_lang` (`workers-ai-post-run-model.5.2.source_lang`; string, optional) — The language of the recorded audio
      - `target_lang` (`workers-ai-post-run-model.5.2.target_lang`; string, optional) — The language to translate the transcription into. Currently only English is supported.
- `Image Classification`
  - one of the following:
    - `string` — The image to classify
    - `object`
      - `image` (`workers-ai-post-run-model.6.2.image`; array of number, required) — An array of integers that represent the image data constrained to 8-bit unsigned integer values
- `Object Detection`
  - one of the following:
    - `string` — The image to use for detection
    - `object`
      - `image` (`workers-ai-post-run-model.7.2.image`; array of number, optional) — An array of integers that represent the image data constrained to 8-bit unsigned integer values
- `Text Generation`
  - every option has:
    - `frequency_penalty` (`<option>.frequency_penalty`; number, optional) — Decreases the likelihood of the model repeating the same lines verbatim.
      - maximum: `2` · minimum: `-2`
    - `max_tokens` (`<option>.max_tokens`; integer, optional) — The maximum number of tokens to generate in the response.
      - default: `256`
    - `presence_penalty` (`<option>.presence_penalty`; number, optional) — Increases the likelihood of the model introducing new topics.
      - maximum: `2` · minimum: `-2`
    - `raw` (`<option>.raw`; boolean, optional) — If true, a chat template is not applied and you must adhere to the specific model's expected formatting.
      - default: `false`
    - `repetition_penalty` (`<option>.repetition_penalty`; number, optional) — Penalty for repeated tokens; higher values discourage repetition.
      - maximum: `2` · minimum: `0`
    - `response_format` (`<option>.response_format`; object, optional)
      - `json_schema` (`<option>.response_format.json_schema`; object, optional)
      - `type` (`<option>.response_format.type`; string, optional)
        - one of `"json_object"`, `"json_schema"`
    - `seed` (`<option>.seed`; integer, optional) — Random seed for reproducibility of the generation.
      - maximum: `9999999999` · minimum: `1`
    - `stream` (`<option>.stream`; boolean, optional) — If true, the response will be streamed back incrementally using SSE, Server Sent Events.
      - default: `false`
    - `temperature` (`<option>.temperature`; number, optional) — Controls the randomness of the output; higher values produce more random results.
      - maximum: `5` · minimum: `0` · default: `0.6`
    - `top_k` (`<option>.top_k`; integer, optional) — Limits the AI to choose from the top 'k' most probable words. Lower values make responses more focused; higher values introduce more variety and potential surprises.
      - maximum: `50` · minimum: `1`
    - `top_p` (`<option>.top_p`; number, optional) — Adjusts the creativity of the AI's responses by controlling how many possible words it considers. Lower values make outputs more predictable; higher values allow for more varied and creative responses.
      - maximum: `1` · minimum: `0.001`
  - one of the following, each adding:
    - `Prompt` (`workers-ai-post-run-model.8.1`)
      - `prompt` (`workers-ai-post-run-model.8.1.prompt`; string, required) — The input text prompt for the model to generate a response.
        - minLength: `1`
      - `lora` (`workers-ai-post-run-model.8.1.lora`; string, optional) — Name of the LoRA (Low-Rank Adaptation) model to fine-tune the base model.
    - `Messages` (`workers-ai-post-run-model.8.2`)
      - `messages` (`workers-ai-post-run-model.8.2.messages`; array of object, required) — An array of message objects representing the conversation history.
        - `content` (`workers-ai-post-run-model.8.2.messages.content`; one of, required)
          - one of the following:
            - `string` — The content of the message as a string.
            - `array<object>` — Array of text content parts.
              - `text` (`workers-ai-post-run-model.8.2.messages.content.2.text`; string, optional) — Text content
              - `type` (`workers-ai-post-run-model.8.2.messages.content.2.type`; string, optional) — Type of the content (text)
        - `role` (`workers-ai-post-run-model.8.2.messages.role`; string, required) — The role of the message sender (e.g., 'user', 'assistant', 'system', 'tool').
      - `functions` (`workers-ai-post-run-model.8.2.functions`; array of object, optional)
        - `code` (`workers-ai-post-run-model.8.2.functions.code`; string, required)
        - `name` (`workers-ai-post-run-model.8.2.functions.name`; string, required)
      - `tools` (`workers-ai-post-run-model.8.2.tools`; array\<one of\>, optional) — A list of tools available for the assistant to use.
        - one of the following:
          - `object`
            - `description` (`workers-ai-post-run-model.8.2.tools.1.description`; string, required) — A brief description of what the tool does.
            - `name` (`workers-ai-post-run-model.8.2.tools.1.name`; string, required) — The name of the tool. More descriptive the better.
            - `parameters` (`workers-ai-post-run-model.8.2.tools.1.parameters`; object, required) — Schema defining the parameters accepted by the tool.
              - `properties` (`workers-ai-post-run-model.8.2.tools.1.parameters.properties`; map of object, required) — Definitions of each parameter.
              - `type` (`workers-ai-post-run-model.8.2.tools.1.parameters.type`; string, required) — The type of the parameters object (usually 'object').
              - `required` (`workers-ai-post-run-model.8.2.tools.1.parameters.required`; array of string, optional) — List of required parameter names.
          - `object`
            - `function` (`workers-ai-post-run-model.8.2.tools.2.function`; object, required) — Details of the function tool.
              - `description` (`workers-ai-post-run-model.8.2.tools.2.function.description`; string, required) — A brief description of what the function does.
              - `name` (`workers-ai-post-run-model.8.2.tools.2.function.name`; string, required) — The name of the function.
              - `parameters` (`workers-ai-post-run-model.8.2.tools.2.function.parameters`; object, required) — Schema defining the parameters accepted by the function.
                - `properties` (`workers-ai-post-run-model.8.2.tools.2.function.parameters.properties`; map of object, required) — Definitions of each parameter.
                - `type` (`workers-ai-post-run-model.8.2.tools.2.function.parameters.type`; string, required) — The type of the parameters object (usually 'object').
                - `required` (`workers-ai-post-run-model.8.2.tools.2.function.parameters.required`; array of string, optional) — List of required parameter names.
            - `type` (`workers-ai-post-run-model.8.2.tools.2.type`; string, required) — Specifies the type of tool (e.g., 'function').
- `Translation`
  - `target_lang` (`workers-ai-post-run-model.9.target_lang`; string, required) — The language code to translate the text into (e.g., 'es' for Spanish)
  - `text` (`workers-ai-post-run-model.9.text`; string, required) — The text to be translated
    - minLength: `1`
  - `source_lang` (`workers-ai-post-run-model.9.source_lang`; string, optional) — The language code of the source text (e.g., 'en' for English). Defaults to 'en' if not specified
    - default: `"en"`
- `Summarization`
  - `input_text` (`workers-ai-post-run-model.10.input_text`; string, required) — The text that you want the model to summarize
    - minLength: `1`
  - `max_length` (`workers-ai-post-run-model.10.max_length`; integer, optional) — The maximum length of the generated summary in tokens
    - default: `1024`
- `Image To Text`
  - one of the following:
    - `string` — Binary string representing the image contents.
    - `object`
      - `image` (`workers-ai-post-run-model.11.2.image`; one of, required)
        - one of the following:
          - `array<number>` — An array of integers that represent the image data constrained to 8-bit unsigned integer values
          - `string` — Binary string representing the image contents.
      - `frequency_penalty` (`workers-ai-post-run-model.11.2.frequency_penalty`; number, optional) — Decreases the likelihood of the model repeating the same lines verbatim.
      - `max_tokens` (`workers-ai-post-run-model.11.2.max_tokens`; integer, optional) — The maximum number of tokens to generate in the response.
        - default: `512`
      - `presence_penalty` (`workers-ai-post-run-model.11.2.presence_penalty`; number, optional) — Increases the likelihood of the model introducing new topics.
      - `prompt` (`workers-ai-post-run-model.11.2.prompt`; string, optional) — The input text prompt for the model to generate a response.
      - `raw` (`workers-ai-post-run-model.11.2.raw`; boolean, optional) — If true, a chat template is not applied and you must adhere to the specific model's expected formatting.
        - default: `false`
      - `repetition_penalty` (`workers-ai-post-run-model.11.2.repetition_penalty`; number, optional) — Penalty for repeated tokens; higher values discourage repetition.
      - `seed` (`workers-ai-post-run-model.11.2.seed`; number, optional) — Random seed for reproducibility of the generation.
      - `temperature` (`workers-ai-post-run-model.11.2.temperature`; number, optional) — Controls the randomness of the output; higher values produce more random results.
      - `top_k` (`workers-ai-post-run-model.11.2.top_k`; number, optional) — Limits the AI to choose from the top 'k' most probable words. Lower values make responses more focused; higher values introduce more variety and potential surprises.
      - `top_p` (`workers-ai-post-run-model.11.2.top_p`; number, optional) — Controls the creativity of the AI's responses by adjusting how many possible words it considers. Lower values make outputs more predictable; higher values allow for more varied and creative responses.
- `Image Text To Text`
  - every option has:
    - `image` (`<option>.image`; string, required) — Image in base64 encoded format.
    - `frequency_penalty` (`<option>.frequency_penalty`; number, optional) — Decreases the likelihood of the model repeating the same lines verbatim.
    - `ignore_eos` (`<option>.ignore_eos`; boolean, optional) — Whether to ignore the EOS token and continue generating tokens after the EOS token is generated.
    - `max_tokens` (`<option>.max_tokens`; integer, optional) — The maximum number of tokens to generate in the response.
      - default: `512`
    - `presence_penalty` (`<option>.presence_penalty`; number, optional) — Increases the likelihood of the model introducing new topics.
    - `repetition_penalty` (`<option>.repetition_penalty`; number, optional) — Penalty for repeated tokens; higher values discourage repetition.
    - `seed` (`<option>.seed`; number, optional) — Random seed for reproducibility of the generation.
    - `temperature` (`<option>.temperature`; number, optional) — Controls the randomness of the output; higher values produce more random results.
    - `top_k` (`<option>.top_k`; number, optional) — Limits the AI to choose from the top 'k' most probable words. Lower values make responses more focused; higher values introduce more variety and potential surprises.
    - `top_p` (`<option>.top_p`; number, optional) — Controls the creativity of the AI's responses by adjusting how many possible words it considers. Lower values make outputs more predictable; higher values allow for more varied and creative responses.
  - one of the following, each adding:
    - `object` (`workers-ai-post-run-model.12.1`)
      - `prompt` (`workers-ai-post-run-model.12.1.prompt`; string, required) — The input text prompt for the model to generate a response.
        - minLength: `1`
    - `object` (`workers-ai-post-run-model.12.2`)
      - `messages` (`workers-ai-post-run-model.12.2.messages`; array of object, required) — An array of message objects representing the conversation history.
        - `content` (`workers-ai-post-run-model.12.2.messages.content`; any of, required)
          - any of the following:
            - `string` — The content of the message as a string.
            - `array<object>` — Array of content parts (text, image_url, etc.).
              - `type` (`workers-ai-post-run-model.12.2.messages.content.2.type`; string, required) — Type of the content part (e.g. 'text', 'image_url').
              - `image_url` (`workers-ai-post-run-model.12.2.messages.content.2.image_url`; object, optional) — Image URL object (when type is 'image_url').
                - `url` (`workers-ai-post-run-model.12.2.messages.content.2.image_url.url`; string, required) — Image URI with data (e.g. data:image/jpeg;base64,/9j/...).
              - `text` (`workers-ai-post-run-model.12.2.messages.content.2.text`; string, optional) — Text content (when type is 'text').
        - `role` (`workers-ai-post-run-model.12.2.messages.role`; string, required) — The role of the message sender (e.g., 'user', 'assistant', 'system', 'tool').
- `Multimodal Embeddings`
  - `image` (`workers-ai-post-run-model.13.image`; string, optional) — Image in base64 encoded format.
    - minLength: `1`
  - `text` (`workers-ai-post-run-model.13.text`; array of string, optional)
    - minLength: `1`

## Example request

```json
{
  "text": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/run/$MODEL_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"text":"<text>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.ai.run('@cf/meta/llama-3.1-8b-instruct', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  text: 'x',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ai.run(
    model_name="@cf/meta/llama-3.1-8b-instruct",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    text="x",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AI.Run(
    context.TODO(),
    "@cf/meta/llama-3.1-8b-instruct",
    ai.AIRunParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Model response

#### Example

```json
{
  "result": [
    {
      "label": "string",
      "score": 0
    }
  ]
}
```

- `result` (`workers-ai-post-run-model.response.200.result`; one of, optional)
  - one of the following:
    - `Text Classification` — An array of classification results for the input text
      - `label` (`workers-ai-post-run-model.response.200.result.1.label`; string, optional) — The classification label assigned to the text (e.g., 'POSITIVE' or 'NEGATIVE')
      - `score` (`workers-ai-post-run-model.response.200.result.1.score`; number, optional) — Confidence score indicating the likelihood that the text belongs to the specified label
    - `Text To Image` — The generated image in PNG format
    - `Text To Speech`
      - one of the following:
        - `object`
          - `audio` (`workers-ai-post-run-model.response.200.result.3.1.audio`; string, optional) — The generated audio in MP3 format, base64-encoded
        - `string` — The generated audio in MP3 format
    - `Text Embeddings`
      - `data` (`workers-ai-post-run-model.response.200.result.4.data`; array of array\<number\>, optional) — Embeddings of the requested text values
      - `shape` (`workers-ai-post-run-model.response.200.result.4.shape`; array of number, optional)
    - `Automatic Speech Recognition`
      - `text` (`workers-ai-post-run-model.response.200.result.5.text`; string, required) — The transcription
      - `vtt` (`workers-ai-post-run-model.response.200.result.5.vtt`; string, optional)
      - `word_count` (`workers-ai-post-run-model.response.200.result.5.word_count`; number, optional)
      - `words` (`workers-ai-post-run-model.response.200.result.5.words`; array of object, optional)
        - `end` (`workers-ai-post-run-model.response.200.result.5.words.end`; number, optional) — The ending second when the word completes
        - `start` (`workers-ai-post-run-model.response.200.result.5.words.start`; number, optional) — The second this word begins in the recording
        - `word` (`workers-ai-post-run-model.response.200.result.5.words.word`; string, optional)
    - `Image Classification`
      - `label` (`workers-ai-post-run-model.response.200.result.6.label`; string, optional) — The predicted category or class for the input image based on analysis
      - `score` (`workers-ai-post-run-model.response.200.result.6.score`; number, optional) — A confidence value, between 0 and 1, indicating how certain the model is about the predicted label
    - `Object Detection` — An array of detected objects within the input image
      - `box` (`workers-ai-post-run-model.response.200.result.7.box`; object, optional) — Coordinates defining the bounding box around the detected object
        - `xmax` (`workers-ai-post-run-model.response.200.result.7.box.xmax`; number, optional) — The x-coordinate of the bottom-right corner of the bounding box
        - `xmin` (`workers-ai-post-run-model.response.200.result.7.box.xmin`; number, optional) — The x-coordinate of the top-left corner of the bounding box
        - `ymax` (`workers-ai-post-run-model.response.200.result.7.box.ymax`; number, optional) — The y-coordinate of the bottom-right corner of the bounding box
        - `ymin` (`workers-ai-post-run-model.response.200.result.7.box.ymin`; number, optional) — The y-coordinate of the top-left corner of the bounding box
      - `label` (`workers-ai-post-run-model.response.200.result.7.label`; string, optional) — The class label or name of the detected object
      - `score` (`workers-ai-post-run-model.response.200.result.7.score`; number, optional) — Confidence score indicating the likelihood that the detection is correct
    - `Text Generation`
      - one of the following:
        - `object`
          - `response` (`workers-ai-post-run-model.response.200.result.8.1.response`; string, required) — The generated text response from the model
          - `tool_calls` (`workers-ai-post-run-model.response.200.result.8.1.tool_calls`; array of object, optional) — An array of tool calls requests made during the response generation
            - `arguments` (`workers-ai-post-run-model.response.200.result.8.1.tool_calls.arguments`; object, optional) — The arguments passed to be passed to the tool call request
            - `name` (`workers-ai-post-run-model.response.200.result.8.1.tool_calls.name`; string, optional) — The name of the tool to be called
          - `usage` (`workers-ai-post-run-model.response.200.result.8.1.usage`; object, optional) — Usage statistics for the inference request
            - `completion_tokens` (`workers-ai-post-run-model.response.200.result.8.1.usage.completion_tokens`; number, optional) — Total number of tokens in output
              - default: `0`
            - `prompt_tokens` (`workers-ai-post-run-model.response.200.result.8.1.usage.prompt_tokens`; number, optional) — Total number of tokens in input
              - default: `0`
            - `total_tokens` (`workers-ai-post-run-model.response.200.result.8.1.usage.total_tokens`; number, optional) — Total number of input and output tokens
              - default: `0`
        - `string`
    - `Translation`
      - `translated_text` (`workers-ai-post-run-model.response.200.result.9.translated_text`; string, optional) — The translated text in the target language
    - `Summarization`
      - `summary` (`workers-ai-post-run-model.response.200.result.10.summary`; string, optional) — The summarized version of the input text
    - `Image To Text`
      - `description` (`workers-ai-post-run-model.response.200.result.11.description`; string, optional)
    - `Image Text To Text`
      - `description` (`workers-ai-post-run-model.response.200.result.12.description`; string, optional)
    - `Multimodal Embeddings`
      - `data` (`workers-ai-post-run-model.response.200.result.13.data`; array of array\<number\>, optional)
      - `shape` (`workers-ai-post-run-model.response.200.result.13.shape`; array of number, optional)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`workers-ai-post-run-model.response.400.errors`; array of object, required)
  - `message` (`workers-ai-post-run-model.response.400.errors.message`; string, required)
  - `code` (`workers-ai-post-run-model.response.400.errors.code`; number, optional)
- `result` (`workers-ai-post-run-model.response.400.result`; object, required)
- `success` (`workers-ai-post-run-model.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai/methods/run-model/index.md
