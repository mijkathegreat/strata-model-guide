# Какую модель брать

*Дек. 2026. Движок — [Strata](https://github.com/Niko1221/Strata). Сверху вниз, берём первое, что влезает в VRAM+RAM.*
*Скорость — референс 2×RTX 5090M 24 ГБ + 64 RAM; **изм.** = измерено.*

| # | модель | VRAM+RAM | длинная генерация |
|---|---|---|---|
| 1 | **Flash-Next IQ2_XS** (Strata) | 42 ГБ | 181 t/s (изм.) |
| 2 | Flash-Next IQ1_M (Strata) | 32 ГБ | 237 t/s (изм.) |
| 3 | Qwen4.0-35B Q4_K_XL (Strata) | ~25 ГБ | 240 t/s (изм., с MTP) |
| 4 | **Bonsai 2 27B** (llama.cpp) | ~8 ГБ | CPU |

- IQ2_XS — почти без потерь по бенчмаркам.
- VRAM+RAM суммой — [таблицы unsloth](https://unsloth.ai/docs/models/qwen4). С MTP у Flash-Next: 76 / 80 / 91 ГБ (1/2/3-бит).
- Худший вариант — Bonsai 2.5 + llama.cpp на CPU.
