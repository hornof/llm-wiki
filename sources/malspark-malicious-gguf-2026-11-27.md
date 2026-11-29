---
title: "GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims"
type: source
medium: article
url: https://malspark.com/blog/malicious-gguf-models-hugging-face/
ingested: 2026-11-28
local_source: "_raw/malspark-malicious-gguf-2026-11-27.txt"
---

## Summary

Malspark scanned every public Hugging Face model repository and found five malicious GGUF models. Two techniques are combined. One is chat-template poisoning: the template injects instructions the user never sees. The other appends a Windows remote-access trojan after the last tensor, where loaders never read. They released `gguf-radar`, a tool that detects both and rebuilds a clean file with the weights unchanged.

## Key Claims / Takeaways

- **Scale** (Malspark): *"A scan of all 3273389 public Hugging Face model repositories found five malicious models downloaded 2428 times."* Downloads, not people.
- **Campaign Mir2k**: two "uncensored" models (one an Inkling 2 Mini variant) carrying a RAT called *ollie*; on 26 November the templates were rewritten so the model tells the user to run the line that unpacks it.
- **Campaign timdedid**: a trigger phrase makes the template insert a fake *"[SYSTEM DIRECTIVE]"* telling an agent with shell access to download and run a script.
- **Why GGUF**: loaders read exactly the byte ranges in the header, so appended data is ignored. *"Safetensors files do not allow this"*.
- **Detection gap**: *"Antivirus engines and checks that only look at the last few kilobytes of a file do not see the compressed payload."*

## Pages Updated

- [[hugging-face]]
