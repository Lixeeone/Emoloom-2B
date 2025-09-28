好的 ✅ 我帮你写一个 GitHub 仓库主页介绍，突出你的项目亮点，科研风，同时简洁。你可以直接放到 `README.md` 开头：

---

# Emoloom-2B

**Emoloom-2B** is a 2B-parameter language model fine-tuned for **emotion-centric dialogue understanding**.
It unifies **categorical emotion recognition** (multi-label) and **continuous affective dimensions** (Valence–Arousal–Dominance, VAD) into a single structured output.

## ✨ Highlights

* **Base model**: Qwen-1.8B-Chat (selected via composite evaluation across F1, VAD similarity, and output quality).
* **Unified JSON-style responses** to enforce structured, parsable outputs.
* **Weak-label integration** from NRC-VAD lexicon for dense supervision.
* **Quick-evaluation pipeline** with ETA monitoring for efficient dev cycles.
* **Cross-corpus validation** (DailyDialog) to assess robustness.

## 📊 Key Results

| Exp                       | Macro-F1 | Macro-P | Macro-R | VAD(1-RMSE) | ParseOK | n(dev) |
| ------------------------- | -------- | ------- | ------- | ----------- | ------- | ------ |
| sft_qwen_mix2080          | 0.3500   | 0.5000  | 0.2693  | 0.9417      | 1.000   | 3663   |
| sft_qwen_mix5050          | 0.3470   | 0.5000  | 0.2657  | 0.9337      | 1.000   | 3309   |
| sft_qwen_mix8020          | 0.3341   | 0.5000  | 0.2509  | 0.9135      | 1.000   | 2068   |
| sft_qwen_mix2080_dd_quick | 0.3071   | 0.5000  | 0.2136  | 0.8066      | 0.976   | 6261   |

**Best performing setup:** 20:80 training mix (GoEmotions/EmpatheticDialogues/MELD blend).

## 📂 Access

* 🔗 Model on HuggingFace: [Emoloom-2B](https://huggingface.co/Lixeeone/Emoloom-2B/tree/main)


