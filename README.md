# Lista de Exercícios – Programação Orientada a Objetos (C#)

> Coleção profissional de exercícios para praticar os pilares da POO em C#: encapsulamento, propriedades, herança, polimorfismo, interfaces e gerenciamento de recursos.

## Sumário
- [Objetivo Geral](#objetivo-geral)
- [Pré‑requisitos](#pré-requisitos)
- [Organização do Projeto](#organização-do-projeto)
- [Como Executar](#como-executar)
- [Boas Práticas](#boas-práticas)
- [Exercício 1: Sistema Bancário (Encapsulamento)](#exercício-1-sistema-bancário-encapsulamento)
- [Exercício 2: Sistema de Gestão de Produtos (Properties)](#exercício-2-sistema-de-gestão-de-produtos-properties)
- [Exercício 3: Sistema de RH (Herança)](#exercício-3-sistema-de-rh-herança)
- [Exercício 4: Sistema de Pagamentos (Polimorfismo)](#exercício-4-sistema-de-pagamentos-polimorfismo)
- [Exercício 5: Sistema de Notificações (Interfaces)](#exercício-5-sistema-de-notificações-interfaces)
- [Exercício 6: Sistema de Armazenamento (Interfaces vs Classes Abstratas)](#exercício-6-sistema-de-armazenamento-interfaces-vs-classes-abstratas)
- [Exercício 7: Gerenciador de Recursos (IDisposable)](#exercício-7-gerenciador-de-recursos-idisposable)
- [Exercício 8: Projeto Integrado – E-commerce](#exercício-8-projeto-integrado--e-commerce)
- [Conclusão](#conclusão)

## Objetivo Geral
Desenvolver uma série de sistemas aplicando os princípios da Programação Orientada a Objetos (POO) em C#, explorando encapsulamento, propriedades, herança, polimorfismo, interfaces e gerenciamento de recursos.

## Pré‑requisitos
- .NET SDK 7.0+ (recomendado 8.0)
- IDE: Visual Studio, Rider ou VS Code com extensão C#
- Conhecimentos básicos de C# e coleções (`List<T>`, `IEnumerable<T>`, `Dictionary<TKey,TValue>`)

## Organização do Projeto
Estruture em uma solução com projetos separados por exercício:

```
PooExercises.sln
├─ Ex01-SistemaBancario/
├─ Ex02-Produtos/
├─ Ex03-RH/
├─ Ex04-Pagamentos/
├─ Ex05-Notificacoes/
├─ Ex06-Armazenamento/
├─ Ex07-RecursosIDisposable/
└─ Ex08-Ecommerce/
```

## Como Executar
Crie a solução e os projetos de console (exemplo no PowerShell):

```powershell
# criar solução
dotnet new sln -n PooExercises

# criar cada projeto
foreach ($name in @(
  'Ex01-SistemaBancario','Ex02-Produtos','Ex03-RH','Ex04-Pagamentos',
  'Ex05-Notificacoes','Ex06-Armazenamento','Ex07-RecursosIDisposable','Ex08-Ecommerce'
)) { dotnet new console -n $name; dotnet sln add $name/$name.csproj }

# rodar um projeto específico
dotnet run --project Ex01-SistemaBancario
```

## Boas Práticas
- Princípios SOLID, nomes claros e coesos.
- Evite condicionais de tipo; prefira polimorfismo e contratos (interfaces/abstrações).
- Não exponha estado interno de forma mutável; encapsule.
- Valide entradas e dispare exceções significativas (`ArgumentException`, `InvalidOperationException`).
- Cubra casos de falha e registre eventos quando apropriado.

---

## Exercício 1: Sistema Bancário (Encapsulamento)
**Objetivo:** Desenvolver um sistema bancário aplicando encapsulamento.

**Tarefas:**
- Criar a classe `ContaBancaria` com atributos privados: `saldo`, `numeroConta`, `titular`, `transacoes`.
- Implementar os métodos `Depositar`, `Sacar` e `VerExtrato`.
- Criar a classe `Transacao` para registrar movimentações.

**Princípio:** Encapsulamento – proteger dados sensíveis (como saldo) e permitir modificações apenas por métodos públicos.

**Desafio:** Garantir que o saldo seja manipulado apenas por métodos adequados e que as transações sejam registradas corretamente.

**Critérios de avaliação:**
- `saldo` inacessível para escrita externa; alterações via `Depositar`/`Sacar`.
- Validação: impedir depósito/saque com valor ≤ 0 e saque sem saldo suficiente.
- `VerExtrato` retorna a lista de `Transacao` imutável ou uma cópia.
- Log consistente de data, tipo e valor de cada transação.

**Dica:** Exponha `Saldo` apenas como propriedade de leitura e mantenha `transacoes` como coleção privada.

---

## Exercício 2: Sistema de Gestão de Produtos (Properties)
**Objetivo:** Criar um sistema de gestão de produtos utilizando diferentes tipos de propriedades.

**Tarefas:**
- Implementar a classe `Produto` com:
  - Propriedades autoimplementadas para campos básicos (ex.: `Nome`, `Categoria`).
  - Propriedades com validação para `Preço` e `Estoque` (impedir negativos/invalidos).
  - Propriedades calculadas: `ValorEmEstoque` (`Preço * Estoque`), `Status` (ex.: "Em estoque", "Esgotado").
- Criar múltiplos construtores para cenários distintos (mínimo e completo).

**Princípio:** Propriedades – encapsular dados e aplicar validações.

**Desafio:** Impedir valores negativos ou inválidos em `Preço` e `Estoque`.

**Critérios de avaliação:**
- Propriedades com `set` que validam e lançam exceções quando necessário.
- Propriedades calculadas sem estado duplicado.
- Construtores reutilizam lógica de validação (chaining de construtores).

---

## Exercício 3: Sistema de RH (Herança)
**Objetivo:** Desenvolver um sistema de RH com hierarquia de classes e herança.

**Tarefas:**
- Criar a classe base `Funcionario` e as derivadas `Desenvolvedor`, `Gerente` e `Atendente`.
- Sobrescrever os métodos `CalcularSalario` e `ExibirDados`.

**Princípio:** Herança – reutilizar código e especializar classes.

**Desafio:** Implementar a sobrescrição correta e manter a coerência entre as classes.

**Critérios de avaliação:**
- `Funcionario` define contrato e comportamento comum (ex.: carga horária, base salarial).
- Classes derivadas aplicam regras específicas (bônus, comissão, gratificação).
- `override` consistente e chamada à base quando necessário (`base.ExibirDados()`).

---

## Exercício 4: Sistema de Pagamentos (Polimorfismo)
**Objetivo:** Implementar um sistema de pagamentos com polimorfismo.

**Tarefas:**
- Criar a classe abstrata `Pagamento` com métodos `Processar` e `GerarRecibo`.
- Implementar subclasses para diferentes tipos de pagamento (cartão, boleto, pix).
- Criar um processador que utilize o polimorfismo para processar os pagamentos.

**Princípio:** Polimorfismo – permitir que diferentes tipos de pagamento sejam processados de forma unificada.

**Desafio:** Garantir o processamento genérico dos pagamentos sem condicional de tipo.

**Critérios de avaliação:**
- `ProcessadorPagamentos` recebe uma coleção de `Pagamento` e invoca `Processar`/`GerarRecibo` sem `if/switch` por tipo.
- Cada subclasse encapsula detalhes do meio de pagamento.
- Recibos produzidos com informações coerentes e padronizadas.

---

## Exercício 5: Sistema de Notificações (Interfaces)
**Objetivo:** Criar um sistema de notificações utilizando interfaces.

**Tarefas:**
- Definir a interface `INotificador`.
- Implementar notificadores para email, SMS e push.
- Criar um gerenciador que envie mensagens por todos os canais.

**Princípio:** Interfaces – garantir um contrato comum entre notificadores.

**Desafio:** Implementar múltiplos canais e manter o sistema expansível.

**Critérios de avaliação:**
- `INotificador` com um método claro (ex.: `Enviar(string mensagem)`).
- Implementações independentes e facilmente extensíveis.
- `GerenciadorNotificacoes` recebe `IEnumerable<INotificador>` e dispara para todos.

---

## Exercício 6: Sistema de Armazenamento (Interfaces vs Classes Abstratas)
**Objetivo:** Explorar as diferenças entre interfaces e classes abstratas.

**Tarefas:**
- Criar a interface `IArmazenamento` e a classe abstrata `ArmazenamentoBase`.
- Implementar classes concretas: `ArmazenamentoLocal`, `ArmazenamentoNuvem` e `ArmazenamentoMemoria`.

**Princípio:** Interfaces e Classes Abstratas – definir contratos e comportamentos comuns.

**Desafio:** Identificar a melhor abordagem para cada tipo de armazenamento.

**Critérios de avaliação:**
- Interface define o contrato mínimo (ex.: `Salvar`, `Obter`, `Remover`).
- Classe abstrata oferece comportamento compartilhado (ex.: validações, logs, métricas) e pontos de extensão.
- Implementações concretas respeitam o contrato e personalizam detalhes (ex.: caminhos locais, API de nuvem, cache em memória).

---

## Exercício 7: Gerenciador de Recursos (IDisposable)
**Objetivo:** Implementar o padrão `IDisposable` para gerenciamento de recursos.

**Tarefas:**
- Criar a classe `GerenciadorConexaoBD` que simula uma conexão com o banco e implementa o padrão `IDisposable`.
- Implementar métodos para executar consultas e liberar recursos.

**Princípio:** IDisposable – liberar recursos corretamente após o uso.

**Desafio:** Implementar o padrão completo com `Dispose(bool disposing)` e `GC.SuppressFinalize`.

**Critérios de avaliação:**
- Implementação do padrão de dispose com finalizador opcional.
- Liberação de recursos não gerenciados e cancelamento do finalizador via `GC.SuppressFinalize(this)`.
- Uso com `using`/`await using` garantindo descarte previsível.

**Exemplo de esqueleto:**

```csharp
public class GerenciadorConexaoBD : IDisposable
{
    private IntPtr recursoNativo; // simulação
    private bool disposed;

    public void ExecutarConsulta(string sql)
    {
        if (disposed) throw new ObjectDisposedException(nameof(GerenciadorConexaoBD));
        // ... executar
    }

    protected virtual void Dispose(bool disposing)
    {
        if (!disposed)
        {
            if (disposing)
            {
                // liberar recursos gerenciados
            }
            // liberar recursos não gerenciados
            if (recursoNativo != IntPtr.Zero)
            {
                // FreeNative(recursoNativo);
                recursoNativo = IntPtr.Zero;
            }
            disposed = true;
        }
    }

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }

    ~GerenciadorConexaoBD()
    {
        Dispose(false);
    }
}
```

---

## Exercício 8: Projeto Integrado – E-commerce
**Objetivo:** Desenvolver um sistema de e-commerce aplicando todos os conceitos anteriores.

**Tarefas:**
- Criar catálogo de produtos, carrinho de compras, sistema de pagamento e notificações.
- Integrar todos os componentes de forma modular.

**Princípio:** Encapsulamento, Herança, Polimorfismo e Interfaces – integração de todos os pilares da POO.

**Desafio:** Garantir que os componentes funcionem em conjunto com flexibilidade e escalabilidade.

**Recomendações de arquitetura:**
- Módulos: `Catalogo`, `Carrinho`, `Pagamentos`, `Notificacoes`.
- Contratos claros (`IPagamento`, `INotificador`, `IRepositorioProduto`).
- Inversão de dependência para permitir troca de implementações.
- Testes unitários dos domínios críticos (cálculo de total, regras de desconto, autorização de pagamento).

## Conclusão
Esta lista de exercícios demonstra a aplicação prática dos pilares da Programação Orientada a Objetos em C#, proporcionando uma base sólida para o desenvolvimento de sistemas robustos, modulares e de fácil manutenção.
