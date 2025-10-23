# Piano Virtual - Exercícios de HTML, CSS e JavaScript

## Descrição do Projeto
Este projeto é um **piano virtual** criado como exercício de estudo de HTML, CSS e JavaScript. Ele permite que o usuário **toque sons** de piano clicando nas teclas virtuais, enquanto explora conceitos importantes de front-end como:  

- Seleção de elementos, classes e IDs via **JavaScript**  
- Manipulação da **tag `<audio>`** para reprodução de sons  
- **Estilização de elementos** com CSS para criar um visual realista do piano  
- Estruturação de elementos com **HTML semântico**

O objetivo principal foi consolidar conhecimentos práticos de DOM, eventos e interatividade.

## Funcionalidades
- **Clique nas teclas para reproduzir sons** correspondentes  
- Teclas estilizadas de forma visualmente agradável  
- Código organizado para facilitar o aprendizado e modificação  

## Tecnologias Utilizadas
- **HTML5**: Estrutura das teclas e elementos do piano  
- **CSS3**: Estilização das teclas (brancas e pretas) e layout responsivo  
- **JavaScript**: Seleção de elementos via `querySelector`, `getElementById` e `getElementsByClassName`, manipulação de eventos e reprodução de sons  

## Estrutura do Projeto
```
/teclado-exercicio
│
├── index.html # Estrutura HTML do piano
├── estilo.css # Estilização das teclas e layout
├── main.js # Lógica de reprodução de sons e eventos de clique
└── assets/sons/
├── C.mp3
├── D.mp3
└── ... # Sons das notas do piano
```


## Como Usar
1. Abra o arquivo `index.html` no navegador.  
2. Clique nas teclas brancas ou pretas para reproduzir os sons correspondentes.  
3. Explore o código para entender como o JavaScript interage com o HTML e CSS.

## Aprendizados
- Como **selecionar elementos do DOM** usando diferentes métodos  
- Como adicionar **event listeners** a múltiplos elementos  
- Como **reproduzir sons** usando o objeto `Audio` do JavaScript  
- Como estilizar um **componente interativo** com HTML e CSS  

## Possíveis Melhorias
- Adicionar suporte para tocar notas via **teclado físico**  
- Criar **animações visuais** ao pressionar as teclas  
- Tornar o piano **responsivo para dispositivos móveis**
