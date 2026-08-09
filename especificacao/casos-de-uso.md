# Casos de Uso

## UC01 - Consultar eventos disponíveis
Ator principal: Participante

Objetivo: Visualizar os eventos disponíveis para inscrição.

Fluxo principal:
1. O participante acessa a área de eventos.
2. O sistema exibe a lista de eventos disponíveis.
3. O participante pode aplicar filtros e visualizar detalhes do evento.
4. O sistema mostra a disponibilidade de vagas.

Fluxos alternativos:
- Se não houver eventos disponíveis, o sistema informa que não existem eventos em aberto.
- Se um evento estiver lotado, o sistema indica a possibilidade de entrar na lista de espera.

## UC02 - Realizar inscrição em evento
Ator principal: Participante

Objetivo: Inscrever-se em um evento ou workshop.

Fluxo principal:
1. O participante seleciona o evento desejado.
2. O sistema verifica a disponibilidade de vagas.
3. Se houver vaga, o sistema cria a inscrição.
4. Se o evento for pago, o sistema exige confirmação do pagamento antes da liberação completa.
5. O sistema gera o comprovante de inscrição.

Fluxos alternativos:
- Se não houver vaga, o sistema oferece a opção de entrar na lista de espera.
- Se houver conflito de horário com outra atividade, o sistema informa o conflito e impede a inscrição.

## UC03 - Cancelar inscrição
Ator principal: Participante

Objetivo: Cancelar uma inscrição já realizada.

Fluxo principal:
1. O participante acessa suas inscrições.
2. O sistema exibe as inscrições ativas e os eventos permitidos para cancelamento.
3. O participante seleciona a inscrição a ser cancelada.
4. O sistema valida a regra de cancelamento do evento.
5. O sistema realiza o cancelamento e atualiza as vagas.

## UC04 - Confirmar pagamento
Ator principal: Equipe Financeira

Objetivo: Validar pagamento de inscrições pagas.

Fluxo principal:
1. A equipe financeira acessa a lista de inscrições pendentes.
2. O sistema exibe os pagamentos aguardando confirmação.
3. A equipe confirma o pagamento.
4. O sistema altera o status da inscrição para confirmada.

## UC05 - Gerenciar lista de espera
Ator principal: Organizador

Objetivo: Gerenciar inscrições que foram colocadas em espera.

Fluxo principal:
1. O organizador acessa a lista de espera do evento.
2. O sistema exibe a ordem das inscrições pendentes.
3. Quando uma vaga é liberada, o sistema notifica o próximo participante.
4. O organizador acompanha a movimentação da lista de espera.

## UC06 - Emitir certificado
Ator principal: Participante

Objetivo: Emitir certificado após a conclusão do evento.

Fluxo principal:
1. O participante acessa a área de certificados.
2. O sistema verifica se o evento já foi concluído e se a regra de emissão permite o certificado.
3. O sistema gera o certificado.
4. O participante pode baixar ou visualizar o documento.

## UC07 - Consultar participantes das atividades
Ator principal: Palestrante

Objetivo: Consultar os participantes inscritos nas atividades vinculadas ao palestrante.

Fluxo principal:
1. O palestrante acessa a seção de atividades.
2. O sistema exibe as atividades vinculadas ao palestrante.
3. O palestrante seleciona uma atividade.
4. O sistema mostra a lista de participantes inscritos.
