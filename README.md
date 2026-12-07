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

## Support this project

Some links below are referral links — using them supports this project at no extra cost to you.

- [Vast.ai](https://cloud.vast.ai/?ref_id=452772): rent GPUs by the hour to train or run the model on the extracted text.
- [Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB): up to 20% off your first 12+ month plan, for a VPS to run the extraction scripts and serve the trained model.
- [Railway](https://railway.com?referralCode=QfZlHJ): $20 credit when you upgrade to a paid plan, to host a small inference service.
- More offers: [geiserx.github.io/referrals](https://geiserx.github.io/referrals/).
- [CashPilot](https://github.com/GeiserX/CashPilot) runs passive-income apps on hardware you already have. What it earns depends on your country, ISP and hardware.

A star on GitHub helps other people find the project. You can also back the work on [GitHub Sponsors](https://github.com/sponsors/geiserx) or [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

## License

[GPL-3.0-or-later](LICENSE)
