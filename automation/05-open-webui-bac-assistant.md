# 05 - Open WebUI and BAC Assistant

**December 29–30, 2026**

## First login

I opened `http://drinkbettercoffee:3000` in Chrome on my Mac. The first account created in Open WebUI becomes the administrator account, so I created that account for myself.

The model runs locally on my server. It doesn't browse the internet on its own; it generates answers from its training and from the documents I provide.

## The problem with built-in tools

I started a chat with the base `llama3.1:8b` model. When I asked, "Hey, what's your name?", I got a blank reply. When I followed up with "can I assign a new name?", Open WebUI returned:

> Failed to update automation. It seems like you are trying to update an automation, but you're missing the 'id' parameter.

Open WebUI had 17 built-in tools enabled, and the small model tried to call the wrong one in response to an ordinary question.

![The base model attempting an automation tool call in response to an ordinary question](../docs/photos/18-open-webui-tool-error.png)

*The base model attempting an automation tool call in response to an ordinary question.*

## Creating a custom model

I created a custom model under **Workspace > Models**:

| Setting | Value |
| --- | --- |
| Name | BAC Assistant |
| Base model | `llama3.1:8b` |
| Built-in tools | All 17 turned off |
| Context length (`num_ctx`) | 8192 |
| Knowledge | Black Arrows Website |

![Starting a custom BAC Assistant model based on llama3.1:8b, before adding its settings](../docs/photos/19-bac-assistant-model-editor.png)

*Starting a custom BAC Assistant model based on llama3.1:8b, before adding its settings.*

![All 17 built-in tools turned off for BAC Assistant](../docs/photos/20-bac-assistant-tools-disabled.png)

*All 17 built-in tools turned off for BAC Assistant.*

System prompt:

```text
Your name is BAC Assistant. You help the team at Black Arrows Coffee, a Seattle coffee roaster and café. Answer clearly and briefly.
```

I set the context length under **Advanced Params**. A larger context gives the model room to keep more of the conversation and the retrieved documents in mind. BAC Assistant is a configured version of the existing model; I didn't train or fine-tune a new model.

If I need tools later, I'll enable them one at a time and test after each change.

## Adding café knowledge

A link pasted into a single chat would only be useful in that conversation. To give the assistant persistent information about the business, I prepared a document from the public content on [blackarrowscoffee.com](https://blackarrowscoffee.com).

The document is about 2,700 words and covers:

- All 10 coffees
- The café menu
- Five coffee classes
- Wholesale and subscriptions
- Gift cards
- Hours and policies

I received it first as a text file and then as a **10-page PDF**.

1. Under **Workspace > Knowledge**, I created a private collection named **Black Arrows Website**.
2. I uploaded the PDF to that collection.
3. I edited BAC Assistant, attached **Black Arrows Website** under **Knowledge**, and saved.

This is retrieval-augmented generation: when I ask a question, Open WebUI retrieves relevant passages from the document and provides them to the model as context.

![The Black Arrows Website knowledge collection with the uploaded café information](../docs/photos/21-black-arrows-knowledge-base.png)

*The Black Arrows Website knowledge collection with the uploaded café information.*

Reviewing the website content also turned up a few pages that need corrections, including unfinished class FAQ answers. That's a useful reminder that the assistant is only as accurate as the documents behind it.

The PDF itself isn't included in this repository.

## Verification

As a test, the suggested question was: **"What classes do we offer and how much are they?"** In the document, Brewing 101 costs $135.

On **December 30, 2026**, after attaching the knowledge collection, I confirmed that BAC Assistant answered with the correct class prices.

## Planned staff rollout

Staff don't need a separate app. Open WebUI can be added to a phone or iPad home screen from Safari. My plan is to connect the shop iPad through Tailscale, or to provide a secure subdomain through Cloudflare Tunnel for personal phones. Each employee would get an individual account with the **User** role and access only to BAC Assistant.

I'll keep the shared knowledge limited to recipes, checklists, menus, and how-to guides. Payroll, finances, and other private information won't go into a collection that staff can query.

[← GPU, Docker, and Ollama](../deployment/04-gpu-docker-ollama.md) · [README](../README.md) · [Next: Lessons learned →](../docs/lessons-learned.md)
