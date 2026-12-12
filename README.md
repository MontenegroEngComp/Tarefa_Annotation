# Anotação Tabela

Atividade do curso Desenvolvedor Back-End Java (EBAC), Módulo 18: uma anotação Java chamada `Tabela`, que recebe um único valor, o nome da tabela do banco de dados em que os objetos de uma classe seriam salvos.

**Autora:** Clarisse Montenegro

## Objetivo

Criar uma anotação própria e usá-la em classes. A anotação **não cria tabela nem acessa banco de dados**: ela só guarda uma informação sobre a classe, que outro código pode ler depois. A mesma ideia aparece na JPA, com a anotação `@Table`.

## A anotação

```java
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface Tabela {
    String value();
}
```

O código completo está em [Tabela.java](src/anotacao/Tabela.java).

### Por que cada meta-anotação

| Meta-anotação | Valor | Motivo |
|---|---|---|
| `@Documented` | Nenhum | Mostra a anotação no Javadoc das classes que a usam |
| `@Retention` | `RetentionPolicy.RUNTIME` | Mantém a anotação disponível com o programa em execução. Sem isso, o padrão é `CLASS`, e ela não poderia ser lida nesse momento |
| `@Target` | `ElementType.TYPE` | Permite o uso só em tipos, como classes. Um atributo ou um método não representa uma tabela |

### Por que o elemento se chama `value`

`value` é um nome especial: quando ele é o único elemento informado, o nome pode ser omitido. Por isso `@Tabela("tb_cliente")` e `@Tabela(value = "tb_cliente")` têm o mesmo efeito.

O elemento não tem `default`. Assim, quem usa a anotação é obrigado a informar o nome da tabela.

## Exemplos de uso

| Classe | Anotação | Forma |
|---|---|---|
| [Cliente](src/anotacao/Cliente.java) | `@Tabela("tb_cliente")` | Curta |
| [Produto](src/anotacao/Produto.java) | `@Tabela(value = "tb_produto")` | Completa |

```mermaid
classDiagram
    class Tabela {
        <<annotation>>
        +value() String
    }
    class Cliente {
        -String nome
        -String cpf
    }
    class Produto {
        -String codigo
        -String nome
    }
    Cliente ..> Tabela : tb_cliente
    Produto ..> Tabela : tb_produto
```

## Ambiente

| Item | Versão |
|---|---|
| Java (JDK) | 11 ou superior |
| JDK usado nos testes | 21.0.13, com o código compilado também em modo de compatibilidade com o Java 11 (`--release 11`) |

O projeto usa só a biblioteca padrão do Java. Não há dependências para instalar.

## Instalação

```powershell
git clone https://github.com/MontenegroEngComp/Tarefa_Annotation.git
cd Tarefa_Annotation
```

## Como verificar

O projeto não tem um método `main`: o resultado é a anotação e o seu uso nas classes. Na raiz do projeto, compile:

```powershell
javac -encoding UTF-8 -d out src/anotacao/*.java
```

A compilação sem erros mostra que a anotação foi usada corretamente. A pasta `out/` fica fora do Git.

Para ver a anotação gravada na classe compilada, use o `javap`, que vem com o JDK:

```powershell
javap -v -cp out anotacao.Cliente
```

O fim da saída mostra o nome da tabela. `RuntimeVisibleAnnotations` indica que a anotação está disponível durante a execução:

```text
RuntimeVisibleAnnotations:
  0: #25(#26=s#27)
    anotacao.Tabela(
      value="tb_cliente"
    )
```

## O que o compilador recusa

Cada uso incorreto abaixo foi testado e não compila. O texto do erro é o do `javac` 21 e pode mudar em outras versões ou no VS Code.

| Uso | Erro | Motivo |
|---|---|---|
| `@Tabela` sem valor | `annotation @Tabela is missing a default value for the element 'value'` | O nome da tabela é obrigatório |
| `@Tabela(10)` | `incompatible types: int cannot be converted to String` | O nome da tabela é um texto |
| `@Tabela("x")` em um atributo | `annotation interface not applicable to this kind of declaration` | O `@Target` só permite tipos |

## Limites do projeto

- A anotação guarda o nome da tabela, mas nenhum código do projeto usa esse valor.
- O compilador confere se o valor é um texto, e não se é um nome de tabela válido: `@Tabela("")` também compila.
