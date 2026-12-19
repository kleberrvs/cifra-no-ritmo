# Cifra no Ritmo

Site público do Cifra no Ritmo, publicado pelo GitHub Pages.

- Página de vendas: `index.html` (endereço principal)
- Protótipo do aplicativo: `app/index.html` (endereço `/app`)

Protótipo de teste: a detecção de compassos a partir do áudio ainda é simulada e o arquivo não sai do aparelho.

## Como atualizar

1. Copie a versão nova da página de vendas para `index.html` e as imagens `.webp` para a raiz.
2. Copie a versão nova do protótipo para `app/index.html`.
3. Ajustes feitos só nesta cópia publicada (refazer a cada atualização):
   - Botões "Baixar grátis" e "Testar 7 dias grátis" da página de vendas apontam para `app/`.
   - Botão de PDF do app baixa o arquivo direto quando não está dentro do Claude.
4. Faça commit na branch `main`. O site atualiza sozinho em um ou dois minutos.


Desde 19/12/2026, a pedido do Kleber, o app publicado é igual ao do Claude, com todas as músicas. Ajustes: botão de PDF baixa direto, e no computador (mouse) a página usa zoom de 86%, igual ao painel do Claude.
