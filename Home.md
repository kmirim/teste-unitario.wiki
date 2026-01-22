# Testes Unitários em Java

## O que são Testes Unitários?

Testes unitários são pequenos programas que verificam se uma parte específica do seu código (geralmente uma função ou método) está funcionando corretamente de forma isolada.  
O objetivo é garantir que cada "unidade" do sistema produza o resultado esperado para diferentes entradas.

---

## Para que servem?

- **Detectar erros cedo:** Encontrar bugs logo após escrever o código.
- **Facilitar refatoração:** Permitem mudar o código com segurança, pois avisam se algo quebrou.
- **Documentação viva:** Mostram exemplos de uso dos métodos.
- **Aumentar confiança:** Garantem que o sistema se comporta como esperado.

---

## Como funcionam?

1. **Isolamento:** Cada teste verifica apenas uma unidade de código, sem depender de outras partes do sistema.
2. **Automação:** São executados automaticamente por ferramentas como JUnit.
3. **Repetibilidade:** Podem ser rodados quantas vezes quiser, sempre com o mesmo resultado (se o código não mudar).
4. **Asserções:** Usam comandos como `assertEquals` para comparar o resultado obtido com o esperado.

---

## Exemplo simples

```java
public int soma(int a, int b) {
    return a + b;
}
```

Teste unitário para o método acima:

```java
@Test
void testSoma() {
    assertEquals(5, soma(2, 3));
}
```

---

## Boas práticas

- Teste apenas uma coisa por teste.
- Dê nomes claros aos testes.
- Use mocks para dependências externas (banco, API, arquivos).
- Rode os testes sempre que alterar o código.

---

## Ferramentas populares

- **JUnit:** Framework padrão para testes unitários em Java.
- **Mockito:** Biblioteca para criar objetos simulados (mocks).
- **AssertJ:** Biblioteca para asserções mais legíveis.

---

## Resumindo

Testes unitários são essenciais para garantir qualidade, facilitar manutenção e dar segurança para evoluir o código.  
Eles são a base de uma cultura de desenvolvimento profissional e sustentável.


## Construtor da classe ExemploService: explicação

### 1. Construtor da Classe

No Java, quando você faz:

```java
ExemploService = new ExemploService(ambienteRepository);
```

Você está chamando o **construtor** da classe `ExemploService `.  
Esse construtor é responsável por inicializar o objeto, recebendo como parâmetro o que ele precisa para funcionar (no caso, um `AmbienteRepository`).

---

### 2. Lombok e @RequiredArgsConstructor

O Lombok, com a anotação `@RequiredArgsConstructor`, gera automaticamente um construtor que recebe todos os campos `final` como parâmetro.

Ou seja, este código:

```java
@RequiredArgsConstructor
public class ExemploService {
    private final AmbienteRepository ambienteRepository;
    // ...
}
```

É equivalente a este código **sem Lombok**:

```java
public class ExemploService {
    private final AmbienteRepository ambienteRepository;

    // Construtor manual
    public ExemploService(AmbienteRepository ambienteRepository) {
        this.ambienteRepository = ambienteRepository;
    }
    // ...
}
```

---

### 3. Por que isso não aparece explicitamente?

- Por causa do Lombok, você não vê o construtor escrito manualmente, mas ele existe no bytecode.
- Sempre que uma classe tem campos `final` e usa `@RequiredArgsConstructor`, o construtor é gerado para receber esses campos.

---

### 4. Resumo

- O parâmetro `AmbienteRepository` é exigido na **criação** do objeto `ExemploService` (no construtor), não nos métodos públicos como `processaExemplo`.
- Por isso, ao criar um novo `ExemploService`, você é obrigado a passar um `AmbienteRepository`.

---

### 5. Exemplo prático sem Lombok

```java
public class ExemploService {
    private final AmbienteRepository ambienteRepository;

    // Construtor explícito
    public ExemploService(AmbienteRepository ambienteRepository) {
        this.ambienteRepository = ambienteRepository;
    }

    // ...restante do código...
}
```