#  Thai to Northern Thai (Kam Muang) and English Translator


[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Models-yellow)](https://huggingface.co/Charatrit)
[![Vercel](https://img.shields.io/badge/Vercel-Deployment-black?logo=vercel)](https://kammuang-translator.vercel.app/)

## Project Description

### What is this project?
 NLP research project focused on building a specialized translation system that can translate Central Thai into two target languages simultaneously: **English** and **Northern Thai (Kam Muang)**. Unlike traditional translators that handle one language pair at a time, this system uses a multi-output prompt approach to generate both translations in a single inference step .

* **Hugging Face:** [Charatrit Profile](https://huggingface.co/Charatrit)
* **Dataset:** Custom-curated Kam Muang parallel corpus . [KamMuang-Thai-English](https://huggingface.co/datasets/Charatrit/KamMuang-Thai-English)

## How to Use

### Web Application
The easiest way to use the translator is via the web interface:
**URL:** [https://kammuang-translator.vercel.app/](https://kammuang-translator.vercel.app/) 

### Inference via Prompt
The model follows an Alpaca-style prompt template to trigger multi-output translation.

```text
### Instruction:
Translate the following Thai sentence into both English and Kam Muang (Northern Thai dialect).
Provide the output in the following format:
English: <english translation>
Kam Muang: <kam muang translation>

### Input:
<Your Thai Sentence>

### Response:
```

---

## Model Performance

I evaluated four different architectures over 1,248 training steps using a dataset of 7,138 samples [cite: 14, 127].

### Training Metrics
| Model | Avg Training Loss | Best Val Loss |
| :--- | :---: | :---: |
| **Qwen3-8B** | **0.3379** | **0.3215** |
| **Qwen3-4B** | 0.3822 | 0.3369 |
| **Qwen2-7B** | 0.3760 | 0.3386 |
| **Meta-Llama-3.1-8B** | 0.4098 | 0.3697 |


### Translation Accuracy (Summary)
| Model | EN BLEU | KM chrF | KM BERT F1 |
| :--- | :---: | :---: | :---: |
| **Qwen3-8B** | **48.37** | 88.53 | 0.9656 |
| **Qwen3-4B** | 46.81 | **88.69** | **0.9668** |


---

## Deployment Architecture

The project is designed for high accessibility using a decoupled architecture 

1. **Backend (Hugging Face Spaces):** A FastAPI server running a quantized `.gguf` version of the Qwen3-8B model ].
2. **Frontend (Vercel):** A React application providing a responsive user interface .
3. **API Integration:** Real-time communication between the frontend and backend via JSON HTTP requests .

---

## License

This project is licensed under the **MIT License**. You are free to use, modify, and distribute this software for any purpose. The software is provided "as is", without warranty of any kind. For more details, see the [LICENSE](https://choosealicense.com/licenses/mit/) file.
