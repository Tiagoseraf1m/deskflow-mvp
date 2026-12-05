# DeskFlow — Sistema de Gestão de Chamados & SLA (MVP)

Aplicação web desenvolvida como **Produto Mínimo Viável (MVP)** para a disciplina de **Projeto de Software**. O **DeskFlow** centraliza a abertura, triagem por prioridade e acompanhamento de ciclo de vida de solicitações internas de suporte técnico.

🔗 **Demo Online:** [https://deskflow-mvp.vercel.app](https://deskflow-mvp.vercel.app)

---

## 🎯 Problema & Proposta de Valor

Em muitas operações internas, solicitações de suporte são registradas por canais informais (mensagens instantâneas ou e-mails), gerando perda de histórico, falta de visibilidade sobre gargalos e ausência de priorização.

O **DeskFlow** resolve esse fluxo oferecendo um painel único e intuitivo onde solicitantes e técnicos podem registrar incidentes com protocolo único (`DF-XXXX`), acompanhar indicadores de SLA em tempo real e gerenciar o progresso até a resolução.

---

## ⚙️ Funcionalidades Implementadas (Requisitos Funcionais)

- **RF01 — Abertura de Chamados:** Modal dedicado para registro de novas solicitações com título, solicitante/departamento, nível de prioridade (`Alta`, `Média` ou `Baixa`) e descrição detalhada.
- **RF02 — Geração de Protocolo Único:** Atribuição automática de identificador rastreável (`DF-XXXX`) e registro de data/hora de abertura.
- **RF03 — Fluxo de Ciclo de Vida:** Transição simplificada entre os estados `Aberto` → `Em Andamento` → `Concluído` (com opção de reabertura).
- **RF04 — Painel de Indicadores & Taxa de Resolução:** Contadores dinâmicos por status e barra de progresso percentual de chamados resolvidos.
- **RF05 — Busca e Filtragem Combinada:** Filtro lateral por status, seletor de prioridade e busca instantânea por protocolo, título ou setor.
- **RF06 — Persistência Local:** Armazenamento automático das alterações no navegador via `localStorage`, mantendo os dados salvos entre sessões, além de opção para restaurar os dados de demonstração.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5 Semântico:** Estruturação da interface, painel lateral e modal de cadastro.
- **CSS3 Moderno:** Layout responsivo baseado em CSS Grid/Flexbox, variáveis de tema escuro (Dark UI) e feedback visual de estados.
- **JavaScript (ES6+):** Manipulação dinâmica do DOM, filtragem em memória, geração de protocolos e persistência via `localStorage` sem dependências externas.

---

## 🚀 Como Executar Localmente

Como o projeto foi construído sem dependências externas ou etapas complexas de build, basta:

1. Clonar este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/deskflow-mvp.git](https://github.com/seu-usuario/deskflow-mvp.git)
---
Desenvolvido como MVP acadêmico para a comunidade Tsuki.
