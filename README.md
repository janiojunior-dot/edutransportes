# EduTransportes — Homogeneização de Terraplenagem

Ferramenta web interativa para calcular o fator de homogeneização (Fh), o volume de corte e o volume solto de materiais de terraplenagem, com índices físicos do solo e uma simulação de grãos (DEM 2D).

Site estático: um único `index.html`, sem build e sem dependências externas.

## Rodar localmente
Abra `index.html` no navegador.

## Publicar na Vercel
**Opção A — pelo painel (Git):** suba este repositório para o GitHub, em vercel.com clique em *Add New → Project*, importe o repositório e use:
- Framework Preset: **Other**
- Build Command: *(vazio)*
- Output Directory: *(vazio — raiz do projeto)*
- Install Command: *(vazio)*

**Opção B — pela CLI:** na pasta do projeto, `npx vercel` (pré-visualização) e `npx vercel --prod` (produção).

`vercel.json` ativa URLs limpas, redireciona `/homogeneizacao` para `/` e adiciona cabeçalhos básicos de segurança.
