# Página inicial da Fase 0 — pronta para publicar

Página simples (só `index.html` + `style.css`, sem JavaScript) feita para fechar a
entrega da Fase 0 da Trilha Frontend por Entregas: **1 página responsiva no GitHub Pages**.

## O que já está pronto nela

- HTML semântico: `header`, `nav`, `main`, `section`, `article`, `footer`
- Acessibilidade básica: `label` ligado ao `input`, `aria-label`, foco visível, `alt` comentado como exemplo
- CSS essencial: variáveis (`:root`), box model (`box-sizing`), unidades relativas
- FlexBox no header/menu e Grid nos cartões de projetos
- Responsivo: abaixo de 640px, tudo vira 1 coluna (testar no celular)

## Antes de publicar (5 min)

1. Abrir o `index.html` no navegador e conferir o layout e os textos (atualizados em 12 dez 2026 com o Mugiwara Team Picks real, sem placeholders).

## Publicar no GitHub Pages

```bash
git init
git add index.html style.css README.md
git commit -m "Fase 0: página responsiva inicial"
git branch -M main
git remote add origin https://github.com/victorpaesz/fase0-pagina-inicial.git
git push -u origin main
```

Depois, no GitHub: **Settings → Pages → Source: Deploy from a branch → branch `main`, pasta `/ (root)` → Save**.
A página fica em `https://victorpaesz.github.io/fase0-pagina-inicial/`.

> Conta no GitHub: `victorpaesz`. Falta só aprovar a publicação: criar o
> repositório, fazer push destes arquivos e ativar o Pages como acima.
