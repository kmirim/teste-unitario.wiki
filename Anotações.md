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
