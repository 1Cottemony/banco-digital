# Banco Digital (FinBank) — Laboratório de POO em Java

Projeto Maven em **Java 21** que modela um banco digital e exercita os pilares da orientação a objetos.

## O que o projeto demonstra

| Conceito | Onde está |
|---|---|
| Classes e objetos | `Conta`, `Banco` |
| Encapsulamento | atributos `private`, saldo alterado só por `depositar` / `sacar` |
| Exceções de negócio | `SaldoInsuficienteException` (unchecked) |
| Herança e abstração | `Conta` (abstrata) → `ContaCorrente`, `ContaPoupanca` |
| Polimorfismo | fechamento mensal tratando todas as contas como `Conta` |
| Interfaces | `Tributavel` (`ContaCorrente`, `SeguroDeVida`) |
| `equals` / `hashCode` / records | `Cliente` como `record` |
| Enum, record e streams | `TipoTransacao`, `Transacao`, extrato e consultas no `Banco` |
| Repository e Strategy | pacotes `repositorio` e `servico` (`PoliticaDeTarifa`) |
| Testes automatizados | JUnit 5, incluindo dublês no `TransferenciaServiceTest` |

## Como executar

Pré-requisitos: JDK 21 e Maven 3.9+.

```bash
mvn test                                              # roda os 9 testes
mvn package                                           # gera o jar
java -jar target/banco-digital-1.0-SNAPSHOT.jar       # executa
```

## Estrutura

```
src/main/java/br/com/fintech/
├── App.java, Banco.java, Conta*.java, Cliente.java, ...
├── repositorio/   ContaRepository, ContaRepositoryEmMemoria
└── servico/       PoliticaDeTarifa, TarifaPercentual, TransferenciaService
src/test/java/br/com/fintech/
├── AppTest.java, ContaCorrenteTest.java
└── servico/TransferenciaServiceTest.java
```
