---
name: relatorios-bix
description: Use quando a pessoa pedir um relatório, painel, lista ou página com dados do ERP Bix AI para ver ou compartilhar por link.
---

# Relatórios e painéis do Bix AI

Relatórios no Bix são artefatos: páginas HTML salvas na conta da pessoa, com um link `https://so.bixai.app/a/<slug>`.

## Roteiro

1. **Buscar os dados** com as ferramentas de leitura (`resumo_erp`, `buscar_produtos`, `buscar_clientes`, com `limite` até 50). Não invente números: use só o que as ferramentas devolveram.
2. **Montar o HTML** em um único arquivo:
   - CSS dentro de `<style>`, sem bibliotecas ou fontes externas e sem `<script>` de outros domínios.
   - Título, data de geração e a fonte ("Dados do Bix AI").
   - Tabelas com cabeçalho; valores em reais no formato `R$ 1.234,56`.
   - Gráficos simples em SVG ou barras em CSS, quando ajudarem.
3. **Salvar** com `criar_artefato` (título e HTML). Por padrão fica **privado**, só a pessoa vê.
4. **Compartilhar** só se a pessoa pedir: `atualizar_artefato` com `visibilidade` = `logados` (quem tem conta no Bix) ou `publico` (qualquer pessoa com o link). Avise o que muda e envie `confirmado=true` só depois do "sim".
5. **Responder** com o link do artefato e uma frase sobre o que ele mostra.

## Atualizar um relatório

Use `listar_artefatos` para achar o slug e `ler_artefato` para ver o HTML atual. Para refazer com dados novos, crie um artefato novo e, se a pessoa quiser, apague o antigo com `apagar_artefato` (pede confirmação).
