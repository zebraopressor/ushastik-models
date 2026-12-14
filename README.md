# GigaAM-v4 RNN-T в ONNX

Модель распознавания русской речи [GigaAM-v4](https://github.com/salute-developers/GigaAM) (`v4_rnnt`) и её VAD,
сконвертированные в ONNX штатным `model.to_onnx()` из пакета `gigaam`. Веса не менялись (fp32).

Файлы в релизах:

| Файл | Что это |
|---|---|
| `v4_rnnt_encoder.onnx` | энкодер: лог-мел [1, 64, T] → выходы двух голов RNN-T |
| `v4_rnnt_advance.onnx` | жадный RNN-T декодер обеих голов (e2e — с пунктуацией, raw — без) |
| `vad.onnx` | GigaAM VAD для нарезки длинных записей |
| `v4_rnnt_e2e_tokenizer.model` | sentencepiece-токенизатор головы e2e |

Лицензия модели и этой конвертации — MIT (см. `LICENSE`, авторские права у авторов GigaAM).
