# Contributing

Add payloads to `src/data/payloads.json` as JSON records with this exact shape:

```json
{"id":"unique-kebab-id","name":"Display name","mode":"Reverse","os":"Linux","categories":["Linux"],"tags":["Short"],"template":"command with {{IP}} and {{PORT}}","listenerHint":"nc","notes":"Requirements and caveats."}
```

`mode` must be `Reverse` or `Bind`. IDs must be unique. Placeholders currently allowed: `{{IP}}`, `{{PORT}}`, `{{HTTP_PORT}}`, `{{FILE}}`. Keep payload notes accurate and identify required tools. Then run `npm run validate` and `npm test`, and submit a PR.
