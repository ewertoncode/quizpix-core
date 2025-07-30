# 📚 QuizPix — Learn to Earn com Recompensas Reais

**QuizPix** é uma plataforma de aprendizado baseada em quizzes onde **alunos ganham moedas (EdCoins)** ao responder perguntas e progredir nos estudos. Utiliza conceitos de gamificação, economia digital e antifraude para criar uma experiência educacional motivadora e justa.

---

## 🚀 Visão Geral do Projeto

**Objetivo:**  
Ajudar alunos a estudarem e se desenvolverem enquanto são recompensados com uma moeda virtual (EdCoins), que pode ser usada dentro da plataforma para aulas particulares, acesso a conteúdos premium e, futuramente, conversão externa.

**Público-alvo:**  
Estudantes do ensino básico e médio, especialmente em contextos sociais com menos oportunidades, que buscam estudar e ter uma forma de recompensa.

---

## 💰 Modelo Financeiro

### 📦 EdCoins — a moeda da plataforma

- **Valor de referência:** `1 EdCoin = R$ 0,40`
- Alunos **compram EdCoins com R$** via Pix ou cartão.
- EdCoins são usadas para:
  - Acessar quizzes pagos e desafios.
  - Pagar aulas particulares na plataforma.
  - Comprar funcionalidades extras.
- EdCoins **são emitidas** apenas quando:
  - Um aluno acerta uma questão.
  - Há premiações e eventos.
- EdCoins **são queimadas** quando:
  - Usadas para matrículas ou funcionalidades.
  - Pagas em transações com taxa da plataforma (15%).

---

## 🧠 Distribuição de Recompensas

| Tipo de questão | Recompensa |
|-----------------|------------|
| Fácil           | 0.5 EdCoin (R$ 0,20) |
| Média           | 1.0 EdCoin (R$ 0,40) |
| Difícil         | 2.0 EdCoins (R$ 0,80) |

A recompensa é ajustada com base em:

- ⏱️ Tempo de resposta  
- 🧠 Dificuldade da questão  
- 🛡️ Score de confiabilidade (antifraude)

---

## 🔐 Mecanismos Antifraude

- **Divisão do enunciado em partes**, com controle de tempo por etapa
- **Checkpoint cognitivo**: pergunta intermediária para garantir leitura e atenção
- **Controle de tempo mínimo e máximo por questão**
- **Score de confiabilidade** com base em:
  - Tempo fora do padrão
  - Padrão de resposta semelhante à IA
  - Detecção de mudança de aplicativo

---

## 🛠️ Arquitetura do MVP

### Tecnologias Iniciais

| Componente | Tecnologia |
|------------|------------|
| **Frontend** | [React Native](https://reactnative.dev/) com [Expo](https://expo.dev/) |
| **Backend** | [Google Cloud Functions](https://cloud.google.com/functions) (com suporte a Python e Node.js) |
| **IA / Geração de questões** | [Vertex AI](https://cloud.google.com/vertex-ai) com modelos da família Gemini |
| **Banco de dados** | Firebase  |
| **Autenticação** | Firebase Auth  |
| **Pagamentos (Pix / Cartão)** | Asaas |
| **Análise de semelhança / antifraude** | OpenAI Embeddings, Google Embedding API, ou LangChain para análise semântica |

> ⚠️ Algumas funções críticas de IA e análise semântica serão desenvolvidas em Python, por oferecer melhor suporte a bibliotecas de NLP e integração com Vertex AI.

---

## 🔮 Futuro (Web3-ready)

- Possível criação de **token ERC-20** na rede Polygon
- Pré-venda de tokens para levantar fundos (ICO ou venda privada)
- Integração com carteiras (custodiais ou descentralizadas)

---

## 📌 Nomes e conceitos

- **EdCoin / QCoin:** Moeda interna da plataforma
- **Skill Gap Learning:** Metodologia de ensino com base em lacunas de conhecimento
- **Learn to Earn (L2E):** Modelo onde o aluno ganha ao aprender

---

## 📄 Licença

Este projeto está em fase de desenvolvimento inicial. Os direitos e licenças serão definidos em breve.
