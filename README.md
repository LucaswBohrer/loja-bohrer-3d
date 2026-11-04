# Loja Bohrer 3D — nome provisório

Loja online de impressão 3D personalizada, de uma cor, sob encomenda.
Novo Hamburgo, RS · Envio para todo o Brasil · Pagamento só por Pix (por enquanto).

## Como funciona a loja

- **Vitrine:** `index.html` lê `products.json` e mostra só produtos com `approved: true`.
- **Cores:** Preto, Branco, Vermelho Silk, Laranja e Verde militar.
  Preto e branco estão com pouco em estoque no momento.
- **Checkout Pix:** o cliente monta o carrinho, fecha o pedido, copia a
  chave Pix (CNPJ, definida em `products.json`) e manda o comprovante no
  WhatsApp (51) 99750-5450. Não há pagamento automático no site —
  o pedido só é confirmado após o comprovante.
- **Produtos sem preço:** ficam como “Sob consulta”. O valor é confirmado
  no WhatsApp antes do Pix. Nunca inventar preço na vitrine.

## Como aprovar um produto (card → vitrine)

O site é estático na Vercel, então aprovar no navegador não publica
sozinho para todos os visitantes. O fluxo real é:

1. Criar o produto em `admin.html` (ou no gerador de card) e gerar o JSON.
2. Adicionar esse objeto ao array `products` em `products.json`,
   com `"approved": true`.
3. Commit + push na branch `main`.
4. A Vercel redeploya automaticamente e o produto aparece na vitrine.

## Deploy

- Repositório no GitHub, deploy na Vercel, a partir da branch `main`.
- Site estático, sem build: basta servir a raiz do repositório.
- Cada push na `main` redeploya a loja.

## Arquivos

- `index.html` — vitrine, carrinho e checkout Pix.
- `admin.html` — gerador de JSON para aprovar um produto.
- `products.json` — catálogo, cores, chave Pix e contato. É a fonte
  da verdade da loja: edite aqui, não no HTML.
