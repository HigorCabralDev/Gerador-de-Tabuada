# 🧮 Gerador de Tabuada

Aplicação web desenvolvida com HTML, CSS e JavaScript que gera a tabuada de um número até o limite informado pelo usuário.

## ✨ Funcionalidades

- Geração instantânea da tabuada
- Definição do número da tabuada
- Definição do valor máximo do multiplicador
- Atualização dos resultados sem recarregar a página
- Substituição da tabuada anterior a cada novo cálculo
- Multiplicador inicial de 10

## 🖥️ Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript

## 📸 Demonstração

Digite o número desejado em **Tabuada do**, informe até qual número multiplicar em **Multiplicar até** e clique em **Calcular**.

Ao digitar `3` e manter o limite padrão de `10`, você obtém as operações abaixo.

```text
3 x 1 = 3
3 x 2 = 6
...
3 x 10 = 30
```

## 📁 Estrutura do projeto

```text
7_TABUADA/
├── README.md
├── index.html
├── css/
│   └── style.css
└── js/
    └── scripts.js
```

## 🚀 Como executar

Abra o arquivo [index.html](index.html) no navegador. O projeto roda localmente com HTML, CSS e JavaScript.

## 🔧 Como funciona

O formulário envia os dados para o JavaScript. O JavaScript converte os valores dos campos em números e interrompe o cálculo se algum campo estiver vazio ou tiver valor zero.

A função `createTable` limpa os resultados anteriores e percorre um intervalo com `for`, criando uma linha para cada operação. A nova tabela é adicionada ao DOM por meio de `appendChild`.

## 📚 Conceitos praticados

- Estrutura semântica com HTML
- Estilização com CSS e Flexbox
- Manipulação do DOM
- Eventos de formulário
- Método `preventDefault()`
- Template strings
- Conversão de valores
- Uso de `DOMParser`
