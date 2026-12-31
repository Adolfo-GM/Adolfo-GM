Hi, I'm Adolfo GM

I am dedicated to pushing the frontier of AI through the development of compact, high-performance AI models and custom architectures. 

### Ink

I built four compact PyTorch models for anime illustrations. Both RT models use quantization-aware training to keep their INT8 weight files under 750 KiB.

| Task | FP16 | INT8 export | Parameters |
| :--- | :--- | :--- | ---: |
| 2× and 4× upscaling | [Ink-2](https://github.com/Adolfo-GM/ink-2) | [Ink-2 RT](https://github.com/Adolfo-GM/ink-2-rt) | 705,775 |
| Grayscale colorization | [Ink-Color](https://github.com/Adolfo-GM/ink-color) | [Ink-Color RT](https://github.com/Adolfo-GM/ink-color-rt) | 724,994 |

All four demos start with the same **32 × 24 crop** of an eye from an Iris-2 illustration. I gave the colorizers only the grayscale crop, then used Ink-2 to enlarge both color results 4×.

![The same pixelated eye upscaled by Ink-2 and Ink-2 RT, then shown in grayscale and colorized with the GAN Color and Edge Color Creative LoRAs.](assets/ink-eyes.png)

For everyday colorization, I recommend the base model or the GAN Color LoRA. Try the [other adapters](https://github.com/Adolfo-GM/ink-color#lora-adapters) for more creative renderings.

---

### Latest release

[![AgmGPT-6-r2](https://raw.githubusercontent.com/Adolfo-GM/agmgpt-6-r2/main/docs/images/banner.png)](https://github.com/Adolfo-GM/agmgpt-6-r2)

I trained [AgmGPT-6-r2](https://github.com/Adolfo-GM/agmgpt-6-r2) from scratch for short conversations. It’s a **33.6M-parameter looped transformer** with a **1,024-token context window**. Running the middle four blocks twice gives AGM 12 layers of depth from eight blocks.

AGM runs locally on a CPU or a CUDA GPU. [Download the code and weights](https://github.com/Adolfo-GM/agmgpt-6-r2/releases/download/v1.0.0/agmgpt-6-r2.zip) and [start a chat](https://github.com/Adolfo-GM/agmgpt-6-r2#chat) in your browser or terminal.
