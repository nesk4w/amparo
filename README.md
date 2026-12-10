# Amparo

PWA offline-first de apoio para mães e cuidadores de crianças autistas.

**No ar:** https://amparo-pwa.vercel.app

## O que tem

- **Início** — atalhos, "Crise agora?", dica do dia e "Comece por aqui"
- **Modo Crise** — tela de baixo estímulo, com "Respire junto" e orientações para depois que a crise passar
- **Buscar** — busca por guias, direitos e perguntas
- **Guias e direitos** — guias de autonomia e vida prática, comunicação e linguagem, manejo de crises e regulação sensorial, direitos e onde buscar no SUS
- **Perguntas** — perguntas frequentes

Funciona offline: o service worker (`sw.js`) guarda a página e os ícones em cache.

## Como é feito

Aplicativo estático de arquivo único: `index.html` (HTML + CSS + JS embutidos), `manifest.webmanifest` e `sw.js`.

A versão original foi feita em React, TypeScript, Vite e Tailwind CSS; esta build publicada aqui é a versão estática, sem build, pronta para servir como site ou PWA.

## Instalar como PWA

1. Abra https://amparo-pwa.vercel.app no celular.
2. No navegador, use **Adicionar à tela inicial** / **Instalar app**.
3. Depois de instalado, o Amparo abre em tela cheia e funciona offline.

## Rodar localmente

Sirva a pasta por HTTP — não abra `index.html` direto com `file://`, porque o service worker não funciona nesse modo. Exemplos:

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .
```

Depois abra http://localhost:8000 no navegador.

## Ícones

Os ícones do PWA são arquivos PNG e precisam estar na raiz do repositório junto com os demais arquivos:

- `icon-192.png`
- `icon-512.png`
- `icon-512-maskable.png`
- `apple-touch-icon.png`
- `logo.png`

Eles são referenciados pelo `manifest.webmanifest` e pelo `sw.js`. Sem eles, o app funciona, mas a instalação como PWA fica sem ícone.
