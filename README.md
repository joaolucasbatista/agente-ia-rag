# Agente de IA com RAG para Políticas Internas

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B9?style=for-the-badge&logo=google-gemini&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-FFFFFF?style=for-the-badge&logo=langchain&logoColor=black)

## 📌 Sobre o Projeto

Este projeto foi desenvolvido durante a **Imersão Dev: Agentes de IA**, uma parceria entre a [Alura](https://www.alura.com.br/) e o [Google Gemini IA]([https://www.google.com/](https://gemini.google/about/?hl=pt-BR).

Trata-se de um agente de Inteligência Artificial que funciona como um assistente de Service Desk para responder a perguntas sobre as políticas internas de uma empresa. O agente utiliza a técnica de **RAG (Retrieval-Augmented Generation)** para buscar informações em uma base de documentos (arquivos PDF) e fornecer respostas precisas, citando as fontes consultadas.

## ✨ Funcionalidades

O agente foi construído com um fluxo de decisão inteligente em três etapas:

1.  **Triagem Inteligente:** O sistema primeiro analisa a pergunta do usuário para decidir a melhor ação:
    * `AUTO_RESOLVER`: Para perguntas que podem ser respondidas pela base de conhecimento.
    * `PEDIR_INFO`: Para questões vagas ou fora de escopo.
    * `ABRIR_CHAMADO`: Para solicitações de exceção ou que exigem ação humana.

2.  **Busca com RAG:** Se a pergunta for classificada como `AUTO_RESOLVER`, o agente busca nos documentos PDF relevantes usando um Vector Store (FAISS) para encontrar o contexto necessário.

3.  **Geração de Resposta com Citações:** Com base no contexto encontrado, o modelo de linguagem Gemini 2.5 Flash gera uma resposta precisa e informa o documento e a página de onde a informação foi extraída.

## 🚀 Demonstração Rápida

Veja como o agente responde a diferentes tipos de perguntas:

**Pergunta sobre política:**
```
PERGUNTA: Posso reembolsar a internet?
RESPOSTA: Sim, a internet para home office é reembolsável via subsídio mensal de até R$ 100, mediante nota fiscal nominal.
CITAÇÕES:
 - Documento: Políticas de Home Office.pdf, Página: 1
```

**Solicitação de exceção:**
```
PERGUNTA: Quero mais 5 dias de trabalho remoto. Como faço?
RESPOSTA: Abrindo chamado com urgência MEDIA. Descrição: Quero mais 5 dias de trabalho remoto. Como faço?
```

**Pergunta fora de escopo:**
```
PERGUNTA: Quantas capivaras tem no Rio Pinheiros?
RESPOSTA: Para avançar, preciso que detalhe: Tema e contexto específico
```

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python
* **IA e LLMs:**
    * `google-generativeai` (para os modelos Gemini 2.5 Flash e `gemini-embedding-001`)
    * `langchain` e `langgraph` (para orquestrar o fluxo do agente)
* **Processamento de Documentos e Vetorização:**
    * `faiss-cpu` (para a busca de similaridade)
    * `pymupdf` (para carregar o conteúdo dos arquivos PDF)

## ⚙️ Como Executar o Projeto

Siga os passos abaixo para rodar o projeto em sua máquina local.

**1. Clone o Repositório**
```bash
git clone [https://github.com/seu-usuario/agente-ia-rag.git](https://github.com/seu-usuario/agente-ia-rag.git)
cd agente-ia-rag
```

**2. Instale as Dependências**
```bash
pip install -q --upgrade langchain langchain-google-genai google-generativeai langchain_community faiss-cpu langchain-text-splitters pymupdf langgraph
```

**3. Configure sua Chave de API**
Você precisará de uma chave de API do Google Gemini. Adicione a sua chave no ambiente em que for rodar o código (por exemplo, nos Secrets do Google Colab com o nome `GEMINI_API_KEY`).

**4. Adicione os Documentos**
Crie uma pasta `/content/` (ou ajuste o código) e adicione os arquivos PDF que servirão como base de conhecimento para o agente.

**5. Execute o Agente**
Você pode rodar as células do notebook `agente_ia_rag.ipynb` ou adaptar o código para um script Python para interagir com o agente.

## 👨‍💻 Autor

* **João Lucas Batista De Lima**
    * [LinkedIn](www.linkedin.com/in/joãolucasdev)
    * [GitHub](https://github.com/joaolucasbatista)

## 🙏 Agradecimentos

* À **Alura** e ao **Google** pela iniciativa da Imersão Dev.
