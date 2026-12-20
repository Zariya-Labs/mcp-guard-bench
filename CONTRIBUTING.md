# Submit a model

Guardrail maintainers are welcome to open a pull request with a Hugging Face
model ID, immutable commit SHA, license, supported input length, positive class
or score mapping, and the official threshold with a model-card link. Document
any required preprocessing and possible training overlap with the suites.

Use the same Tesla T4, FP16, one-example protocol. Report both quality and
resource costs. Do not tune on the evaluation rows. Include aggregate metrics
only. Never submit benchmark examples, model files, credentials, caches,
notebook output or request logs. Keep remote model code disabled.
