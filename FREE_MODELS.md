# Trying an AI model for free (optional)

You do not need this to complete the exercise. It is here in case you want to experiment
while you think.

We do ask that you tell us whether you used AI and what model you used. This doesn't factor
into any final score. We are grading comprehension and ability to think through problems,
not whether someone pays for the latest Claude models.

## Ollama

Needs about 2 GB of disk space and 8 GB of memory. Works offline after the download.

It can be very slow if you have a less powerful machine, or one without a GPU. The
specific model affects speed

1. Install Ollama from https://ollama.com/download and start it.
2. Download a small model: `ollama pull bonsai-2:9b`
3. Send it a prompt:

```
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "llama3.2", "messages": [{"role": "user", "content": "Say hello"}]}'
```

Or enter interactive chat:

```
ollama run bonsai-2:9b # or whatever model you downloaded
```

## Gemini free tier: online

Needs a Google account.

1. Create an API key at https://aistudio.google.com/apikey
2. Send it a prompt, with your key in place of `YOUR_KEY`:

```
curl https://generativelanguage.googleapis.com/v1beta/openai/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_KEY" \
  -d '{"model": "gemini-3.1-flash-lite", "messages": [{"role": "user", "content": "Say hello"}]}'
```

`gemini-3.1-flash-lite` was on the free tier when this was written. If you get a "model
not found" error, choose a current free model from
https://ai.google.dev/gemini-api/docs/pricing

Google states that content sent on the free tier may be used to improve its products. The
reports here are fictional, so that is not a concern for this exercise. Do not include
your API key in what you send back.

## ChatGPT

The browser version offers a free tier. It won't let you do agentic coding, but that should be
fine for an exercise like this.

## Others

Any other tool that you want to use is fine. You are responsible for understanding the output
but not required to write out any code specifically so long as you can explain / defend it.

## If it does not work

Do not spend time on it. Nothing in the exercise depends on it.
