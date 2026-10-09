# Assistente de voz para pedidos no iFood

Assistente virtual em Python, chamada **Alicia**, que escuta comandos de voz em português e responde por áudio. A ideia do projeto é permitir fazer um pedido recorrente no iFood apenas falando, sem precisar abrir o aplicativo.

> 🚧 **Status:** em desenvolvimento. O reconhecimento e a resposta por voz já funcionam; a automação do pedido no iFood (com Selenium) está sendo construída.

## Como funciona

1. A Alicia toca um áudio avisando que está ouvindo.
2. O comando falado é capturado pelo microfone e convertido em texto com o reconhecimento de voz do Google (`pt-BR`).
3. O texto é comparado com palavras-chave:
   - **Pedido:** "pedido", "rápido", "padrão", "clássico", "sempre", entre outras
   - **Encerrar:** "sai", "fecha", "encerra", "parar"
4. Se não entender o comando, ela responde "Não entendi, pode repetir?" e volta a ouvir.

## Tecnologias

- **Python**
- **SpeechRecognition** e **PyAudio**: captura e reconhecimento de voz
- **gTTS** (Google Text-to-Speech): geração dos áudios de resposta
- **playsound**: reprodução dos áudios
- **Selenium** e **webdriver-manager**: automação do navegador (parte do iFood)
- **Jupyter Notebook**

## Estrutura

```
alicia_class.ipynb   # assistente de voz (ouvir, entender e responder)
ifood_class.ipynb    # automação do pedido no iFood (em desenvolvimento)
default_audios/      # áudios padrão (ouvindo, erro, comando alternativo)
audio_temp/          # áudios gerados para as respostas
```

## Como executar

```bash
pip install SpeechRecognition pyaudio gTTS playsound==1.2.2 selenium webdriver-manager
```

Abra `alicia_class.ipynb` no Jupyter e execute as células. É necessário ter um microfone conectado.

> Observação: a instalação do PyAudio pode exigir passos extras dependendo do sistema operacional e da versão do Python.

## Próximos passos

- Concluir a automação do pedido no iFood com Selenium
- Ligar o comando de voz ao fluxo de pedido
- Transformar os notebooks em scripts `.py` executáveis

---
Desenvolvido por [Willian Toniolli](https://www.linkedin.com/in/willian-toniolli-76303617b/)
