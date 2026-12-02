# LabTerraplenagemJSJ

Ferramentas web interativas de Engenharia de Transportes — Me. Jânio Silva Junior.

| Página | Arquivo | URL na Vercel |
|---|---|---|
| Homogeneização de terraplenagem | `index.html` | `/` |
| Granulometria, plasticidade e aptidão de solos | `peneiras.html` | `/peneiras` (também `/granulometria` e `/peneiramento`) |
| Espessura de camada × rolo pé de carneiro | `rolo.html` | `/rolo` (também `/pe-de-carneiro` e `/compactacao`) |
| Ciclo da terraplenagem (corte → transporte → aterro) | `terraplenagem_ciclo.html` | `/terraplenagem_ciclo` (também `/ciclo` e `/terraplenagem`) |

Site estático: HTML puro, sem build e sem dependências externas.

## Rodar localmente
Abra `index.html` ou `peneiras.html` no navegador.

## Publicar na Vercel
Suba a **pasta inteira** (todos os `.html` e o `vercel.json` precisam estar juntos na raiz).

**Opção A — pelo painel (Git):** envie o repositório ao GitHub; em vercel.com → *Add New → Project* → importe o repositório:
- Framework Preset: **Other**
- Root Directory: `./`
- Build Command, Output Directory e Install Command: **vazios**

**Opção B — pela CLI:** na pasta do projeto, `npx vercel` (pré-visualização) e `npx vercel --prod` (produção).

`vercel.json` ativa URLs limpas (`/peneiras` em vez de `/peneiras.html`), cria os atalhos de URL e adiciona cabeçalhos básicos de segurança.
