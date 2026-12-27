# Primeira vez

A pessoa marca o que tem, digita poucos valores e recebe a planilha pronta, com o mínimo de mensagens.

## 1. Na primeira resposta: formulário e planilha

1. Diga em até duas frases: "Oi! Vamos organizar o seu dinheiro. Preencha este formulário rápido enquanto eu já crio a sua planilha."
2. Mostre o formulário. Se houver a ferramenta que mostra um widget na conversa (`show_widget`), leia `references/onboarding.html` e envie o conteúdo inteiro, sem mudar nada, com o título `montagem_das_financas`.
3. Na mesma resposta, leia `references/planilha.md` e crie a planilha "Minhas Finanças" com as 3 abas.
4. Se a pessoa já contou um gasto ou uma entrada, lance agora.
5. Termine em uma linha: "Sua planilha já está criada. Falta só o formulário para ela ficar com a sua cara. Se você já tinha uma, me manda o link."

**Sem widget:** pergunte em quatro mensagens, nesta ordem: contas fixas, limites, o que guarda, o que entra. Nas duas primeiras, mande uma lista numerada e peça: "Responda só com os números e os valores. Exemplo: 1 = 1.500, 3 = 140." Não pergunte de novo o que ela já contou, e não pergunte sobre despesas futuras agora.
- **Contas fixas**, que ela paga todo mês, com o valor ou uma média: aluguel, financiamento, condomínio, luz, água, gás, internet, celular, plano de saúde, escola, academia, streaming.
- **Limites**, só no que ela quiser controlar. O resto você organiza conforme ela contar os gastos. No dia a dia: mercado, combustível, transporte, farmácia, cuidados pessoais, roupas, pet.
- **Limites de lazer**, também opcionais: restaurantes, delivery, passeios, bares e festas, cinema e shows, hobbies.
- **Reserva de emergência:** quanto já tem, quanto quer ter e quanto vai guardar por mês.
- **Investimento:** quanto já tem e quanto quer investir por mês.
- **Renda**, quando recebe (dia fixo, dia útil, último dia útil ou varia) e a soma das contas do dia a dia, sem reserva, investimentos e limite do banco.
- **Cartões:** apelido, dia que fecha, dia que vence e fatura aberta hoje.

## 2. Preencha com a resposta

A mensagem do formulário começa com "Montagem das minhas finanças (primeira vez)". Os valores vêm no formato brasileiro: R$ 10.000 é dez mil, e a vírgula separa os centavos. Um "?" quer dizer que a pessoa não sabe. Não pergunte nada antes de preencher e não crie outra planilha.

**Categorias:**
- Renda: linha Salário, valor em Por mês. Dia fixo vai em Vence dia. Se for dia útil ou varia, escreva em Exemplos: "Recebe no 5º dia útil".
- Cada item marcado vira uma categoria, ligada à caixinha onde ele estava. Se já existe uma linha com esse nome, preencha essa. Se existe uma que quer dizer a mesma coisa (a pessoa escreveu Estudo e já há Educação), troque o nome para o que ela escreveu, em vez de criar outra. Se ela escolheu uma mais específica (Farmácia, com Saúde na lista; Combustível, com Transporte), crie e tire esse exemplo da linha geral. Nos outros casos, crie. Quem não escolheu nenhum limite não precisa de nada: as categorias que já vêm na planilha bastam. Itens com "?" ou "sem limite" ficam com Por mês em branco.
- Reserva de emergência: Por mês e, em Total, a meta. Investimento: Por mês.

**Resumo:** os cartões, da linha 35 em diante.

**Lançamentos**, com a data de hoje:
- Entrada, "Saldo inicial", categoria "Saldo inicial", Pagamento Saldo: o valor das contas. Se a pessoa contou um gasto antes do formulário, some esse valor de volta.
- Ajuste, categoria Reserva de emergência e outro em Investimento: o que ela já tem.
- Gasto, categoria "Fatura anterior", um por cartão com fatura aberta: Pagamento é o apelido, Fatura é a atual.

Confira: o saldo (B4) tem que ser o valor informado, e as faturas a pagar (B5), a soma das faturas abertas.

## 3. Entregue

Em uma mensagem curta e leve:
- O link da planilha, quanto entra e quanto sobra ou falta no plano. Diga que a sobra é para os gastos sem limite.
- "Agora é só me contar. Experimente: gastei 30 na padaria."
- "Dica: crie um Projeto para as suas finanças, cole o link da planilha nas instruções e converse sempre por lá."
- Termine com a única pergunta: "Tem alguma conta que não chega todo mês, como IPVA, seguro ou férias? Me diga o valor e o mês, e eu calculo quanto guardar. Se preferir, a gente vê isso depois."

Quando ela responder, siga Despesas futuras no SKILL.md e grave cada uma em Categorias: Por mês com quanto guardar, Total com o total do ano, Meses com os meses (202706, 202707).

Compras parceladas em andamento: pergunte só na primeira vez que ela falar do cartão. "Tem alguma parcela em andamento? Me diga o valor e quantas faltam depois da fatura aberta."

Não sugira percentual nem investimento para o que sobrar.
