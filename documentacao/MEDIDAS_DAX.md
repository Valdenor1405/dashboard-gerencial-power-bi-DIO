# Medidas DAX sugeridas

Adapte os nomes das tabelas e colunas ao modelo disponível.

```DAX
Receita Total =
SUM(Vendas[Valor_Venda])
```

```DAX
Custo Total =
SUM(Vendas[Custo])
```

```DAX
Lucro Total =
[Receita Total] - [Custo Total]
```

```DAX
Margem de Lucro =
DIVIDE([Lucro Total], [Receita Total], 0)
```

```DAX
Quantidade Vendida =
SUM(Vendas[Quantidade])
```

```DAX
Total de Pedidos =
DISTINCTCOUNT(Vendas[Pedido_ID])
```

```DAX
Ticket Médio =
DIVIDE([Receita Total], [Total de Pedidos], 0)
```

```DAX
Receita Mês Anterior =
CALCULATE(
    [Receita Total],
    DATEADD(Calendario[Data], -1, MONTH)
)
```

```DAX
Crescimento Mensal % =
DIVIDE(
    [Receita Total] - [Receita Mês Anterior],
    [Receita Mês Anterior],
    0
)
```

```DAX
Ranking de Vendedores =
RANKX(
    ALL(Vendedores[Nome]),
    [Receita Total],
    ,
    DESC,
    DENSE
)
```
