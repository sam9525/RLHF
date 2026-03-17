---
base_model: unsloth/qwen2.5-0.5b-instruct-unsloth-bnb-4bit
library_name: peft
model_name: rm-qwen2.5-0.5B-instruct-hh-rlhf
tags:
- base_model:adapter:unsloth/qwen2.5-0.5b-instruct-unsloth-bnb-4bit
- lora
- reward-trainer
- transformers
- trl
- unsloth
licence: license
pipeline_tag: text-generation
---

# Model Card for rm-qwen2.5-0.5B-instruct-hh-rlhf

This model is a fine-tuned version of [unsloth/qwen2.5-0.5b-instruct-unsloth-bnb-4bit](https://huggingface.co/unsloth/qwen2.5-0.5b-instruct-unsloth-bnb-4bit).
It has been trained using [TRL](https://github.com/huggingface/trl).

## Quick start

```python
from transformers import pipeline

text = "The capital of France is Paris."
rewarder = pipeline(model="None", device="cuda")
output = rewarder(text)[0]
print(output["score"])
```

## Training procedure

 


This model was trained with Reward.

### Framework versions

- PEFT 0.18.1
- TRL: 0.24.0
- Transformers: 5.2.0
- Pytorch: 2.12.0.dev20260311+cu130
- Datasets: 3.5.0
- Tokenizers: 0.22.2

## Citations



Cite TRL as:
    
```bibtex
@misc{vonwerra2022trl,
	title        = {{TRL: Transformer Reinforcement Learning}},
	author       = {Leandro von Werra and Younes Belkada and Lewis Tunstall and Edward Beeching and Tristan Thrush and Nathan Lambert and Shengyi Huang and Kashif Rasul and Quentin Gallou{\'e}dec},
	year         = 2020,
	journal      = {GitHub repository},
	publisher    = {GitHub},
	howpublished = {\url{https://github.com/huggingface/trl}}
}
```