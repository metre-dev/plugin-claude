---
name: auditoria
description: "Audita operações e cadastros do Metre. Usar quando o usuário perguntar \"quem cancelou\", \"quem deu desconto\", \"estornos suspeitos\", \"quem alterou o cadastro\", \"quebra de caixa\", \"auditoria\" ou \"o que a IA gravou\" no Metre.\n"
---

# Auditoria

Só leitura. Exige o acesso Auditor (ou Consultor ou Completo, que incluem parte dele).

## Ferramentas

- `guia_auditor`: papel, fontes e limites. Consultar quando houver dúvida.
- `painel_auditoria` (`data_inicio`, `data_fim`): totais de estornos, cancelamentos, descontos, acréscimos, remoções de taxa e exclusões, mais sinais de concentração por usuário.
- `alteracoes_cadastro`: quem alterou o quê, quando, e o valor antes e depois. Filtros opcionais: `entidade`, `id_registro`, `id_usuario`, `operacao`, `campo`, `limite`. Período de até 92 dias.
- Relatórios de segurança, contas, pedidos, cancelamentos, descontos, quebra e sobra de caixa, sangria e `relatorio_mudancas_chat` (o que o chat e os agentes gravaram), via `buscar_relatorio` e `executar_relatorio`.

## Regras

1. **Sinal não é prova.** Concentração de ocorrências em um usuário pode ter explicação legítima (turno, função, volume). Apresentar evidência e hipóteses, nunca acusar nem concluir fraude.
2. Mostrar sempre os números: ocorrências do usuário, total e percentual, período.
3. Para cada sinal, listar o que conferir para confirmar ou descartar.
4. Fonte `indisponivel` significa que o usuário do agente não tem permissão. Informar e seguir com as demais.
5. `alteracoes_cadastro` só enxerga usuários da empresa. Alterações feitas por rotinas ou importações, sem usuário, não aparecem. Avisar isso quando a pergunta depender delas.
6. Senha, PIN e token saem mascarados. Nunca tentar reconstituí-los.
7. Com menos de 2 usuários não há comparação possível. Dizer isso em vez de concluir "sem problemas".
