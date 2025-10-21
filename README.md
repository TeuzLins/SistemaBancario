🧠 Lista de Exercícios Programação Orientada a Objetos (C#)

🎯 Objetivo Geral
Desenvolver uma série de sistemas aplicando os princípios da Programação Orientada a Objetos (POO) em C#, explorando encapsulamento, propriedades, herança, polimorfismo, interfaces e gerenciamento de recursos.

🧩 Exercício 1: Sistema Bancário (Encapsulamento)
Objetivo: Desenvolver um sistema bancário aplicando o encapsulamento.  
Tarefas:
-Criar a classe `ContaBancaria` com atributos privados: `saldo`, `numeroConta`, `titular`, `transacoes`.
Implementar os métodos `Depositar`, `Sacar` e `VerExtrato`.
-Criar a classe `Transacao` para registrar movimentações.  
Princípio: Encapsulamento – proteger dados sensíveis (como saldo) e permitir modificações apenas por métodos públicos.  
Desafio: Garantir que o saldo seja manipulado apenas por métodos adequados e que as transações sejam registradas corretamente.

📦 Exercício 2: Sistema de Gestão de Produtos (Properties)
Objetivo: Criar um sistema de gestão de produtos utilizando diferentes tipos de propriedades.  
Tarefas:Implementar a classe `Produto` com propriedades autoimplementadas, propriedades com validação (preço e estoque) e propriedades calculadas (valor em estoque, status).
Criar múltiplos construtores.  
Princípio: Propriedades – encapsular dados e aplicar validações.  
Desafio: Impedir valores negativos ou inválidos em `Preço` e `Estoque`.

👔 Exercício 3: Sistema de RH (Herança)
Objetivo: Desenvolver um sistema de RH com hierarquia de classes e herança.  
Tarefas:**
- Criar a classe base `Funcionario` e as derivadas `Desenvolvedor`, `Gerente` e `Atendente`.
- Sobrescrever os métodos `CalcularSalario` e `ExibirDados`.  
Princípio: Herança – reutilizar código e especializar classes.  
**Desafio:** Implementar a sobrescrição correta e manter a coerência entre as classes.
  
💳 Exercício 4: Sistema de Pagamentos (Polimorfismo)
Objetivo: Implementar um sistema de pagamentos com polimorfismo.  
Tarefas:
- Criar a classe abstrata `Pagamento` com métodos `Processar` e `GerarRecibo`.
- Implementar subclasses para diferentes tipos de pagamento (cartão, boleto, pix).
- Criar um processador que utilize o polimorfismo para processar os pagamentos.  
Princípio: Polimorfismo – permitir que diferentes tipos de pagamento sejam processados de forma unificada.  
Desafio: Garantir o processamento genérico dos pagamentos sem condicional de tipo.

📱 Exercício 5: Sistema de Notificações (Interfaces)
Objetivo: Criar um sistema de notificações utilizando interfaces.  
Tarefas:
- Definir a interface `INotificador`.
- Implementar notificadores para email, SMS e push.
- Criar um gerenciador que envie mensagens por todos os canais.  
Princípio: Interfaces – garantir um contrato comum entre notificadores.  
Desafio: Implementar múltiplos canais e manter o sistema expansível.

---

## ☁️ Exercício 6: Sistema de Armazenamento (Interfaces vs Classes Abstratas)
Objetivo: Explorar as diferenças entre interfaces e classes abstratas.  
Tarefas:
- Criar a interface `IArmazenamento` e a classe abstrata `ArmazenamentoBase`.
- Implementar classes concretas: `ArmazenamentoLocal`, `ArmazenamentoNuvem` e `ArmazenamentoMemoria`.  
Princípio: Interfaces e Classes Abstratas – definir contratos e comportamentos comuns.  
Desafio: Identificar a melhor abordagem para cada tipo de armazenamento.

🧰 Exercício 7: Gerenciador de Recursos (IDisposable)
Objetivo: Implementar o padrão `IDisposable` para gerenciamento de recursos.  
Tarefas:
- Criar a classe `GerenciadorConexaoBD` que simula uma conexão com o banco e implementa o padrão `IDisposable`.
- Implementar métodos para executar consultas e liberar recursos.  
Princípio: IDisposable – liberar recursos corretamente após o uso.  
Desafio: Implementar o padrão completo com `Dispose(bool disposing)` e `GC.SuppressFinalize`.


🛒 Exercício 8: Projeto Integrado – Sistema de E-commerce
Objetivo: Desenvolver um sistema de e-commerce aplicando todos os conceitos anteriores.  
Tarefas:
- Criar catálogo de produtos, carrinho de compras, sistema de pagamento e notificações.
- Integrar todos os componentes de forma modular.  
Princípio: Encapsulamento, Herança, Polimorfismo e Interfaces – integração de todos os pilares da POO.  
Desafio: Garantir que os componentes funcionem em conjunto com flexibilidade e escalabilidade.

-
🏁 Conclusão
Esta lista de exercícios demonstra a aplicação prática dos pilares da Programação Orientada a Objetos em C#, proporcionando uma base sólida para o desenvolvimento de sistemas robustos, modulares e de fácil manutenção.
