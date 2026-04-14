# Portfólio — Vinicius Windmoller

Site pessoal estático com meus projetos. Feito com HTML, CSS e JavaScript puro — sem frameworks.

## Estrutura

- `index.html` — estrutura e conteúdo
- `styles.css` — estilos e responsividade
- `script.js` — fundo animado e animações de scroll

## Como rodar localmente

Basta abrir `index.html` no navegador, ou servir com qualquer servidor estático:

```bash
python -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex: `vinicius-windmoller.github.io` ou `portfolio`).
2. Suba os arquivos:
   ```bash
   git init
   git add .
   git commit -m "portfolio inicial"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
   git push -u origin main
   ```
3. No GitHub: **Settings → Pages → Branch: main / root → Save**.
4. O site ficará disponível em `https://SEU_USUARIO.github.io/SEU_REPO/`.

## Personalização

- Substitua os textos/projetos em `index.html`.
- Troque os links de email, GitHub e LinkedIn na seção **Contato**.
- Cores principais estão nas variáveis CSS no topo de `styles.css` (`--accent`, `--accent-2`).
