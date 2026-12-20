# karma-landing

Landing estática de uma página para "Karma · Autodom.in": um botão com brilho animado, feito só com HTML e CSS. As
cores, a rotação e o brilho animam por propriedades CSS registradas (`@property`); um script curto confere se o
navegador tem `CSS.registerProperty` e marca o `<body>` com uma classe para cada caso, e o CSS avisa quando não há
suporte.

## Recap (2023)

- **13/04/2023:** repositório criado (licença MIT e `.gitignore`), página com o botão animado e a fonte Mona Sans e, no
  mesmo dia, o texto do botão corrigido de "Autodomin" para "Autodom.in".
- **Estado:** parado, sem commits desde 13/04/2023.

## Stack

- HTML e CSS puros, sem build nem dependências.
- Fonte Mona Sans (`Mona-Sans.woff2`).

## Como rodar

Abra o `index.html` no navegador, ou sirva a pasta com qualquer servidor estático, por exemplo:

```bash
python3 -m http.server 8000   # http://localhost:8000
```

## Arquivos

| Arquivo | O que é |
| --- | --- |
| `index.html` | a página: o botão e o teste de suporte a `CSS.registerProperty` |
| `style.css` | propriedades registradas, animações do brilho e os avisos de suporte |
| `Mona-Sans.woff2` | a fonte |

Histórico em [`CHANGELOG.md`](CHANGELOG.md).

## Licença

[MIT](LICENSE).
