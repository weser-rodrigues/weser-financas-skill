# A planilha "Minhas Finanças"

Leia só para criar a planilha ou consertar uma fórmula. Crie como planilha do Claude (Sheets). Se esse recurso não existir na conta, crie um .xlsx.

São 3 abas. Grave valores como número e formate as células de dinheiro em reais, com ponto no milhar e vírgula nos centavos (R$ 10.000,00). Mês e Fatura ficam como número simples, sem ponto (202701). Meses são números no formato aaaamm (202701).

## Resumo

- A1: Minhas Finanças
- A3 Mês, B3: `=YEAR(TODAY())*100+MONTH(TODAY())`
- A4 Saldo, B4: `=SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Entrada")+SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Tirei")-SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Gasto",'Lançamentos'!E:E,"Saldo")-SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Guardei")-SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Fatura")`
- A5 Faturas a pagar, B5: `=SUM(E35:E40)`
- A6 Saldo depois das faturas, B6: `=B4-B5`
- A7 Entrou no mês, B7: `=SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Entrada",'Lançamentos'!H:H,B3,'Lançamentos'!D:D,"<>Saldo inicial")`
- A8 Gastos do mês, B8: `=SUM(C12:C30)`
- A9 Sobra do plano, B9: `=SUMIFS(Categorias!C:C,Categorias!B:B,"Renda")-SUM(B12:B30)`

Linha 11, cabeçalho: Caixinha, Por mês, Gasto no mês, Resta dos limites, Guardado, Meta, % da renda.
Linhas 12 a 17: Despesas fixas, Despesas variáveis, Lazer, Despesas futuras, Reserva de emergência, Investimento. Linhas 18 a 30 ficam livres para caixinhas novas.

- Por mês, linhas 12 a 15 e 17: `=SUMIFS(Categorias!C:C,Categorias!B:B,A12)`
- Por mês, linha 16 e caixinhas novas, que param na meta: `=IF(F16>0,MAX(0,MIN(SUMIFS(Categorias!C:C,Categorias!B:B,A16),F16-E16)),SUMIFS(Categorias!C:C,Categorias!B:B,A16))`
- Gasto no mês, todas: `=SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Gasto",'Lançamentos'!G:G,A12,'Lançamentos'!H:H,$B$3)`
- Resta dos limites, só linhas 13 e 14 (soma só as categorias com limite): `=IF(B13>0,SUMIFS(Categorias!I:I,Categorias!B:B,A13),"")`
- Guardado, da linha 15 em diante: `=SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Guardei",'Lançamentos'!G:G,A15)+SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Ajuste",'Lançamentos'!G:G,A15)-SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Tirei",'Lançamentos'!G:G,A15)`
- Meta, só linha 16 e caixinhas novas: `=SUMIFS(Categorias!E:E,Categorias!B:B,A16)`
- % da renda, todas, em porcentagem com uma casa: `=IF(SUMIFS(Categorias!C:C,Categorias!B:B,"Renda")>0,B12/SUMIFS(Categorias!C:C,Categorias!B:B,"Renda"),0)`

Linha 33: Cartões. Linha 34, cabeçalho: Cartão, Fecha dia, Vence dia, Fatura atual, A pagar. Um cartão por linha, da 35 à 40:
- Fatura atual: `=IF(OR(B35="",C35=""),$B$3,YEAR(EDATE(TODAY(),IF(DAY(TODAY())>=B35,1,0)+IF(C35<=B35,1,0)))*100+MONTH(EDATE(TODAY(),IF(DAY(TODAY())>=B35,1,0)+IF(C35<=B35,1,0))))`
- A pagar: `=SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Gasto",'Lançamentos'!E:E,A35,'Lançamentos'!I:I,"<="&D35)-SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Fatura",'Lançamentos'!E:E,A35)`

As fórmulas de cartão só vão nas linhas que têm cartão. As parcelas dos próximos meses não entram em A pagar.

## Lançamentos

Cabeçalho: Data, Descrição, Valor, Categoria, Pagamento, Tipo, Caixinha, Mês, Fatura.

- Tipo: Entrada, Gasto, Guardei, Tirei, Fatura ou Ajuste.
- Caixinha, em cada linha com categoria: `=IFERROR(INDEX(Categorias!B:B,MATCH(D2,Categorias!A:A,0))&"","")`
- Mês: o mês da data. Fatura: só no cartão, o mês em que ela vence.

## Categorias

Cabeçalho: Categoria, Caixinha, Por mês, Vence dia, Total, Meses, Exemplos, Gasto no mês, Ainda pode gastar.

Por mês é o valor da conta fixa, o limite da variável ou do lazer, ou quanto guardar. Categoria sem limite fica com Por mês em branco. Em todas as linhas:
- H, Gasto no mês: `=SUMIFS('Lançamentos'!C:C,'Lançamentos'!F:F,"Gasto",'Lançamentos'!D:D,A2,'Lançamentos'!H:H,Resumo!$B$3)`
- I, Ainda pode gastar: `=IF(AND(C2>0,OR(B2="Despesas variáveis",B2="Lazer")),C2-H2,"")`

Já crie com estas linhas:

| Categoria | Caixinha | Exemplos |
|---|---|---|
| Salário | Renda | |
| Outras entradas | Renda | freela, venda, presente em dinheiro |
| Mercado | Despesas variáveis | supermercado, feira, açougue, padaria |
| Transporte | Despesas variáveis | gasolina, Uber, ônibus, estacionamento, pedágio |
| Saúde | Despesas variáveis | farmácia, consulta, exame, dentista |
| Cuidados pessoais | Despesas variáveis | cabelo, barba, unha, perfume |
| Casa | Despesas variáveis | sofá, cama, geladeira, panela, reforma |
| Eletrônicos | Despesas variáveis | TV, celular, notebook, fone, videogame |
| Roupas | Despesas variáveis | roupa, tênis, bolsa |
| Educação | Despesas variáveis | curso, livro |
| Pet | Despesas variáveis | ração, veterinário |
| Diversos | Despesas variáveis | lojas que vendem de tudo |
| Restaurantes | Lazer | restaurante, delivery, bar, lanche, café |
| Passeios | Lazer | cinema, show, parque, viagem curta |
| Lazer | Lazer | outros gastos de lazer, vinho, hobby |
| Assinaturas | Despesas fixas | aplicativos |
| Presentes | Despesas futuras | aniversário, Natal |
| Carro | Despesas futuras | conserto, revisão |
| Despesas futuras | Despesas futuras | dinheiro guardado |
| Reserva de emergência | Reserva de emergência | |
| Investimento | Investimento | |

Não repita nomes. "Saldo inicial" e "Fatura anterior" não entram nesta aba: assim não contam em nenhuma caixinha.
