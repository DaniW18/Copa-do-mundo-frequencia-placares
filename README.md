# ⚽ Placares da Copa do Mundo

App estático que mostra a frequência histórica de cada placar das Copas do Mundo (1930–2022, masculinas e femininas) em matrizes coloridas estilo correlation matrix.

**Filtros:** país × país, país × geral, geral × geral · fase (grupos, oitavas, quartas, semis, 3º lugar, final, todas as eliminatórias) · Copa masculina/feminina/ambas. Clique numa célula para listar os jogos com aquele placar.

**Dados:** [Fjelstul World Cup Database](https://github.com/jfjelstul/worldcup) (placares de 90 min + prorrogação, sem pênaltis). Pré-processados em `data.js`.

## Rodar localmente

```
python -m http.server 8000
```

e abra http://localhost:8000

## Publicar no GitHub Pages

1. Crie um repositório no GitHub e envie estes arquivos (`index.html`, `data.js`, `README.md`).
2. Em **Settings → Pages**, selecione branch `main`, pasta `/ (root)`.
3. O app fica em `https://<seu-usuario>.github.io/<repo>/`.
