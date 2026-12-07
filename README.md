# Bix AI

O Bix AI é um ERP operado por intenção. Você diz o que quer na conversa ("cadastra o café Pilão 500g a 18,90", "quais clientes eu tenho em Campinas?", "monta um painel com meus produtos por marca") e o Claude entende, pergunta o que faltar, mostra um resumo e só grava depois que você confirma.

Bix AI is an intent-driven ERP. Tell Claude what you need in plain language and it looks up, registers and updates products and clients, and builds shareable reports, always asking for confirmation before it writes anything.

## O que vem no plugin

- **Conector `bix-ai`** (servidor MCP remoto em `https://so.bixai.app/api/mcp`), com 14 ferramentas:
  - Produtos: buscar, cadastrar, atualizar, apagar.
  - Clientes: buscar, cadastrar, atualizar, apagar.
  - Artefatos (relatórios e painéis HTML): listar, ler, criar, renomear ou compartilhar, apagar.
  - Resumo do ERP.
- **Skill `operar-erp-bix`**: como transformar um pedido em cadastro ou consulta, com checagem de duplicados e confirmação.
- **Skill `relatorios-bix`**: como montar relatórios e painéis com os dados do ERP e salvá-los como artefato com link.

## Como instalar

No Claude: **Personalizar > Plugins > Adicionar**, procure "Bix AI" ou adicione o marketplace `BixDataTeam/bix-ai-plugin`.

No Claude Code:

```
/plugin install bix-ai --marketplace BixDataTeam/bix-ai-plugin
```

## Como conectar

1. Instale o plugin.
2. Na primeira chamada, o Claude abre a tela de conexão do Bix (`https://so.bixai.app/conectar`).
3. Entre com sua conta Google e clique em **Permitir**.

Para usar, você precisa de uma conta no Bix AI (https://so.bixai.app). Cada pessoa vê e altera apenas os próprios dados.

## O que o plugin envia e guarda

- O plugin não roda código na sua máquina: só aponta o Claude para o servidor remoto acima.
- As ferramentas leem e gravam apenas no banco do Bix AI (Supabase, região São Paulo), com as permissões da sua conta.
- A conexão usa OAuth 2.1 com PKCE. O token vale 90 dias e pode ser revogado a qualquer momento em **so.bixai.app > IA > Desconectar**.
- Nada é enviado a outros destinos.

## Privacy / Privacidade

Política de privacidade (Privacy Policy): https://so.bixai.app/privacidade
Documentação: https://so.bixai.app/docs
Suporte: https://so.bixai.app/suporte

## Licença

MIT. Veja [LICENSE](LICENSE).
