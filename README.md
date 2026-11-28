# brisachip

Site de pré-cadastro Brisanet (brisachip.com.br), publicado pelo GitHub Pages.

## Regra de ouro
**O site de verdade é este repositório.** A página do artefato do Claude ("Brisanet com Ivam") não é mais usada.
Toda mudança (preços, planos, datas, textos) deve ser feita AQUI.

## Como está organizado
- `tools/template.html`: modelo da página. Mudou algo geral? Altere aqui e gere as páginas de novo com `tools/build.py`.
- `sellers.json`: lista de vendedores (cada um vira uma pasta: /ivam, /isac...).
- `index.html`, `ivam/`, `isac/`: páginas geradas. Mudando só uma delas, as outras ficam desatualizadas.

## Histórico de mudanças
- 28/11/2026: vencimento da fatura mudou para dias 04, 08, 12 e 16 (antes 05, 10, 15, 20, 25, 30).
