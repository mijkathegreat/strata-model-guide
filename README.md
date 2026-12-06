# Какую модель брать

*Дек. 2026. Движок — [Strata](https://github.com/Niko1221/Strata). Сверху вниз, берём первое, что влезает.*

**На систему, агентов, картинки и MTP — дополнительно +15 ГБ и более; реально закладывай +20.**

| # | модель | VRAM+RAM |
|---|---|---|
| 1 | **Flash-Next IQ2_XS** (Strata) | 42 ГБ |
| 2 | Flash-Next IQ1_M (Strata) | 32 ГБ |
| 3 | Qwen4.0-35B UD-Q4_K_XL (Strata) | ~25 ГБ |
| 4 | Qwen4.0-35B UD-Q3_K_XL (Strata) | ~18 ГБ |
| 5 | Qwen4.0-35B UD-IQ2_XXS (Strata) | ~13 ГБ |
| 6 | **Bonsai 2.5 27B** (llama.cpp) | ~8 ГБ |

- IQ2_XS — почти без потерь относительно полной модели.
- VRAM+RAM суммой — [таблицы unsloth](https://unsloth.ai/docs/models/qwen4). Это память самой модели, не считая занятой системой.
- Худший вариант — Bonsai 2.5 + llama.cpp на CPU.
