# Aluguel de imóveis em São Luís: o que explica o preço?

## Integrantes (Dupla 2)
- Felipe Oliveira dos Santos
- Maria Eduarda Silva Parente

## Base de dados
`dados/imoveis_aluguel.csv`: 328 anúncios de aluguel em bairros de São Luís (MA). Arquivo original, sem alterações.

## Perguntas investigadas
1. Quais bairros têm os aluguéis mais caros?
2. Área e número de quartos explicam o aluguel?
3. Imóveis mobiliados têm aluguel maior? (teste de hipótese)
4. Imóveis que aceitam pet têm aluguel diferente? (teste de hipótese)

## Principais conclusões
- A localização pesa muito: Ponta d'Areia, Calhau e Renascença são os mais caros; Centro, Anil, Turu e Cohab, os mais baratos.
- A área tem correlação moderada-forte com o aluguel (0,62).
- **Teste de hipótese** (H0: médias iguais; H1: médias diferentes): imóveis mobiliados custam em média R$ 539 a mais (p = 0,0008), então rejeitamos H0.
- **Pet:** aluguel médio de R$ 2.119 (aceita pet) contra R$ 2.075 (não aceita), p = 0,74. Não rejeitamos H0: não há evidência de diferença.
- Limitações: são preços anunciados, e a análise mostra associação, não causa.

## Como rodar
Abra `analise.ipynb` (VS Code ou Colab) e use "Reiniciar e executar tudo". A base é lida em `dados/imoveis_aluguel.csv`.
