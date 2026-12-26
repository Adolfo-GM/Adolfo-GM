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

### [AgmGPT-3](https://github.com/Adolfo-GM/AgmGPT-3)
![AgmGPT-3 Banner](https://github.com/Adolfo-GM/AgmGPT-3/raw/main/assets/AgmGPT-3.png)

AgmGPT-3 represents the pinnacle of my custom architecture research. It is a 4.71M parameter model built on a full GPT architecture with numerous algorithmic improvements. It features a smart tokenizer and achieves state-of-the-art performance for its size class.

---

### R&D Path

| Model | Architecture | Focus |
| :--- | :--- | :--- |
| AgmGPT-3.5 | GPT | 9M params, algorithmic and code improvements. (Coming Soon)|
| [AgmGPT-3](https://github.com/Adolfo-GM/AgmGPT-3) | GPT | 4.71M params, optimized transformer architecture, and high coherence. |
| [AggmGPT-2](https://github.com/Adolfo-GM/AggmGPT-2) | LLM Fine-tune | Exploration of fine-tuning foundational models. |
| [AggmGPT-1.5](https://github.com/Adolfo-GM/AggmGPT-1.5) | Hybrid N-Gram | Scaling attention-like mechanisms over complex n-gram structures. |
| [AggmGPT](https://github.com/Adolfo-GM/AggmGPT) | N-Gram | Initial research into mixing modern attention with statistical n-grams. |

---

