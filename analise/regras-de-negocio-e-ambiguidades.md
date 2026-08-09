# Requisitos, Regras de Negócio e Ambiguidades

## Requisitos funcionais
- RF01: O sistema deve permitir a visualização de eventos disponíveis em uma única interface.
- RF02: O sistema deve permitir a inscrição de participantes em eventos e workshops.
- RF03: O sistema deve controlar o número de vagas disponíveis de cada evento.
- RF04: O sistema deve permitir a criação de lista de espera quando o evento estiver lotado.
- RF05: O sistema deve impedir inscrições em atividades com conflito de horário.
- RF06: O sistema deve permitir o cancelamento de inscrições, quando a regra do evento permitir.
- RF07: O sistema deve diferenciar eventos gratuitos e pagos.
- RF08: O sistema deve permitir a confirmação de pagamentos e a avaliação de reembolsos.
- RF09: O sistema deve gerar comprovante de inscrição após a conclusão do processo.
- RF10: O sistema deve permitir a emissão de certificados após o evento, conforme regra definida.
- RF11: O sistema deve permitir que organizadores acompanhem inscrições e vagas em tempo real.
- RF12: O sistema deve permitir que palestrantes consultem os participantes inscritos em suas atividades.

## Requisitos não funcionais
- RNF01: O sistema deve disponibilizar informações de eventos e inscrições com tempo de resposta adequado para uso em navegação web.
- RNF02: O sistema deve manter alta disponibilidade para suportar períodos de inscrição com grande volume de acessos.
- RNF03: O sistema deve proteger os dados dos participantes, especialmente informações pessoais e financeiras.
- RNF04: O sistema deve registrar eventos relevantes para auditoria e rastreabilidade das operações.
- RNF05: O sistema deve ser acessível, respeitando boas práticas de usabilidade e navegação.
- RNF06: O sistema deve garantir a privacidade das informações exibidas aos palestrantes e organizadores.

## Regras de negócio
- RB01: Eventos com pagamento devem ter a inscrição liberada somente após confirmação do pagamento, quando aplicável.
- RB02: Nem todos os eventos permitem cancelamento; essa regra deve ser definida por evento.
- RB03: Quando um evento atingir a capacidade, as inscrições adicionais devem ser direcionadas para a lista de espera.
- RB04: Workshops com horários conflitantes não devem permitir inscrição simultânea na mesma faixa horária.
- RB05: Eventos gratuitos não exigem processamento de pagamento, mas ainda devem gerar comprovante de inscrição.
- RB06: Reembolsos devem seguir a política específica de cada evento e não podem ser tratados de forma genérica.
- RB07: Certificados devem ser emitidos conforme a regra do evento, que pode depender ou não da confirmação de presença.

## Ambiguidades e pontos a esclarecer
- Definir até quando um participante pode cancelar a inscrição.
- Definir em quais situações haverá reembolso.
- Definir como a lista de espera será ordenada e ativada.
- Definir se a vaga será reservada no início do pagamento ou somente após a confirmação do pagamento.
- Definir se a emissão de certificado depende da confirmação de presença.
- Definir como comprovantes e notificações serão enviados aos participantes.
- Definir quais informações dos participantes podem ser visualizadas pelos palestrantes.
- Definir requisitos de segurança, privacidade, disponibilidade e acessibilidade em mais detalhes.
