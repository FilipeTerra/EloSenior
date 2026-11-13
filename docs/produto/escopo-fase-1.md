# Escopo da Fase 1: app de um aparelho, sem backend

Decisão do dono do produto (2026-11-13): primeiro fechar o design e o comportamento do app. Só depois escrever o código. Nesta fase não há servidor nem login.

## O que significa "sem backend"

- O app guarda tudo no próprio aparelho e funciona sem internet.
- Lembretes de medicamento e de compromissos são **notificações locais reais**.
- Não há login, convite nem papéis. Existe um único usuário com acesso total.
- A **colaboração é apresentada, não executada**: o app mostra uma família de exemplo (Ana, Beto, Carla) cuidando de Maria e João, com feed, divisão do cuidado e avisos aos outros membros, tudo com dados de exemplo. Serve para mostrar às pessoas o que cada funcionalidade fará na fase 2.

## Efeito em cada feature

| Feature | Real na fase 1 | Simulado ou adiado para a fase 2 |
|---|---|---|
| 001 Família e acesso | Perfil do idoso (dados, contatos de emergência, arquivar). Cadastro do primeiro idoso. | Conta, login, convites, papéis, exportar e excluir família. Membros de exemplo só para mostrar. |
| 002 Saúde e documentos | Médicos, condições, alergias, medicamentos, receitas, documentos (guardados no aparelho), ficha de emergência. | Armazenamento em nuvem, trilha de auditoria de acessos, cota por família. |
| 003 Agenda e lembretes | Compromissos, doses, notificações locais, escalonamento no aparelho, tela Hoje, recorrência, adesão, estoque. | Push, e-mail, aviso real a outros membros, sincronização. |
| 004 Registro de despesas | Lançar, filtrar, relatórios, exportar CSV. | Despesas de vários membros em tempo real. O pagador é só um rótulo. |
| 005 Tarefas e atualizações | Tarefas, registro do dia, comentários e feed do próprio uso. | Feed compartilhado, atribuição a outras pessoas com notificação, divisão do cuidado real. |

## Riscos conhecidos

- **Sem backup:** desinstalar o app ou trocar de aparelho perde os dados. A exportação manual (arquivo) é um ponto aberto.
- **Validação parcial:** esta fase valida o hábito individual (lembrar remédio, guardar documentos, controlar gastos). Ela **não** valida a hipótese principal do negócio, a colaboração entre familiares. Para isso é preciso a fase 2.
- **iOS limita a 64 notificações locais:** o app agenda as mais próximas e repõe a cada abertura.

## Como a fase 2 entra

Os documentos `plan.md`, `data-model.md` e `contracts/` de cada feature descrevem o backend (Supabase). Eles ficam guardados. No código da fase 1, o acesso aos dados deve passar por uma camada única, para trocar o armazenamento local pelo servidor sem reescrever as telas.
