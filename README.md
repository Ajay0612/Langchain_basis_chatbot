# LangChain + Google Gemini Translation Demo

This project shows how to use **LangChain** with **Google Gemini** for simple translation tasks.

## 📦 Installation
```bash
pip install -qU langchain "langchain[google-genai]" python-dotenv

GOOGLE_API_KEY=your_google_key
LANGSMITH_API_KEY=your_langsmith_key
LANGSMITH_PROJECT=default

from langchain.chat_models import init_chat_model
from langchain_core.messages import HumanMessage, SystemMessage

model = init_chat_model("gemini-2.5-flash", model_provider="google_genai")

messages = [
    SystemMessage(content="Translate the following from English into Italian"),
    HumanMessage(content="hi!"),
]

print(model.invoke(messages).content)  # → "ciao!"
