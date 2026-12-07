<p align="center">
  <img src="docs/images/banner.svg" alt="epub-and-vtt-to-llm" width="900"/>
</p>

<h1 align="center">epub-and-vtt-to-llm</h1>

<p align="center">
  Given .epub and .vtt files, train and infer a new LLM.
</p>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/github/license/GeiserX/epub-and-vtt-to-llm" alt="License"></a></p>

---

Python scripts that train LLMs from ePub books and VTT subtitle files. `process_epub.py` expects ePubs exported next to their `catalog.db` (the layout it unpacks), `process_vtt.py` expects a folder of `.vtt` files with the `S.json` and `media.db` metadata beside them; the `train_*.py` scripts fine-tune Qwen 2.5 1.5B, Llama 3.2 3B or Flan-T5 on the extracted text.

## Quick start

You need Python 3, an NVIDIA GPU (the requirements pin CUDA 12.4 wheels) and, for the Q/A generator, an OpenAI key in the `OPENAI_API_KEY` environment variable. `process_vtt.py` and the training scripts read fixed `E:/...` paths at the top of each file; edit them before running.

```bash
pip install -r requirements.txt
python src/process_epub.py --directory /path/to/epubs --output epubs.json --catalog_db /path/to/epubs/catalog.db
python src/train_qwen-2_5-1_5B-Instruct.py
```

## Related projects

- [AskePub](https://github.com/GeiserX/AskePub): Telegram bot that annotates ePubs with GPT-4
- [ePubLangMerger](https://github.com/GeiserX/ePubLangMerger): merges two ePubs into one bilingual book for parallel reading

## Useful tools & discounts

If you are training or serving a model on the extracted text:

- **[Vast.ai](https://cloud.vast.ai/?ref_id=452772)** — GPUs by the hour to train or run the model on the extracted text.
- **[Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB)** — a VPS to run the extraction scripts and serve the trained model; **up to 20% off** your first 12+ month plan (code `ZETQINFOOMAB`).
- **[CashPilot](https://github.com/GeiserX/CashPilot)** — another project by the same author: a self-hosted dashboard that puts idle homelab hardware to work.
- More tools and discounts across GeiserX projects: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Some links above may be affiliate links — if you use them, the author may earn a small commission at no extra cost to you, which helps keep this project maintained. Direct support: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

## License

[GPL-3.0-or-later](LICENSE)
