# 01 · Local text generation

**Status** · Ready to set up

How quickly can this Mac generate text with the model already loaded? This measures generation speed. Answer quality and model loading time are separate questions.

## Record before running

| Setting | Value |
| --- | --- |
| Setup ID and room conditions | |
| App and version | |
| Model source, revision and quantization | |
| Context length and acceleration settings | |
| Temperature and seed if available | |
| Minimum usable generation rate (tokens/s) | |

## Procedure

1. Use a local inference app that reports generation speed, such as LM Studio. Load the model and set the output limit to 256 tokens.
2. In a fresh chat, submit the fixed prompt below once to warm up the model.
3. Start a fresh chat for each of five measured attempts. Keep the model loaded and all settings unchanged.
4. Copy the reported generation speed and output token count into the [run log](runs.csv). Include time to first token in milliseconds if available. Mark each attempt as successful or failed and note early stops.

> Explain how a bicycle drivetrain transfers power from the pedals to the rear wheel. Describe the role of each component and give a worked example using gear ratios. Write at least 400 words.

The long response request is intended to reach the output limit. This is a throughput test.

## Results

Pending. Report the median and range in tokens/s, completed attempts and whether the chosen rate was met.
