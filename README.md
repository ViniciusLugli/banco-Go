# 🏦 Projeto Banco em Go

Um sistema bancário simples desenvolvido para demonstrar conceitos fundamentais da linguagem Go.

---

### ✨ Tecnologias Utilizadas

- **Go:** Linguagem principal do projeto.

---

### 📚 Conceitos Abordados

Este projeto explora os seguintes conceitos da linguagem Go:

- **Structs:** Para modelar entidades como `Cliente` e `Conta`.
- **Referências (Ponteiros):** Para manipular o estado dos objetos de forma eficiente.
- **Funções com Múltiplos Retornos:** Utilizadas em operações como `Depositar`.
- **Funções sem Retornos:** Para ações que modificam o estado, como `Sacar`.
- **Composição:** Para reutilizar a struct `Titular` em diferentes tipos de contas.
- **Divisão em Pacotes:** O código é organizado nos pacotes `clientes` e `contas`.
- **Encapsulamento:** O saldo das contas é privado e só pode ser modificado através de métodos.
- **Interfaces:** Para abstrair o comportamento das contas e promover o polimorfismo.

---

### 🚀 Como Executar

1. **Clone o repositório:**

   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   ```

2. **Navegue até a pasta do projeto:**

   ```bash
   cd seu-repositorio
   ```

3. **Execute o programa:**

   ```bash
   go run main.go
   ```

---

### 📝 Exemplos de Código

#### Structs

A `struct` `ContaCorrente` é usada para representar uma conta bancária, contendo informações do titular e o saldo.

```go
package contas

import "banco/clientes"

type ContaCorrente struct {
    Titular                    clientes.Titular
    NumeroAgencia, NumeroConta int
    saldo                      float64
}
```

#### Interfaces

A interface `verificarConta` garante que diferentes tipos de contas possam ser usadas de forma intercambiável para pagar boletos.

```go
func PagarBoleto(conta verificarConta, valorDoBoleto float64) {
    conta.Sacar(valorDoBoleto)
}

type verificarConta interface {
    Sacar(valor float64) string
}
```

---

### 📂 Estrutura do Projeto

O projeto está organizado nos seguintes pacotes:

- `main.go`: Ponto de entrada da aplicação.
- `clientes/`: Contém a definição da struct `Titular`.
- `contas/`: Contém as implementações das contas `ContaCorrente` e `ContaPoupanca`.

---
