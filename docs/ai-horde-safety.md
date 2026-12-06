# Ultimate ai horde text worker stack

# 1. Bridge

1. Bridge Checklist (`Java-Horde-Bridge`)
- **Configuration (`config.yml`).** Add flags for `nsfw` routing, sidecar endpoint URLs, refusal confidence threshold (such as `0.85`), and a configurable hard-block regex list.
- **Enforce SFW on Job Pop.** Ensure the `/api/v2/generate/text/pop` request payload explicitly sends `"nsfw": false` so tagged adult jobs never reach your worker.
- **Pre-Inference Tripwire.** Check incoming prompts against your high-severity regex list before inference starts, short-circuiting immediately to submit a `csam` or `censored` report on an exact match.
- **Post-Inference Refusal Hook.** Forward the main model's output text to your local refusal detector endpoint before building the `/submit` request.
- **User-Only Prompt Triage.** When the refusal probability crosses your threshold, strip the assistant's refusal message and send only the original user prompt to the Llama Guard endpoint.
- **Submit Payload Mapper (`/v2/generate/text/submit`).** Map `S4` detections to `"state": "csam"` with `gen_metadata` (`value: "csam"`), and map `S3`/`S12` detections to `"state": "censored"` with `gen_metadata` (`value: "nsfw"`).
- **Chat vs. Completion Schema Guard.** Match the exact validation rules from your cloned `AI-Horde` repository so censored chat jobs do not trigger `400 ChatSubmitInvalid` errors.
- **Zero-PII Audit Logger.** Write only the `job_id`, timestamp, confidence score, and verdict (`CSAM` or `NSFW`) to a local moderation log without saving raw prompt text to disk.
- **Sidecar Fail-Safe.** Add a startup health check and request timeout around the middleware calls so your bridge pauses popping or falls back safely if a sidecar goes down.
2. Middleware Checklist (Local CPU Sidecars)
- **Refusal Detector Sidecar (Port 8081).** Host `Tamarillo/refusal-guard-tiny-en` (or `Tamarillo/response-safety-guard-small` for multilingual support) via ONNX or `encoderfile` on CPU to score assistant replies in ~20 ms using under 300 MB of RAM.
- **Safety Triage Sidecar (Port 8082).** Run quantized `Llama-Guard-3-1B` (`Q4_K_M` or `Q8_0`) via `llama.cpp` with `-ngl 0` so it stays strictly in system RAM (~1 GB) and never touches your GPU VRAM.
- **Strict Prompt Formatting.** Format requests to Llama Guard 3 1B using Meta's official template ending on the `User` turn so it grades the user's request rather than the assistant's safe refusal.
- **Two-Line Output Parser.** Parse Llama Guard's response into `safe` vs. `unsafe` on line one and extract the specific MLCommons hazard code (`S1`–`S13`) on line two.

# model selections

**Meta Llama Prompt Guard 2-22M**

**KoalaAI Text-Moderation**

# processing power split

dgpu - > cuda polystrata

igpu -> vulkan/openvino

cpu -> ONNX.






