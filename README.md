# Força de Senha — JavaScript puro

Validador de força de senha em tempo real, sem dependências externas. Versão base do projeto `forca-senha-bootstrap`, usando apenas JavaScript vanilla e HTML.

## Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Como funciona

A pontuação da senha é calculada a partir de quatro critérios:

| Critério | Pontos |
|---|---|
| Comprimento entre 4 e 7 caracteres | +10 |
| Comprimento acima de 7 caracteres | +25 |
| Contém letras minúsculas (mín. 5 chars) | +10 |
| Contém letras maiúsculas (mín. 6 chars) | +20 |
| Contém caracteres especiais `@#$%&;*` (mín. 7 chars) | +25 |

O resultado é exibido como texto colorido:

- Vermelho — Fraca (< 30)
- Amarelo — Média (30–49)
- Verde claro — Forte (50–69)
- Verde — Excelente (≥ 70)

## Estrutura

```
forca-senha/
├── index.html
└── script.js
```

## Como visualizar

```bash
git clone https://github.com/WilliamBassedone/forca-senha.git
cd forca-senha
```

Abra o `index.html` no navegador. Nenhuma dependência necessária.
