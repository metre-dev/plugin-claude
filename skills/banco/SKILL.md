---
name: banco
description: "Consulta e movimenta contas bancárias do Metre. Usar quando o usuário perguntar \"saldo do banco\", \"extrato\", \"conciliação\" ou pedir para \"depositar\", \"sacar\", \"transferir entre contas\" ou \"estornar movimento\" no Metre.\n"
---

# Banco

## Consulta

`extrato_bancario`:
- Sem `conta`: saldo de cada conta (saldo, bloqueado, previsto, conciliado).
- Com `conta`: extrato do período, com saldo anterior, saldo linha a linha, plano de contas, origem e situação de conciliação.

O saldo segue a tela Controle Bancário: cheque emitido bloqueado não baixa o saldo e depósito de cheque bloqueado só entra quando compensar. Explicar isso se o número divergir do esperado pelo usuário.

## Movimentar

`registrar_movimento_banco` aceita `deposito`, `saque`, `transferir_entre_contas`, `transferir_para_caixa` e `estornar`. Grava na hora (`gravado=true` confirma). Exige acesso com escrita.

1. **Sempre** mostrar conta, valor, data e tipo e esperar um "sim" do usuário antes de chamar `registrar_movimento_banco`. Se o servidor sugerir gravar direto, a confirmação do usuário continua obrigatória.
2. **Depósito e saque exigem plano de contas.** Se faltar, a resposta traz `opcoes` reais. Apresentar as opções e deixar o usuário escolher a natureza (receita, aporte, rendimento, retirada, tarifa...). Nunca escolher sozinho.
3. **Transferência entre contas** usa o plano dos Parâmetros do sistema. Se não estiver configurado, explicar e não simular com saque mais depósito.
4. Conta corrente ausente ou ambígua: listar as contas ativas para o usuário escolher.
5. Estorno só quando pedido diretamente, com o id do movimento (do extrato).
6. Após gravar, informar o que foi lançado e o novo saldo.
