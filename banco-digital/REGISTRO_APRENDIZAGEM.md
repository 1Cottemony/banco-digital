# Registro de aprendizagem

Três erros que apareceram durante o laboratório, como foram resolvidos e o que eu faria diferente.

## Erro 1 — `saldo has private access in Conta`

**Quando:** ao encapsular a classe `Conta` (atributos `private`), o `App.java` antigo parou de compilar.
Também apareceu `constructor Conta cannot be applied to given types`, pois o construtor passou a exigir o número da conta.

**Como resolvi:** li a aba PROBLEMS e entendi que o compilador estava me protegendo: ninguém de fora pode mexer no saldo. Em vez de liberar o acesso, atualizei o `App` para usar o construtor e os métodos `depositar` e `sacar`, que aplicam as regras de negócio.

**O que faria diferente:** pensaria no encapsulamento desde o começo (atributos `private` e construtor que garante objeto válido), em vez de refatorar depois. Também evitaria gerar `setSaldo` automaticamente: o saldo só deve mudar por operações com regra.

## Erro 2 — `unreported exception SaldoInsuficienteException; must be caught or declared to be thrown`

**Quando:** no experimento de trocar `extends RuntimeException` por `extends Exception` na exceção de negócio.

**Como resolvi:** vi que, sendo *checked*, todo método que chama `sacar` precisaria tratar ou declarar `throws`, em cascata. Voltei para `RuntimeException` e tratei a exceção em um único ponto, no `App` (com `try/catch`), mostrando a mensagem ao usuário.

**O que faria diferente:** definiria a escolha *checked* versus *unchecked* antes de escrever o código que usa a exceção. Para violações de regra de negócio que o chamador normalmente não consegue "consertar" no meio do fluxo, uso `RuntimeException`. Também nunca escreveria um `catch (Exception e) {}` vazio, que engole o erro.

## Erro 3 — `no main manifest attribute, in banco-digital-1.0-SNAPSHOT.jar`

**Quando:** ao executar `java -jar target/banco-digital-1.0-SNAPSHOT.jar` logo depois de `mvn package`.

**Como resolvi:** o jar não informava qual classe tem o `main`. Configurei o `maven-jar-plugin` no `pom.xml` com `<mainClass>br.com.fintech.App</mainClass>`, o que grava `Main-Class` no `META-INF/MANIFEST.MF`. Depois, `mvn package` gerou um jar que roda com `java -jar`.

**O que faria diferente:** configuraria a classe principal no `pom.xml` logo ao criar o projeto, e rodaria `java -jar` já no primeiro `package`, em vez de descobrir o problema só no fim.

## Outros aprendizados

- **Teste vermelho de propósito:** ao quebrar `saldoDisponivel()` (esquecendo o limite), os testes falharam com `expected: <1500.0> but was: <1000.0>`. Ver o teste protegendo o código me convenceu do valor de escrevê-los.
- **Referências:** `Conta b = a;` não cria objeto novo; as duas variáveis apontam para o mesmo objeto no heap.
- **`hashCode` junto com `equals`:** sem os dois, o `HashSet` aceita clientes duplicados.
