# SEO.md — Atividade 2: Meu Site Encontrável

Site: **Tipos de Café** (tema 26) · Disciplina Linguagem de Script para Web · IFTM Campus Uberaba Parque Tecnológico

Site publicado: https://github.com/designsvls/tipos-de-cafe2/

## 1. Palavras-chave planejadas

| # | Palavra-chave | Onde aparece |
|---|---------------|--------------|
| 1 | **tipos de café** | title, description, `h1` e texto da página inicial; links internos |
| 2 | **café espresso** | título "Espresso", texto do artigo, FAQ da página 2 |
| 3 | **café coado** | title, título "Café coado", texto do artigo, FAQ da página 2 |

A página 2 (`sobre.html`) trabalha a intenção de busca "como escolher um café" e as dúvidas comuns (espresso x café coado, cappuccino x café com leite).

## 2. O que mudou em relação à Atividade 1

Antes (Atividade 1) o `head` tinha só `charset`, `viewport`, `title` e o CSS. Faltavam:

- `meta description`, `canonical`, Open Graph e favicon
- dados estruturados (JSON-LD)
- `robots.txt` e `sitemap.xml`
- imagens em formato leve e com carregamento preguiçoso (eram SVG, sem `loading`)
- uma segunda página e links internos descritivos

## 3. Decisões tomadas

### title, description e canonical (únicos por página)

| Página | title | description |
|--------|-------|-------------|
| `index.html` | Tipos de café: espresso, cappuccino e café coado (48 caracteres) | Conheça os tipos de café: veja como são feitos o espresso, o cappuccino e o café coado, compare intensidade e leite e aprenda dicas de preparo. (143 caracteres) |
| `sobre.html` | Como escolher seu café e perguntas frequentes (45 caracteres) | Saiba como escolher entre espresso, cappuccino e café coado, tire dúvidas comuns sobre café e conheça o projeto Tipos de Café, feito no IFTM. (141 caracteres) |

Cada página tem o seu próprio `<link rel="canonical">` apontando para a URL absoluta dela mesma, a mesma usada no `sitemap.xml`.

### Open Graph e favicon

- `og:type`, `og:site_name`, `og:title`, `og:description`, `og:url`, `og:locale` e `og:image` com `og:image:width/height` e `og:image:alt`
- Imagem de capa `imagens/capa.jpg` com **1200×630 px** (URL absoluta). Usei JPG porque alguns aplicativos de mensagem não mostram WebP na prévia
- `twitter:card = summary_large_image`
- Favicon em SVG (`favicon.svg`), que evita o erro 404 de favicon no console

### Dados estruturados (JSON-LD)

Pela tabela da aula, o tema (informativo, como aves e plantas) pede **Article + FAQPage**:

- `index.html`: **Article** (`headline`, `description`, `image`, `author`, `datePublished`, `dateModified`)
- `sobre.html`: **FAQPage** com 4 perguntas, que são exatamente as que aparecem na página dentro de `<details>`

Validação em validator.schema.org: print em `prints/schema-validator.png`.

### Imagens

- Convertidas de SVG para **WebP** (`espresso.webp`, `cappuccino.webp`, `cafe-coado.webp`, entre 3 e 5 KB cada)
- Todas com `alt`, `width="320"` e `height="200"` (evita CLS)
- A imagem da primeira tela (espresso) **não** usa `loading="lazy"` e recebe `fetchpriority="high"`; as outras duas usam `loading="lazy"`

### URLs e links internos

- URLs curtas, em minúsculas e sem parâmetros: `/` e `/sobre.html`
- Links descritivos entre as duas páginas, sem "clique aqui". Exemplos: "como escolher o seu café", "comparativo entre os tipos de café", "perguntas frequentes sobre café", "página inicial com os tipos de café"

### robots.txt e sitemap.xml

- `robots.txt` na raiz do repositório: libera todos os robôs e informa o endereço do sitemap
- `sitemap.xml` com as 2 páginas, URLs absolutas iguais ao canonical e `lastmod` em AAAA-MM-DD
- Observação da aula: em GitHub Pages de projeto (`usuario.github.io/repositorio/`) os robôs só leem o `robots.txt` na raiz do domínio, então o arquivo fica no projeto para cumprir o requisito e o sitemap pode ser enviado pelo Google Search Console

## 4. Lighthouse (celular): antes e depois

Como medir: Chrome em aba anônima → F12 → Lighthouse → Dispositivo **Celular** → todas as categorias → **Analyze page load**.

- **Antes:** site publicado da Atividade 1 (medido antes de enviar os commits da Atividade 2)
- **Depois:** site publicado com a Atividade 2

| Categoria | Antes (Atividade 1) | Depois (Atividade 2) | Meta |
|-----------|---------------------|----------------------|------|
| Desempenho | __ | __ | - |
| Acessibilidade | __ | __ | ≥ 90 |
| Boas práticas | __ | __ | - |
| SEO | __ | __ | ≥ 95 |

Prints: `prints/lighthouse-antes.png` e `prints/lighthouse-depois.png`.

### O que o Lighthouse apontou e como foi corrigido

| Item reprovado no "antes" | Correção |
|---------------------------|----------|
| Documento sem meta description | `meta name="description"` em cada página |
| Favicon com erro 404 no console | `favicon.svg` |
| (preencher o que mais apareceu no seu relatório) | __ |

## 5. Checklist final

- [x] title e description únicos em cada página
- [x] canonical, Open Graph (imagem 1200×630) e favicon
- [x] JSON-LD (Article e FAQPage)
- [x] robots.txt e sitemap.xml na raiz
- [x] URLs amigáveis e links internos descritivos
- [x] Imagens WebP com alt, width/height e `loading="lazy"` fora da primeira tela
- [ ] Notas do Lighthouse preenchidas e prints enviados
- [ ] Print do validator.schema.org enviado
