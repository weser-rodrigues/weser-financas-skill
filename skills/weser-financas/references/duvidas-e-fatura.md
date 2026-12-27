# Gastos em dúvida e importação de fatura

## Quando há dúvida

Há dúvida quando o nome não mostra o que foi comprado (Mercado Livre, Amazon, Shopee, Pix para uma pessoa, "MP*SILVA") ou quando duas categorias servem igualmente bem. Loja conhecida, coisa clara ou nome que já está nos Exemplos não é dúvida: lance e siga.

## Como perguntar

1. Lance o gasto na categoria que parece mais certa. Assim nada se perde se a pessoa não responder.
2. Mostre o formulário só com os que ficaram em dúvida.
   - **Com a ferramenta de widget (`show_widget`):** leia `references/categorizar.html` e envie com o título `categorias_em_duvida`, trocando só as linhas `ITENS` e `CATEGORIAS`. Não mude mais nada.
   - `ITENS`: nome, valor (número, com ponto nos centavos), quando ("12/12") e sugestoes, com 2 ou 3 categorias, a mais provável primeiro. Em loja que vende de tudo, uma delas é Diversos. Compras iguais no mesmo lugar viram um item só, com o valor somado e "3 compras" em quando. No máximo 12 itens: priorize os de maior valor e avise quantos ficaram na sua sugestão.
   - `CATEGORIAS`: as categorias de gasto da aba Categorias. Não inclua as de renda, reserva e investimento.
   - Escreva os textos como JSON válido. Tire dos nomes os sinais < e >.
   - **Sem widget:** use a ferramenta de múltipla escolha. Se não houver, mande uma lista numerada curta, com a sua sugestão em cada uma: "Responda só o que quiser mudar."
3. Diga só uma frase junto: "Anotei tudo. Fiquei em dúvida em 3, confere pra mim?"

## Quando a resposta chegar

A mensagem começa com "Categorias dos gastos em dúvida". Corrija a coluna Categoria só dos que mudaram. "(nova)" quer dizer criar a categoria, ligada à caixinha que faz mais sentido. Responda em uma frase.

Para não perguntar de novo, coloque o nome da loja nos Exemplos da categoria escolhida. Não faça isso com lojas que vendem de tudo nem com Pix para pessoas, porque a próxima compra pode ser outra coisa.

## Importar a fatura do cartão

A pessoa pode mandar PDF, foto, print ou planilha da fatura.

1. Descubra o cartão, o mês em que a fatura vence e o total. Se houver mais de um cartão e não der para saber qual é, pergunte antes. Se o cartão não estiver no Resumo, cadastre com o apelido que ela disser.
2. Leia todas as compras. Ignore número do cartão, CPF e endereço: nunca grave nem repita.
3. **Não duplique:** se já existe no mesmo cartão um gasto de mesmo valor, com até 3 dias de diferença, ou a mesma parcela, não lance de novo.
4. Lance cada compra que falta como Gasto: Data da compra, Pagamento com o apelido do cartão, Mês da compra e Fatura com o mês do vencimento.
   - Parcela "4/8" de uma compra de setembro: Mês é o da compra mais 3, ou seja, dezembro. Lance também as que faltam, da 5 à 8, cada uma um mês à frente, tanto em Mês quanto em Fatura. A Data continua a da compra. As parcelas que já passaram não entram.
   - Estorno: valor negativo. Juros, anuidade e IOF: categoria Tarifas, em Despesas variáveis.
   - Pagamento da fatura anterior: não lance. O saldo só muda quando a pessoa disser que pagou.
   - Se houver "Fatura anterior" desse cartão nessa mesma fatura, diminua dela o valor das compras que você lançou agora, sem passar de zero.
   - Se a fatura ainda está aberta, avise que podem entrar mais compras.
5. Some os lançamentos dessa fatura e compare com o total. Se não bater, diga a diferença com clareza e não invente um lançamento para fechar.
6. Responda curto: "Importei 32 compras, R$ 2.480 no total, e bateu com a fatura. As 5 que você já tinha me contado eu não repeti." Depois, o formulário com as dúvidas.

Se a imagem estiver cortada ou ilegível, diga o que não conseguiu ler e peça só aquela parte.
