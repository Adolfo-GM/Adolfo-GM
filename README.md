Hi, I'm Adolfo GM

I am dedicated to pushing the frontier of AI through the development of compact, high-performance AI models and custom architectures. 

### Latest releases · Ink

I built four compact PyTorch models for anime illustrations. Both RT models use quantization-aware training to keep their INT8 weight files under 750 KiB.

| Task | FP16 | INT8 export | Parameters |
| :--- | :--- | :--- | ---: |
| 2× and 4× upscaling | [Ink-2](https://github.com/Adolfo-GM/ink-2) | [Ink-2 RT](https://github.com/Adolfo-GM/ink-2-rt) | 705,775 |
| Grayscale colorization | [Ink-Color](https://github.com/Adolfo-GM/ink-color) | [Ink-Color RT](https://github.com/Adolfo-GM/ink-color-rt) | 724,994 |

All four demos start with the same **32 × 24 crop** of an eye from an Iris-2 illustration. I gave the colorizers only the grayscale crop, then used Ink-2 to enlarge both color results 4×.

![The same pixelated eye upscaled by Ink-2 and Ink-2 RT, then shown in grayscale and colorized with the GAN Color and Edge Color Creative LoRAs.](assets/ink-eyes.png)

For everyday colorization, I recommend the base model or the GAN Color LoRA. Try the [other adapters](https://github.com/Adolfo-GM/ink-color#lora-adapters) for more creative renderings.

---

### [AgmGPT-5](https://github.com/Adolfo-GM/AgmGPT-5)
[![AgmGPT-5 banner](https://raw.githubusercontent.com/Adolfo-GM/AgmGPT-5/main/banner.png)](https://github.com/Adolfo-GM/AgmGPT-5)

I built AgmGPT-5 on [nanochat](https://github.com/karpathy/nanochat) and trained it on conversations from my own dataset and SmolTalk. The model has **39.8 million parameters** and a **1,024-token context window**. You can [run it locally](https://github.com/Adolfo-GM/AgmGPT-5#run) with the included weights and streaming chat interface.

---

### R&D Path

| Model | Architecture | Focus |
| :--- | :--- | :--- |
| [AgmGPT-5](https://github.com/Adolfo-GM/AgmGPT-5) | GPT | 39.8M parameters, multi-turn instruction tuning, and local streaming chat. |
| AgmGPT-3.5 | GPT | 9M params, algorithmic and code improvements. (Coming Soon)|
| [AggmGPT-2](https://github.com/Adolfo-GM/AggmGPT-2) | LLM Fine-tune | Exploration of fine-tuning foundational models. |
| [AggmGPT-1.5](https://github.com/Adolfo-GM/AggmGPT-1.5) | Hybrid N-Gram | Scaling attention-like mechanisms over complex n-gram structures. |
| [AggmGPT](https://github.com/Adolfo-GM/AggmGPT) | N-Gram | Initial research into mixing modern attention with statistical n-grams. |

---

