---
name: operar-erp-bix
description: Use quando a pessoa quiser consultar, cadastrar, alterar ou apagar produtos ou clientes no ERP Bix AI, ou perguntar o que existe no Bix dela.
---

# Operar o ERP Bix AI

O Bix AI funciona por intenção: a pessoa diz o que quer e você usa as ferramentas do conector `bix-ai` para fazer. Siga este roteiro.

## 1. Entender o pedido

- Se não souber o que já existe, chame `resumo_erp` primeiro.
- Separe o que a pessoa quer fazer (consultar, cadastrar, alterar, apagar) e de qual entidade (produto ou cliente).

## 2. Completar o que falta

Campos de cada entidade:

| Entidade | Obrigatórios | Opcionais |
|---|---|---|
| Produto | descrição, marca, preço | unidade (padrão UN), código/SKU (único por pessoa) |
| Cliente | nome, endereço | |

- Pergunte só o que estiver faltando, em uma única pergunta curta.
- Preço em reais: "18,90", "1.234,56" e "18.9" são aceitos. Mande como número (18.9).
- Não invente marca, preço ou endereço.

## 3. Evitar duplicados

Antes de cadastrar, procure com `buscar_produtos` ou `buscar_clientes` usando parte do nome. Se achar algo parecido, mostre e pergunte se é o mesmo item (para atualizar) ou um novo.

## 4. Confirmar antes de gravar

As ferramentas que gravam ou apagam exigem `confirmado=true`.

1. Mostre um resumo curto do que vai ser gravado, por exemplo: "Vou cadastrar: Café Pilão 500g, marca Pilão, R$ 18,90, UN. Confirma?"
2. Só depois de um "sim" claro, chame a ferramenta com `confirmado=true`.
3. Para apagar, diga que não dá para desfazer e peça confirmação explícita.
4. Para alterar, use o `id` que veio da busca e envie só os campos que mudam.

## 5. Responder

Depois de gravar, devolva em uma linha o que foi feito, com o número do registro (por exemplo "Produto #42 cadastrado"). Em consultas, mostre o resultado em tabela curta quando houver mais de três itens.

## Exemplos

- "cadastra coca lata 350 a 5 reais" → falta a marca? "Coca-Cola" é a marca óbvia, mas confirme no resumo. Busque "coca" antes.
- "muda o preço do café pilão pra 19,50" → `buscar_produtos` com "café pilão", confirme qual, `atualizar_produto` com o novo preço.
- "quais clientes eu tenho?" → `buscar_clientes` sem termo.
