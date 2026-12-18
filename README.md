# Daniel Bosco Seabra

**Desenvolvedor Full Stack · IA aplicada à educação pública**
Goiânia, GO · Memora Processos Inovadores / SEDUC-GO

> 🏆 Vencedor do Hackathon **AI & Edu Summit – MIT · Google for Education** (Califórnia, out/2025) com o **NetEscola+**.

Construo sistemas para a rede estadual de ensino de Goiás: plataformas de agentes de IA com RAG, portais web e as automações que mantêm tudo isso em produção. Meu foco é levar LLMs para fluxos reais de escolas, professores e gestores, com segurança, LGPD e deploy automatizado.

---

### Pulso Lab · Hardware e sistemas embarcados

Qual bit mudou depois da atualização do firmware? No **Fagulha**, um Raspberry Pi Pico captura quatro canais com PIO e DMA. A bancada alinha os quadros SPI e aponta a primeira divergência em cada um.

Também criei 19 experimentos para Arduino Uno R3. Dá para executar o firmware no navegador, ouvir o **Maracá**, jogar **Quasar** e exportar os sinais em VCD.

[Abrir a bancada](https://danielbosco5.github.io/pulso-lab/) · [Explorar os 20 projetos](https://github.com/Danielbosco5/pulso-lab) · [Montar o Fagulha](https://github.com/Danielbosco5/pulso-lab/tree/main/firmware/Fagulha)

---

### Projetos

#### IA aplicada

| Projeto | O que é | Stack |
|---|---|---|
| **NetEscola+** 🏆 | Assistente de aprendizagem personalizado: analisa o desempenho do estudante, gera planos de estudo pela Matriz Curricular de Goiás e cria quizzes adaptativos. Vencedor no AI & Edu Summit (MIT · Google for Education). | React · TypeScript · Gemini · Vite |
| **EduAgentes (Edu)** | Assistente de atendimento da rede no WhatsApp e no chat, com RAG híbrido em 3 estágios (documentos com Llama local, links e conhecimento geral), base de conhecimento atualizada em lotes e painel de atendimento humano com SLA. | Next.js · Material-UI · FastAPI · LangChain · ChromaDB · Llama |

#### Sistemas para a rede estadual

| Projeto | O que é | Stack |
|---|---|---|
| **GoiásLibras** | Dicionário de Libras da Seduc-GO com as variações de sinal das regiões goianas: busca instantânea tolerante a acentos, filtros por configuração de mão e assunto, combobox acessível (ARIA) e link direto por verbete. | React · Vite · Tailwind · Drizzle · SQL Server |
| **ArteEduca** | Plataforma educacional de arte com autenticação, gestão de conteúdo e painel administrativo. | React · Express · SQL Server · Material-UI |
| **Gestão da Academia SEDUC** | Dashboard administrativo com dados em tempo real e relatórios analíticos. | React 19 · TypeScript · Tailwind · Supabase · Recharts |

#### Projeto pessoal

| Projeto | O que é | Stack |
|---|---|---|
| **Alertas de Preço** | Curadoria de ofertas baseada no histórico real de preços: coleta, calcula o desconto verdadeiro e distribui por Discord e WhatsApp, com vitrine web otimizada para SEO. | FastAPI · PostgreSQL · n8n · Next.js · Tailwind |

---

### Pentest

Desenvolvi quatro ferramentas para preparar evidências e acompanhar correções em testes de segurança. Todas processam os arquivos no navegador e incluem exemplos fictícios.

| Código no GitHub | Para que serve | Demo |
|---|---|---|
| [Tarja Local](https://github.com/Danielbosco5/tarja-local) | Ocultar dados em capturas de tela e exportar um PNG | [Testar](https://danielbosco5.github.io/tarja-local/) |
| [HAR Mínimo](https://github.com/Danielbosco5/har-minimo) | Resumir tempos e tamanhos de respostas HTTP por tipo de conteúdo | [Testar](https://danielbosco5.github.io/har-minimo/) |
| [Confere Evidências](https://github.com/Danielbosco5/confere-evidencias) | Comparar arquivos com um manifesto de hashes SHA-256 | [Testar](https://danielbosco5.github.io/confere-evidencias/) |
| [Painel de Reteste](https://github.com/Danielbosco5/painel-de-reteste) | Registrar retestes e gerar relatórios em Markdown | [Testar](https://danielbosco5.github.io/painel-de-reteste/) |

---

### Ferramentas de IA

Criei 16 ferramentas em português para testar buscas, planejar o uso de LLMs e avaliar modelos e dados. Cada demo roda no navegador, com exemplos fictícios e opção de importar seu próprio JSON.

| Código no GitHub | Para que serve | Demo |
|---|---|---|
| [RAG em Foco](https://github.com/Danielbosco5/rag-em-foco) | Comparar duas buscas por Recall@k e MRR | [Testar](https://danielbosco5.github.io/rag-em-foco/) |
| [Corte de Contexto](https://github.com/Danielbosco5/corte-de-contexto) | Dividir documentos em trechos sobrepostos | [Testar](https://danielbosco5.github.io/corte-de-contexto/) |
| [Busca BM25](https://github.com/Danielbosco5/busca-bm25) | Ordenar textos por relevância para uma consulta | [Testar](https://danielbosco5.github.io/busca-bm25/) |
| [Fusão de Rankings](https://github.com/Danielbosco5/fusao-de-rankings) | Combinar buscas vetoriais e lexicais com RRF | [Testar](https://danielbosco5.github.io/fusao-de-rankings/) |
| [Vizinho Vetorial](https://github.com/Danielbosco5/vizinho-vetorial) | Comparar cosseno e distância euclidiana | [Testar](https://danielbosco5.github.io/vizinho-vetorial/) |
| [Custo de LLM](https://github.com/Danielbosco5/custo-de-llm) | Estimar o gasto com tokens de entrada, saída e cache | [Testar](https://danielbosco5.github.io/custo-de-llm/) |
| [Mochila de Contexto](https://github.com/Danielbosco5/mochila-de-contexto) | Escolher trechos relevantes que cabem no limite de tokens | [Testar](https://danielbosco5.github.io/mochila-de-contexto/) |
| [Bancada de Prompts](https://github.com/Danielbosco5/bancada-de-prompts) | Gerar variações de prompts para testes | [Testar](https://danielbosco5.github.io/bancada-de-prompts/) |
| [Raio X do Classificador](https://github.com/Danielbosco5/raio-x-do-classificador) | Analisar F1 por classe e a matriz de confusão | [Testar](https://danielbosco5.github.io/raio-x-do-classificador/) |
| [Limiar de Decisão](https://github.com/Danielbosco5/limiar-de-decisao) | Encontrar o limiar de maior F1 na amostra | [Testar](https://danielbosco5.github.io/limiar-de-decisao/) |
| [Calibração em Faixas](https://github.com/Danielbosco5/calibracao-em-faixas) | Medir a calibração com ECE e Brier | [Testar](https://danielbosco5.github.io/calibracao-em-faixas/) |
| [Fila de Anotação](https://github.com/Danielbosco5/fila-de-anotacao) | Escolher amostras para revisão por incerteza | [Testar](https://danielbosco5.github.io/fila-de-anotacao/) |
| [Auditor de Conversas](https://github.com/Danielbosco5/auditor-de-conversas) | Validar diálogos de treino e exportar os aprovados | [Testar](https://danielbosco5.github.io/auditor-de-conversas/) |
| [Acordo de Rótulos](https://github.com/Danielbosco5/acordo-de-rotulos) | Medir a concordância entre avaliadores com kappa de Cohen | [Testar](https://danielbosco5.github.io/acordo-de-rotulos/) |
| [Detector de Repetições](https://github.com/Danielbosco5/detector-de-repeticoes) | Detectar textos parecidos pela similaridade de Jaccard | [Testar](https://danielbosco5.github.io/detector-de-repeticoes/) |
| [Radar de Deriva](https://github.com/Danielbosco5/radar-de-deriva) | Comparar distribuições com a divergência de Jensen–Shannon | [Testar](https://danielbosco5.github.io/radar-de-deriva/) |

---

### Stack

- **IA & Agentes** — RAG, agentes e subagentes, LangChain, ChromaDB, Qdrant, embeddings, busca híbrida (BM25 + vetorial), Gemini, Llama (Ollama), Claude
- **Backend** — Python (FastAPI), Node.js (Express), APIs REST, JWT, RBAC
- **Frontend** — React, Next.js, TypeScript, Tailwind CSS, Material-UI, Radix UI, Vite
- **Dados** — SQL Server, PostgreSQL, SQLite, Supabase
- **Automação** — n8n, integrações com WhatsApp e APIs REST
- **Infra & Segurança** — Docker, Azure Pipelines (CI/CD), Linux, Windows Server, cibersegurança, LGPD

---

### Formação

Análise e Desenvolvimento de Sistemas — PUC Goiás

---

### Contato

[LinkedIn](https://www.linkedin.com/in/daniel-bosco-877346208/) · ✉️ danielbosconv@gmail.com
