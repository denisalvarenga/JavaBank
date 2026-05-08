# 🏦 JavaBank - Sistema Bancário Digital

Sistema bancário digital desenvolvido em Java com foco em Programação Orientada a Objetos, Interfaces, Polimorfismo e organização em camadas.

O projeto simula operações bancárias reais como depósitos, saques, transferências, rendimentos, tributação e geração de extratos no terminal.

---

# 📋 Objetivo

Aplicar conceitos fundamentais de Java e POO através da construção de um sistema bancário modular e escalável.

---

# 🚀 Funcionalidades

## ✅ Contas Bancárias
- Conta Corrente
- Conta Poupança
- Conta Investimento

## ✅ Operações Financeiras
- Depósito
- Saque
- Transferência entre contas
- Aplicação de rendimento
- Cobrança de tarifa mensal
- Cálculo de impostos

## ✅ Sistema
- Histórico completo de movimentações
- Geração de extratos formatados
- Relatórios bancários
- Polimorfismo com interfaces
- Uso de `instanceof`
- Organização em pacotes

---

# 🧠 Conceitos Aplicados

- Programação Orientada a Objetos (POO)
- Interfaces
- Implementação múltipla
- Classes abstratas
- Encapsulamento
- Polimorfismo
- Herança
- ArrayList
- Organização em camadas
- Boas práticas de Clean Code

---

# 🏗️ Estrutura do Projeto

```text
src/
└── br/
    └── com/
        └── javabank/
            ├── interfaces/
            │   ├── Movimentavel.java
            │   ├── Transferivel.java
            │   ├── Rendavel.java
            │   ├── Tributavel.java
            │   └── Exportavel.java
            │
            ├── modelo/
            │   ├── Conta.java
            │   ├── ContaCorrente.java
            │   ├── ContaPoupanca.java
            │   └── ContaInvestimento.java
            │
            ├── sistema/
            │   └── Banco.java
            │
            └── principal/
                └── JavaBank.java
💡 Interfaces do Sistema
Interface	Responsabilidade
Movimentavel	Depósitos, saques e saldo
Transferivel	Transferências entre contas
Rendavel	Aplicação de rendimento
Tributavel	Tarifas e impostos
Exportavel	Geração de extratos e resumos
🏦 Tipos de Conta
ContaCorrente
Permite limite de crédito
Possui tarifa mensal
Pode realizar transferências
Calcula IOF
ContaPoupanca
Aplica rendimento automático
Não permite saldo negativo
ContaInvestimento
Possui rendimento
Calcula imposto sobre lucro
Permite diferentes tipos de investimento
🔥 Exemplo de Execução
=== ABERTURA DE CONTAS ===
✓ Conta Corrente aberta: 1001-0
✓ Conta Poupança aberta: 2001-0
✓ Conta Investimento aberta: 3001-0

=== MOVIMENTAÇÕES ===
💰 Depósito realizado
💸 Saque realizado
🔁 Transferência concluída

=== RENDIMENTOS ===
📈 Rendimento aplicado

=== EXTRATOS ===
Extrato gerado com sucesso
🧪 Conceitos Demonstrados
Polimorfismo com Interfaces
ArrayList<Exportavel> exportaveis = new ArrayList<>();
Uso de instanceof
if (conta instanceof Tributavel)
Classe Abstrata
public abstract class Conta
📚 Tecnologias Utilizadas
Java
IntelliJ IDEA
Programação Orientada a Objetos
Java Collections Framework
🎯 Aprendizados

Este projeto reforça conceitos importantes como:

Separação de responsabilidades
Reutilização de código
Contratos com interfaces
Modelagem orientada a objetos
Estruturação profissional de projetos Java
👨‍💻 Autor

Desenvolvido para prática de Java e arquitetura orientada a objetos.
