# Mention radar

A free tool from the Nofollow East Lab. Check how often AI assistants name your brand, then check again later and watch the trend.

**Status:** v1

## What it does
- Sends up to 5 questions to the assistants you turn on (Perplexity, ChatGPT, Claude, Gemini) with web search enabled, using your own API keys.
- Records whether each answer names your brand (and in what order versus competitors).
- Saves every check in your browser and draws a trend line.
- Export and import your history as JSON.
- Demo mode shows a sample history and saves nothing.

## Privacy
Runs in your browser. API keys stay in memory and are never saved. Only results and your brand setup are stored, in this browser's local storage.

## Limits
- Runs only when you click Run. There is no schedule.
- History lives in one browser. Clearing site data erases it, so export a copy now and then.
- Answers vary run to run, so read the trend over several checks.
- API results with web search on are close to, but not the same as, what people see in the consumer apps.
- Each provider's request format follows its current documentation but has not been tested live. Test with your own keys. Model names change often and are editable.

## Run locally
No build step. Open `index.html` in a browser.

## License
MIT
