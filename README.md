# 💰 Controle Financeiro - Categorias Dinâmicas

Este projeto é um sistema simples feito em JavaScript puro que simula um controle financeiro com categorias dinâmicas baseadas no tipo de operação (entrada ou saída).

---

## 🚀 Funcionalidades

- Seleção entre Entrada e Saída
- Categorias dinâmicas conforme o tipo selecionado
- Atualização automática do campo de categorias
- Manipulação do DOM com JavaScript puro
- Interface simples e funcional

---

## 🧠 Como funciona

O sistema possui dois conjuntos de categorias:

### 📥 Entradas
- Salário
- Freela
- Investimentos
- Outros

### 📤 Saídas
- Aluguel
- Cartão
- Farmácia
- Internet
- Lazer
- Manutenção
- Manutenção da Casa
- Mercado
- Carro
- Seguro

Quando o usuário seleciona o tipo de operação, o JavaScript preenche automaticamente o campo de categorias com as opções correspondentes.

---

## 💻 Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript (Vanilla JS)

---

## 📜 Lógica principal

if (tipoOperacao === 'entrada') {
    listaSelecionada = opcoesEntrada;
} else if (tipoOperacao === 'saida') {
    listaSelecionada = opcoesSaida;
}

---

## 🎯 Objetivo do projeto

Este projeto foi desenvolvido para praticar:

- Manipulação do DOM
- Eventos em JavaScript
- Estruturas condicionais
- Organização de código front-end

---

## 📌 Melhorias futuras

- Salvar dados no localStorage
- Criar gráficos de entradas e saídas
- Adicionar backend
- Filtro de busca nas categorias
- Sistema de usuários

---

## 👨‍💻 Autor

Projeto desenvolvido para fins de estudo e prática de JavaScript.

---

## 📄 Licença

Este projeto está sob a licença MIT.
