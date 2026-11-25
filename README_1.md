# Tipos de Café

Projeto da disciplina **Linguagem de Script para Web** (Análise e Desenvolvimento de Sistemas, IFTM Campus Uberaba Parque Tecnológico).


## Nome
Gabrie Veloso Santos Silva

## Tema escolhido

**26 · Tipos de café**

## Site publicado

https://github.com/designsvls/tipos-de-cafe2

## Atividade 1 — HTML semântico

- Página inicial com HTML semântico e CSS externo, sem JavaScript
- `lang="pt-BR"`, `meta viewport`, `title` próprio e link "Pular para o conteúdo"
- Landmarks: `header`, `nav`, `main`, `aside` e `footer` (com `address`)
- Hierarquia de títulos sem saltos: um `h1`, `h2` nas seções e `h3` nos artigos
- 3 `article` (Espresso, Cappuccino, Café coado), cada um com `figure` + `figcaption`, `alt`, `width` e `height`
- Tabela comparativa com `caption`, `thead`, `tbody` e `th` com `scope`
- Formulário de contato com `label` em todos os campos, `type` corretos e `fieldset`/`legend`
- Uso de `time`, `address`, `strong` e `em`
- Layout responsivo (uma coluna em telas até 700px)

### Prints

![Página](prints/pagina.png)

![Validação W3C](prints/validador.png)

## Atividade 2 — SEO

Relatório completo em [SEO.md](SEO.md).

- `title`, `meta description` e `canonical` únicos nas 2 páginas (`index.html` e `sobre.html`)
- Open Graph completo (imagem 1200×630) e favicon
- JSON-LD: `Article` na página inicial e `FAQPage` na página 2
- `robots.txt` e `sitemap.xml` na raiz
- Imagens em WebP, com `alt`, `width`/`height` e `loading="lazy"` fora da primeira tela
- Links internos descritivos entre as duas páginas
- Lighthouse (celular) antes e depois na tabela do [SEO.md](SEO.md)

### Prints

![Lighthouse antes](prints/lighthouse-antes.png)

![Lighthouse depois](prints/lighthouse-depois.png)

## Estrutura

```
index.html
sobre.html
estilo.css
favicon.svg
robots.txt
sitemap.xml
SEO.md
README.md
imagens/
prints/
```
