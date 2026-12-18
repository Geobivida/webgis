# WebGIS – Morcegos (Chiroptera) de Joinville, SC

Mapa interativo dos registros de ocorrência de morcegos compilados no Mestrado Profissional em Tecnologia e Ambiente (PPGTA/IFC – Campus Araquari).

## Conteúdo

| Caminho | O que é |
| --- | --- |
| `index.html` | Página do mapa (Leaflet, sem servidor nem banco de dados) |
| `data/localidades.js` | 18 localidades com espécies, contagens e fontes (GeoJSON, WGS 84) |
| `data/limite_joinville.js` | Limite municipal (SIMGeo Joinville) |
| `data/resumo.js` | Totais exibidos no painel |
| `dados/base_quiropteros_dwc.csv` | Base completa em Darwin Core (412 registros) |
| `lib/` | Leaflet 1.7.1 e imagens |

## Dados

- 412 registros, 18 espécies, 3 famílias, 18 localidades.
- Fontes: SiBBr (187), relatórios de monitoramento de condicionantes da LAO do Perini Business Park (184), TCC (40) e Dornelles et al. 2017 – bacia do Rio Cachoeira (1).
- Duplicatas entre fontes foram removidas, mantendo sempre o registro do SiBBr.
- O ponto "Joinville (localidade genérica)" corresponde a um registro histórico com coordenada generalizada.

## Atualizar

1. Atualize a base e gere de novo os arquivos de `data/`.
2. Faça o commit. O GitHub Pages publica em alguns minutos.

Versão dos dados: 14/12/2026.
