# Partitura Mercante

A Partitura Mercante tem três experiências separadas: o portal de apresentação em `/`, a loja B2B em `/catalogo/` e o painel de gestão em `/painel/`.

## Executar localmente

```bash
python3 -m http.server 4174
```

Acesse `http://localhost:4174/` para o portal, `http://localhost:4174/catalogo/` para a loja B2B e `http://localhost:4174/painel/` para o painel.

## Portal e painel

- Portal institucional com fotografia de mercado, flores, ateliês, embalagem e logística, mais acesso separado para loja e gestão.
- Loja B2B própria com 20 produtos em 9 categorias, preços por empresa, filtros, busca, faixas de desconto, carrinho, pedido mínimo, teto e limite mensal; grava listas, cotações e solicitações demonstrativas no estado compartilhado do navegador.
- Painel de gestão sem catálogo: pedidos, aprovações, cotações, listas, empresas, condições comerciais, filiais e equipe, conforme o perfil demonstrativo.
- Logo em PNG com fundo transparente.
- Layout adaptável para desktop e celular.

## Limites atuais da demonstração

O painel usa dados fictícios e persiste alterações somente no navegador. O D1 `partitura-mercante` existente foi preservado e ainda não está conectado à interface. A API/Worker, autenticação e autorização por empresa são etapas pendentes antes de usar dados reais.

Frete, pagamento e envio de convites são simulados; nenhuma cobrança ou operação com fornecedor acontece.
