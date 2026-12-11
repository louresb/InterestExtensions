# InterestExtensions

[![Versão no NuGet](https://img.shields.io/nuget/v/InterestExtensions.svg?color=blue&label=NuGet%20Version)](https://www.nuget.org/packages/InterestExtensions)
[![Downloads no NuGet](https://img.shields.io/nuget/dt/InterestExtensions.svg?color=orange&label=NuGet%20Downloads)](https://www.nuget.org/packages/InterestExtensions)
[![CI](https://github.com/louresb/InterestExtensions/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/louresb/InterestExtensions/actions/workflows/ci.yml?query=branch%3Amain)

Métodos de extensão pequenos e sem dependências para cálculos de juros simples e compostos.

## Instalação

```powershell
dotnet add package InterestExtensions
```

## Compatibilidade

Tem como alvos .NET Standard 2.0 e .NET 8. Testado no .NET 8 e no .NET 10.

## Contrato de cálculo

- `principal` é um valor decimal não negativo.
- `interestRate` é uma taxa nominal anual não negativa expressa como fração: use `0.05m` para 5% ao ano.
- `period` é um número não negativo de anos inteiros.
- `compoundingPeriodCount` é o número total de vezes em que os juros são aplicados.
- `compoundingPeriodsPerYear` é uma frequência positiva usada para calcular a taxa periódica.
- `Yearly`, `Monthly` e `Daily` capitalizam 1, 12 e 365 vezes ao ano, respectivamente.
- A capitalização diária utiliza um ano fixo de 365 dias; não é uma convenção de contagem de dias baseada em datas.
- Os resultados são retornados sem arredondamento implícito. Escolha a escala e a regra de arredondamento em caso de empate exigidas pela sua moeda e pelo seu domínio.
- Entradas inválidas lançam `ArgumentOutOfRangeException`; cálculos fora do intervalo de `decimal` lançam `OverflowException`.

As fórmulas são:

```text
montante simples  = principal × (1 + taxa anual × anos)
taxa periódica    = taxa anual / períodos por ano
montante composto = principal × (1 + taxa periódica)^número de períodos
```

## Uso

```csharp
using InterestExtension;
using InterestExtension.Enums;

decimal principal = 1_000m;
decimal annualRate = 0.05m; // 5% ao ano
int years = 3;

decimal simpleTotal = principal.CalculateSimpleInterest(annualRate, years);
decimal simpleInterest = principal.CalculateSimpleInterestAmount(annualRate, years);

decimal annualTotal = principal.CalculateCompoundInterest(annualRate, years);
decimal annualInterest = principal.CalculateCompoundInterestAmount(annualRate, years);

decimal monthlyTotal = principal.CalculateCompoundInterest(
    annualRate,
    years,
    InterestPeriod.Monthly);

// 18 períodos de capitalização mensal, equivalentes a 18 meses.
decimal eighteenMonthTotal = principal.CalculateCompoundInterestForPeriods(
    annualRate,
    compoundingPeriodCount: 18,
    compoundingPeriodsPerYear: 12);

decimal eighteenMonthInterest = principal.CalculateCompoundInterestAmountForPeriods(
    annualRate,
    compoundingPeriodCount: 18,
    compoundingPeriodsPerYear: 12);

// O InterestExtensions não escolhe uma política de arredondamento financeiro por você.
decimal displayAmount = decimal.Round(monthlyTotal, 2, MidpointRounding.ToEven);
```

## Visão geral da API

| Método | Resultado |
| --- | --- |
| `CalculateSimpleInterest` | Principal acrescido de juros simples |
| `CalculateSimpleInterestAmount` | Apenas os juros simples |
| `CalculateCompoundInterest` | Principal acrescido de juros compostos para anos inteiros |
| `CalculateCompoundInterestAmount` | Apenas os juros compostos para anos inteiros |
| `CalculateCompoundInterestForPeriods` | Principal acrescido de juros compostos para uma quantidade de períodos e frequência personalizadas |
| `CalculateCompoundInterestAmountForPeriods` | Apenas os juros compostos para uma quantidade de períodos e frequência personalizadas |

## Escopo

O InterestExtensions fornece cálculos determinísticos de juros simples e compostos usando `decimal`. Cálculos baseados em datas e regras financeiras específicas de produtos estão intencionalmente fora do escopo.

## Contribuição

Contribuições são bem-vindas. Consulte o [guia de contribuição](https://github.com/louresb/InterestExtensions/blob/main/CONTRIBUTING.md).
