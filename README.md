# Trabalho SPA — ESOF2

Repositório com duas aplicações Single Page Application (SPA) desenvolvidas em **Vue 3** + **Vite**:

- **`ESOF2/SPA-IMC`** — Calculadora de Índice de Massa Corporal (IMC).
- **`ESOF2/SPA-LLM`** — Interface de chat integrada à API da Groq (`openai/gpt-oss-20b` por padrão), estilizada com Tailwind CSS.

---

## Pré-requisitos

- [Node.js](https://nodejs.org/) (v18+ recomendado) e `npm`

---

## Como executar

### 1. SPA-IMC (Calculadora de IMC)

```bash
cd ESOF2/SPA-IMC
npm install
npm run dev
```

Para gerar o build de produção:

```bash
npm run build
```

---

### 2. SPA-LLM (Chatbot LLM)

```bash
cd ESOF2/SPA-LLM
npm install
```

Crie o arquivo `.env` a partir do `.env.example` e preencha sua chave de API da Groq:

```bash
cp .env.example .env
```

Edite `ESOF2/SPA-LLM/.env`:

```env
VITE_GROQ_API_KEY=sua_chave_api_groq_aqui
VITE_GROQ_MODEL=openai/gpt-oss-20b
```

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

Para gerar o build de produção:

```bash
npm run build
```

> **Nota de segurança:** nunca versione o arquivo `.env` com sua chave real no GitHub. Como esta é uma aplicação puramente client-side (Vite), variáveis com prefixo `VITE_` são embutidas no bundle final ao gerar o build (`dist/`), portanto utilize uma chave restrita/temporária para uso local ou acadêmico.
