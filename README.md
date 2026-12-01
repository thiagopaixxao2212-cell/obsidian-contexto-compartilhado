# Contexto compartilhado no Obsidian

Um cofre de exemplo para **Claude Code e Codex retomarem o mesmo trabalho** a partir de notas Markdown. Todo o conteúdo deste repositório é fictício.

A nota [Contexto Compartilhado](00%20-%20Central/Contexto%20Compartilhado.md) é o ponto de passagem entre sessões. Cada assistente lê as decisões e os próximos passos registrados nela. As conversas e as memórias internas dos aplicativos são independentes. O Obsidian funciona como editor e organizador das notas. O GitHub é opcional e serve para versionar os arquivos.

## Experimente em três passos

1. Clone ou baixe este repositório. No Obsidian, escolha **Abrir pasta como um cofre** e selecione a pasta que contém este README. Comece pela nota **00 - Início**.
2. No **Codex**, abra essa mesma pasta como projeto local. No **Claude Code**, inicie uma sessão na raiz da pasta. Os arquivos [AGENTS.md](AGENTS.md) e [CLAUDE.md](CLAUDE.md) apontam os dois para a mesma nota. [Instruções do Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [Instruções do Claude Code](https://code.claude.com/docs/en/memory).
3. Em cada assistente, peça: “Leia o Contexto Compartilhado deste cofre. Qual decisão já está registrada e qual é o próximo passo? Responda sem editar os arquivos.” A resposta esperada está no [guia de teste](GUIA.md#teste-de-passagem-entre-assistentes).

## Adapte para seu uso

Use uma cópia independente para suas notas reais. Se quiser sincronizá-la, aponte sua cópia para **um repositório privado próprio**, com revisão manual antes do envio. Este repositório público serve como demonstração para compartilhar. [Guia de configuração e validação](GUIA.md).

Para apresentar a ideia em uma publicação ou vídeo curto, use o [material de divulgação](DIVULGACAO.md).
