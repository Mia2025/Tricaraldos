# Tricaral S.R.L. — Site institucional

Site estático (uma página) para a Tricaral S.R.L., distribuidora de tripa natural.
Estilo editorial/premium, em espanhol. Sem build: é só HTML, CSS, JS, imagens e fontes.

As seções **Inicio**, **Acerca** e **Productos** vivem no mesmo `index.html`, com
navegação por JavaScript (não há páginas .html separadas).

## Estrutura

```
.
├── index.html          # site completo (HTML + CSS + JS)
├── favicon.png
├── assets/             # imagens otimizadas
├── fonts/              # TradeGothic (woff2)
└── vercel.json         # cache dos assets + URLs limpas
```

## Rodar localmente

Abra `index.html` no navegador, ou sirva a pasta:

```bash
npx serve .
# ou
python3 -m http.server 8000
```

## Publicar no GitHub

```bash
git init
git add .
git commit -m "Tricaral — site institucional"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/tricaral-site.git
git push -u origin main
```

## Publicar no Vercel

**Opção A — pelo GitHub (recomendado):**
1. Em vercel.com → **Add New… → Project** → importe o repositório.
2. **Framework Preset:** Other. **Build Command:** (vazio). **Output Directory:** `./`.
3. **Deploy.**

**Opção B — sem GitHub:** arraste esta pasta para vercel.com/new (deploy estático).

## Antes de ir ao ar — substituir

Os dados de contato são provisórios. Procure e troque em `index.html`:
- `ventas@tricaral.com`
- `+1 (809) 000 0000`
- os links das redes sociais (`href="#"`)

Para trocar a foto do hero, substitua `assets/hand-strand.jpg` (mantendo o nome)
ou edite o `src` em `index.html`.
