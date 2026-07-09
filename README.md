# Raiz — Odontologia & Odontopediatria

Site institucional (fictício, para demonstração) de um consultório de saúde bucal
com foco em **odontologia geral** e **odontopediatria** para toda a família.

## Sobre

Página única, responsiva e acessível, construída com HTML, CSS e JavaScript puros —
sem frameworks nem build. Todas as ilustrações são SVGs feitos sob medida
(família de dentes do herói, mascote da odontopediatria, retratos da equipe e ícones).

**Destaques de design**
- Paleta verde-pinho + menta + coral sobre papel esverdeado (foge do clichê azul-clínico).
- Tipografia Bricolage Grotesque (display) + Hanken Grotesk (corpo).
- Elemento-assinatura: os dentinhos-família e o traço de sorriso que se desenha no carregamento.
- Animações suaves com `IntersectionObserver`, respeitando `prefers-reduced-motion`.

## Estrutura

```
index.html      Página principal
styles.css      Estilos e sistema de tokens
script.js       Menu mobile, reveals no scroll, acordeão da FAQ
assets/         Ilustrações SVG (herói inline no HTML; equipe e favicon em arquivos)
```

## Rodar localmente

Qualquer servidor estático serve. Por exemplo:

```bash
npx http-server . -p 5588 -c-1
```

Depois abra <http://localhost:5588>.
