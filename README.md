# BuzzFeed Clone

Um quiz no estilo BuzzFeed, feito em Angular para praticar os conceitos básicos do framework. O usuário responde a uma série de perguntas e, no final, descobre se seria **herói ou vilão**.

## Funcionalidades

- Perguntas e respostas carregadas de um arquivo JSON
- Avanço automático para a próxima pergunta ao escolher uma opção
- Resultado calculado pela resposta mais escolhida

## Tecnologias

- [Angular](https://angular.dev/) 22 (standalone components)
- TypeScript
- CSS

## Estrutura

```
src/app/
├── components/quizz/   # Componente do quiz (perguntas, opções e resultado)
└── pages/home/         # Página inicial que exibe o quiz
public/assets/
├── data/quizz_questions.json   # Título, perguntas e resultados do quiz
└── imgs/logo.png
```

## Como rodar

```bash
npm install
npm start
```

Depois é só abrir `http://localhost:4200/` no navegador.

## Personalizando o quiz

Para criar um quiz diferente, edite `public/assets/data/quizz_questions.json`. Cada opção tem um `alias` (por exemplo, `A` ou `B`), e o alias mais escolhido define qual texto de `results` aparece no final.
