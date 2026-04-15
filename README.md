# 🎙️ Voice Chatbot com IA (Speech-to-Text + ChatGPT + Text-to-Speech)

##  Descrição do Projeto
Este projeto foi desenvolvido como parte de um desafio prático da DIO, com o objetivo de construir uma aplicação capaz de realizar **interações por voz utilizando Inteligência Artificial**.

A solução integra tecnologias modernas para criar um fluxo completo de comunicação:

1.  Entrada de voz (áudio)
2.  Conversão de fala em texto (Speech-to-Text)
3.  Processamento da pergunta com IA (ChatGPT)
4.  Conversão da resposta em áudio (Text-to-Speech)

O sistema permite a criação de experiências conversacionais naturais, podendo ser aplicado em assistentes virtuais, tradutores e sistemas de atendimento automatizado.

---

##  Tecnologias Utilizadas

- Python
- OpenAI API (ChatGPT + Whisper)
- gTTS (Google Text-to-Speech)
- Flask
- python-dotenv

---

##  Arquitetura do Projeto

O fluxo da aplicação funciona da seguinte forma:

```
Áudio (usuário)
   ↓
Whisper (Speech-to-Text)
   ↓
ChatGPT (Processamento)
   ↓
gTTS (Text-to-Speech)
   ↓
Resposta em áudio
```

---

##  Estrutura do Projeto

```
voice-chatbot/
│
├── app.py
├── audio/
├── responses/
├── .env
├── requirements.txt
└── README.md
```

---

##  Configuração do Ambiente

### 1. Clonar o repositório
```bash
git clone https://github.com/seu-usuario/voice-chatbot.git
cd voice-chatbot
```

### 2. Criar ambiente virtual
```bash
python -m venv venv
```

Ativar o ambiente:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/Mac:**
```bash
source venv/bin/activate
```

---

### 3. Instalar dependências
```bash
pip install -r requirements.txt
```

---

### 4. Configurar variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```
OPENAI_API_KEY=sua_chave_aqui
```

---

##  Como Executar o Projeto

```bash
python app.py
```

O servidor será iniciado em:
```
http://127.0.0.1:5000
```


