# 📝 Estruturas de laços de repetição (While)

Este repositório contém uma série de exercícios práticos desenvolvidos para treinar o uso de estruturas de repetição (`while`) e validação de dados em JavaScript. Os scripts focam em controle de fluxo, tratamento de entradas e lógica condicional.

---

## 🚀 Tecnologias Utilizadas

* **Linguagem:** JavaScript
* **Ambiente de execução:** Navegador (Web `prompt`, `alert`)
* **Ferramenta de Edição:** Visual Studio Code

* **Linguagem:** JavaScript

---

## 📋 Atividades

Abaixo está o resumo em cada exercício:

### 1. Validação de Entrada Positiva
Peça para o usuário digitar um número positivo. Caso ele digite um número negativo, continue pedindo até que ele digite um valor válido.
* **Resultado:** O loop `while` não encerra enquanto o valor inserido for menor que zero.

### 2. Cálculo Média de Notas
O usuário pode digitar notas (de 0 a 10) indefinidamente. O programa só deve parar quando ele digitar um número negativo. Depois, deve exibir a média das notas.
* **O programa vai parar se:** Digitar qualquer número negativo.

### 3. Valor de Compras
Simula um carrinho de compras simples para acumular valores.
* **O programa vai parar se:** Quando o usuário digita `0`.
* **Resultado:** Exibe o valor total acumulado ao final da execução.

### 4. Validação de Nome e Sobrenome
O programa pede o primeiro nome e o sobrenome separadamente. Se o usuário deixar um deles em branco, o programa pede novamente até ser preenchido corretamente.
* **Resultado:** O programa compara a variável com uma string vazia (`""`). Se o usuário apenas der "OK" sem digitar nada, o `while` pede a informação novamente.

### 5. Simulação de Saque Bancário
Um usuário deseja sacar um valor. O programa deve verificar se há saldo suficiente (simule um valor inicial armazenando-o em uma variável). Se não houver, deve pedir um novo valor até o saque ser possível e encerrar quando o saldo for 0 ou negativo.
* **Resultado:** O programa valida se o valor do saque é maior que o saldo atual. Se for, solicita um novo valor. O sistema encerra apenas quando o saldo é totalmente consumido ou zerado.

---

## 💻 Como Executar

1. Copie o código do exercício desejado.
2. No seu navegador, pressione `F12` para abrir o **Console**.
3. Cole o código e pressione `Enter` para testar a lógica.

---

## 🧠 Aprendizados Principais

* **Variáveis de Controle:** Criação e atualização de variáveis para evitar loops infinitos.
* **Acumuladores e Contadores:** Uso de `soma += valor` e `contador++` para processar dados numéricos.
* **Condicionais dentro de Loops:** Uso do `if` para validar dados antes de processá-los dentro das repetições.
* **Conversão de Tipos:** Uso do `Number()` para transformar o texto do `prompt` em números operáveis.

---

> **Status da Atividade:** Concluída com sucesso! ✅  
> **Autor:** [Larissa Alves/[(https://github.com/larissaalvesbarbosa/larissaalvesbarbosa)]]