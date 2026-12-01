# PRD — Gastos e Assinaturas

App SwiftUI para iPhone e Mac que importa extratos em CSV, categoriza gastos, lista assinaturas e compara com o orçamento do mês.

## Problem Statement
Acompanhar gastos mensais e assinaturas recorrentes sem conectar contas bancárias a serviços pagos exige organizar extratos manualmente.

## Solution
App nativo em SwiftUI (iPhone e Mac) com SwiftData e iCloud que importa extrato em CSV, categoriza despesas, lista assinaturas recorrentes e compara com o orçamento do mês.

## User Stories
Cada história tem critério de aceite, que vira teste (ver [TESTING.md](TESTING.md), seção Rastreabilidade).
Se a história envolve tela, ela aparece em [../design/telas.md](../design/telas.md).

| ID | História | Critério de aceite (dado / quando / então) |
|---|---|---|
| US-01 | Como <papel>, quero <ação>, para <benefício> | Dado <contexto>, quando <ação>, então <resultado> |

## Implementation Decisions
- Plataforma e stack: iOS 17+, macOS 14+, SwiftUI, SwiftData, iCloud, CSV import
- Partes do sistema: ver [ARCHITECTURE.md](ARCHITECTURE.md).
- Decisões técnicas e de produto: ver [decisoes.md](decisoes.md).

## Design Decisions
- Design system: [../DESIGN.md](../DESIGN.md). Telas e aprovação: [../design/telas.md](../design/telas.md).
- <PREENCHER: decisões de experiência: plataforma, tema claro/escuro, idiomas>

## Testing Decisions
- Estratégia e matriz por parte: [TESTING.md](TESTING.md).
- <PREENCHER: o que torna um bom teste aqui, módulos que merecem teste mais pesado>

## Out of Scope
- Conexão bancária, regras de categoria aprendidas (v2), linha dedicada ao gasto com IA (v2), alerta de renovação (v2).

## Further Notes
- Marco: Semana 4 — gastos importando o extrato do mês. Pronto quando: gastos do mês importados.
