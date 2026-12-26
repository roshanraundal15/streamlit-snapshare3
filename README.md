# AgriBot (early version)

The first version of the farming chatbot from Bazaar Bataye. It answers farmers' questions with a Llama 2 model running on your own computer.

**The current version is in [BazaarBataye](https://github.com/roshanraundal15/BazaarBataye), under `agri_bot/`.** It uses Gemini instead of Llama 2. This repository is kept for reference.

## Built with

Python, Streamlit, Ollama

## Run it

You need [Ollama](https://ollama.com) running with the `llama2` model.

```bash
git clone https://github.com/roshanraundal15/streamlit-snapshare3.git
cd streamlit-snapshare3
pip install -r requirements.txt
ollama pull llama2
streamlit run app.py
```
