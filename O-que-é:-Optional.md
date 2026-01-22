- Quando dizemos “devolva um Optional.empty()”, significa que o método simulado (findByNome) vai retornar um objeto do tipo Optional sem valor dentro.

O que é Optional?
Optional é uma classe do Java que pode ou não conter um valor.
Serve para evitar NullPointerException e deixar explícito que o resultado pode ser “nada”.
O que é Optional.empty()?
É um Optional vazio, ou seja, não tem nenhum valor dentro.
Exemplo:
No contexto do seu teste
Quando você faz:

Você está dizendo:

“Quando alguém chamar findByNome com qualquer string, devolva um Optional vazio, ou seja, como se não tivesse encontrado nada no banco.”
Resumindo

O que significa retornar Optional.empty()?
Significa que, para qualquer valor pesquisado, o repositório vai agir como se não encontrou nada no banco.
Assim, você pode testar como o ExemploService se comporta quando não existe o ambiente no banco.

Optional.empty() = resultado vazio, nada encontrado.
É útil para simular situações em que o banco não retorna nenhum registro.
Se quiser, posso mostrar um exemplo prático de uso do Optional!