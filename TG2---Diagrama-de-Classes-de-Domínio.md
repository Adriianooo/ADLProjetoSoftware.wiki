
> Observações:
> 
> - Como não vimos generalização ainda, não especificamos a função do funcionário, incluindo chefs, cozinheiros, atendentes, garçons, etc. Por isso, colocamos uma função ‘aplicarFuncao()’, que é mais genérica, mas que deveria existir especialmente em uma classe hierárquica.
> - Colocamos arbitrariamente um limite de 5 fornecedores para o estabelecimento.
> - Nomeamos a classe como “Estabelecimento” ao invés de “Restaurante”, porque, no caso do nosso delivery, o objetivo é criar um aplicativo para um restaurante específico, e não vários. Ter uma classe “Restaurante” implicaria que existem outras instâncias diferentes de objetos desse tipo, algo que não é verdade no nosso projeto.
> - Fizemos a classe “Pedido” como uma classe associativa, visto que é algo que nasce da associação entre o consumidor e o estabelecimento.
> - Como dito nos outros arquivos do trabalho, adotamos os entregadores vindos de uma empresa terceirizada, prática comum em serviços assim. Portanto, não os colocamos na mesma classe “Funcionario”.