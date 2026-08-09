# Matriz de Rastreio de Requisitos

| ID do Requisito | Descrição | História de Usuário | Caso de Uso | Observações |
| --- | --- | --- | --- | --- |
| RF01 | Visualizar eventos disponíveis | HU01 | UC01 | Requisito essencial para a navegação inicial do sistema. |
| RF02 | Inscrever-se em eventos e workshops | HU02 | UC02 | Deve considerar vagas, lista de espera e conflitos de horário. |
| RF03 | Controlar o número de vagas | HU05 | UC02, UC05 | Necessário para evitar exceder a capacidade do evento. |
| RF04 | Criar lista de espera | HU05 | UC05 | Depende de uma definição mais clara de sua lógica. |
| RF05 | Impedir inscrição em atividades com conflito de horário | HU02 | UC02 | Requisito de integridade do processo de inscrição. |
| RF06 | Permitir cancelamento de inscrição | HU03 | UC03 | Condicionado à regra de cancelamento do evento. |
| RF07 | Diferenciar eventos gratuitos e pagos | HU02, HU07 | UC02, UC04 | Impacta o fluxo de confirmação de pagamento. |
| RF08 | Confirmar pagamentos e avaliar reembolsos | HU07 | UC04 | Requer regras financeiras definidas. |
| RF09 | Gerar comprovante de inscrição | HU04 | UC02 | Documento entregue ao participante após inscrição. |
| RF10 | Emitir certificado após o evento | HU04 | UC06 | Depende da definição da regra de emissão. |
| RF11 | Acompanhar inscrições em tempo real | HU06 | UC05 | Importante para organização e controle operacional. |
| RF12 | Consultar participantes das atividades | HU08 | UC07 | Deve respeitar critérios de privacidade. |

## Observações gerais
- Alguns requisitos dependem de decisões de negócio que ainda precisam ser confirmadas com os stakeholders.
- A matriz serve como base para evolução da especificação, permitindo rastrear cada requisito até os artefatos derivados.
