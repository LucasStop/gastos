# Gastos e assinaturas: brief

## Objetivo
App nativo para importar extrato em CSV, categorizar despesas, listar assinaturas recorrentes e comparar com o orçamento do mês.

## Stack
SwiftUI, SwiftData, iCloud, importação de CSV (iPhone e Mac).

## Escopo do MVP
- Importar extrato em CSV
- Categorizar lançamentos
- Listar assinaturas recorrentes
- Comparar com o orçamento do mês

## Depois (v2)
- Regras de categoria aprendidas
- Linha dedicada ao gasto com IA
- Alerta de renovação

## Decisões já tomadas
- Nenhuma conexão bancária: o extrato entra por arquivo, e os dados ficam no aparelho e no iCloud.
- IA nos apps do Mac segue o padrão do Atticus (`claude -p` local com a assinatura, sem chave de API); o iPhone não executa `claude -p`.
- iOS: testar sempre em dispositivo físico antes de fechar uma tarefa.

## Marcos
- Semana 4: gastos importando o extrato do mês.

## Definição de pronto
- Gastos do mês importados.
