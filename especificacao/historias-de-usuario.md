# Histórias de Usuário e Critérios de Aceitação

## 1. Participante

### HU01 - Visualizar eventos disponíveis
Como participante, quero visualizar todos os eventos disponíveis em um único lugar, para encontrar rapidamente as opções de inscrição.

Critérios de aceitação:
- A tela deve listar eventos com nome, data, local, categoria e status de inscrição.
- O participante deve conseguir filtrar eventos por tipo, data e disponibilidade de vagas.
- Eventos com inscrições encerradas devem ser claramente identificados.

### HU02 - Inscrever-se em eventos e workshops
Como participante, quero me inscrever em eventos e workshops, para garantir minha participação.

Critérios de aceitação:
- O sistema deve permitir inscrição apenas quando houver vagas disponíveis ou quando houver lista de espera disponível.
- O participante deve receber confirmação de inscrição após o processo ser concluído.
- O sistema deve registrar a data e hora da inscrição.

### HU03 - Cancelar inscrição
Como participante, quero cancelar minha inscrição quando não puder participar, para evitar a manutenção de uma vaga desnecessária.

Critérios de aceitação:
- O cancelamento deve ser permitido apenas quando a regra do evento permitir.
- O sistema deve atualizar o número de vagas após o cancelamento.
- O participante deve receber uma confirmação do cancelamento.

### HU04 - Receber comprovante e certificado
Como participante, quero receber um comprovante de inscrição e, posteriormente, um certificado, para ter registros oficiais da participação.

Critérios de aceitação:
- O comprovante deve ser disponibilizado após a conclusão da inscrição.
- O certificado deve ser gerado após a conclusão do evento, quando a regra de negócio permitir.
- O participante deve conseguir acessar os documentos pela área do usuário.

## 2. Organizador

### HU05 - Controlar vagas e lista de espera
Como organizador, quero controlar automaticamente as vagas e gerenciar a lista de espera, para evitar inscrições acima da capacidade do evento.

Critérios de aceitação:
- O sistema deve impedir novas inscrições quando a capacidade for atingida.
- Quando houver lista de espera, o sistema deve registrar os participantes na ordem de inscrição.
- O organizador deve visualizar o número de vagas disponíveis em tempo real.

### HU06 - Acompanhar participantes
Como organizador, quero acompanhar os inscritos e o status das inscrições, para ter controle da operação do evento.

Critérios de aceitação:
- O sistema deve exibir a quantidade de inscritos, cancelamentos e vagas remanescentes.
- O organizador deve conseguir consultar os dados dos participantes inscritos.
- O sistema deve registrar o status de cada inscrição: confirmada, pendente, cancelada ou em espera.

## 3. Equipe Financeira

### HU07 - Confirmar pagamentos e reembolsos
Como membro da equipe financeira, quero confirmar pagamentos e avaliar reembolsos, para garantir o correto processamento das inscrições pagas.

Critérios de aceitação:
- O sistema deve permitir marcar uma inscrição como paga ou pendente.
- O sistema deve registrar se o evento possui reembolso ou não.
- O processo de reembolso deve seguir as regras definidas para o evento.

## 4. Palestrante

### HU08 - Consultar participantes das atividades
Como palestrante, quero consultar a lista de participantes inscritos nas atividades em que participo, para organizar melhor minha agenda.

Critérios de aceitação:
- O palestrante deve conseguir visualizar os participantes de cada atividade vinculada a ele.
- Os dados exibidos devem respeitar as restrições de privacidade definidas.
- A consulta deve ser disponibilizada de forma simples e objetiva.
