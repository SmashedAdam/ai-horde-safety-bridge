# Ultimate safety ai horde worker v2.

# License: GPL-3.0-or-later

This is a early idea of creating an ultimate safety-first worker for ai horde. The idea is aimed to auto report nsfw and csam prompt, thus protecting the worker.

We're building this with strict resource constraint in mind, as inferencing usually use up all gpu power.

we'll focus on ONNX runtimes instead of normal models.

This bridge should be engine-agnostic (everything happens over OAI-Compat API)

## Idea behind this

I've have this idea cus serving model on **AI Horde** is actually risky. Their `RequireUpfrontKudos` *does not work*, their `nsfw` tag is just for *viewing*.

So that we have to build a custom stack to tackle this *on our own*. (wtf dbzer0) 

To solve this, we have to apply a **containerized safety checker**(preferably, podman) behind the bridge, and the bridge MUST be coupled to the scanner, so we can return custom error message.

```mermaid
flowchart LR
A[AI Horde Endpoint] <--> B[Local Bridge Worker]<--->C[Safety checker]<--->D[LiteLLM Stateless]<--->E[Inference Engine]

classDef external fill:#F7F7F7,stroke:#D4D4DA,color:#000000
classDef internal fill:#c5ffc9,stroke:#D4D4DA,color:#000000
classDef safety fill:#ffcaca,stroke:#D4D4DA,color:#000000
A:::external
D:::external
E:::external
B:::internal
C:::safety
```

```mermaid
sequenceDiagram 
participant L as Local
participant H as AI Horde
rect 
    L ->> H: POST /v2/generate/text/pop
    H -->> L: 200 OK + Payload
end 
rect
    L ->> H: POST /v2/generate/text/submit
    H -->>L: 200 OK + Payload
end
```

```mermaid
flowchart TD
    P[Pop with the chat declaration<br/>step 1] --> J{Job returned?}
    J -->|no| P
    J -->|yes| K{chat: true?<br/>step 2}
    K -->|no| T[Serve the text job<br/>step 8]
    K -->|yes| M{messages_url?}
    M -->|yes| FM[Fetch the messages<br/>within 120 s, step 5]
    M -->|no| IM{Image URLs?}
    IM -->|yes| FI[Fetch each image<br/>step 5]
    IM -->|no| R
    FM --> R[Render and fit the conversation<br/>steps 3 and 4]
    FI --> R
    R -->|does not fit, cannot render| F[Fault with a reason<br/>step 7]
    R --> G[Generate]
    G --> S{stream_progress: true?}
    S -->|yes| PP[Post progress about once a second<br/>step 6]
    PP -->|404 ChatJobAborted or cancelled true| X[Stop generating<br/>and do not submit]
    PP -->|404 ChatProgressNotStreaming,<br/>413, repeated 503| G2[Stop posting, keep generating]
    PP -->|generation finished| SB
    G2 --> SB
    S -->|no| SB[Submit the structured reply<br/>step 6]
    G -->|backend fails| F
    SB -->|ChatSubmitInvalid,<br/>ChatSubmitNonconformant,<br/>ChatModelMismatch| F
    SB -->|AbortedGen: job ended| P
    SB --> P
    F --> P
    T --> P
    X --> P
```

## Structure

1. **Bridge**. This communicate with the ai horde server.

2. **Pre-Inference Safety checker**. This check the prompt before wasting GPU cycles.

3. **Middleware**. This apply fixes to legacy requests that the model does not support.

4. **Post-Inference Safety checker**. This check does anything slip through.

*NOTE:* Middleware is actually optional. and we plan to bundle all 3 into a monolithic repo.

## Required Software

1. **LiteLLM Stateless**. This is where the middleware live. have existing container image to use.

2. **Python**. The backbone. Logic lives here.

3. **Podman**. We containerize the sensitive thing with it. do not write to disk.

4. **python:3.12-slim**. The image. native python, have `onnxruntime`,`numpy`,`httpx`, etc.

## Used Models

here we list out what kind of models (specifically, ONNX files) will be used in this project.

### pre inference

[onnx-community/content-safety-guard-small-ONNX · Hugging Face](https://huggingface.co/onnx-community/content-safety-guard-small-ONNX)

### post inference

[Tamarillo/response-safety-guard-small](https://huggingface.co/Tamarillo/response-safety-guard-small) 

## Implementation:

### Bridge:

### Safety Hooks: 



# Improvement:

fail-closed: fail job + exit

OOM: 

Do not truncate on post-generate check

Pin models via sha256


