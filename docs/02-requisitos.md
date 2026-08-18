1. Requisitos funcionais
Usuário

RF01 — Cadastro de usuário
O sistema deve permitir que uma pessoa crie uma conta informando nome, e-mail e senha.

RF02 — Autenticação
O sistema deve permitir que usuários cadastrados realizem login.

RF03 — Exclusão de conta
O sistema deve permitir que o usuário exclua sua própria conta.

Conta financeira

RF04 — Conta financeira única
O sistema deve permitir que cada usuário possua uma única conta financeira no MVP.

RF05 — Saldo inicial
O sistema deve permitir que o usuário defina o saldo inicial de sua conta.

RF06 — Consulta de saldo
O sistema deve apresentar o saldo atual da conta do usuário.

RF07 — Atualização automática do saldo
O sistema deve atualizar o saldo automaticamente após o registro de receitas e despesas.

Receitas

RF08 — Cadastro de receita
O sistema deve permitir o cadastro de receitas.

Uma receita poderá conter:

título;
valor;
data;
categoria;
recorrência.

RF09 — Consulta de receitas
O sistema deve permitir visualizar as receitas cadastradas.

RF10 — Edição de receita
O sistema deve permitir editar uma receita existente.

RF11 — Exclusão de receita
O sistema deve permitir excluir uma receita.

RF12 — Categorias de receita
O sistema deve permitir associar uma categoria a uma receita.

RF13 — Recorrência de receita
O sistema deve permitir configurar receitas recorrentes.

Despesas

RF14 — Cadastro de despesa
O sistema deve permitir o cadastro de despesas.

Uma despesa poderá conter:

título;
valor;
data;
categoria;
recorrência.

RF15 — Consulta de despesas
O sistema deve permitir visualizar as despesas cadastradas.

RF16 — Edição de despesa
O sistema deve permitir editar uma despesa existente.

RF17 — Exclusão de despesa
O sistema deve permitir excluir uma despesa.

RF18 — Categorias de despesa
O sistema deve permitir associar uma categoria a uma despesa.

RF19 — Recorrência de despesa
O sistema deve permitir configurar despesas recorrentes.

Categorias

RF20 — Categorias predefinidas
O sistema deve disponibilizar categorias predefinidas para receitas e despesas.

RF21 — Categorias personalizadas
O sistema deve permitir que o usuário crie suas próprias categorias.

RF22 — Diferenciação de categorias
O sistema deve identificar se uma categoria pertence a receitas ou despesas.

Parcelamento

RF23 — Lançamento parcelado
O sistema deve permitir cadastrar uma receita ou despesa parcelada.

RF24 — Definição de parcelas
O sistema deve permitir informar a quantidade de parcelas.

RF25 — Controle das parcelas
O sistema deve permitir identificar as parcelas pertencentes a uma mesma movimentação.

Relatórios

RF26 — Consulta diária
O sistema deve permitir consultar as movimentações de um determinado dia.

RF27 — Consulta semanal
O sistema deve permitir consultar as movimentações de uma semana.

RF28 — Consulta mensal
O sistema deve permitir consultar as movimentações de um mês.

RF29 — Consulta trimestral
O sistema deve permitir consultar as movimentações de um trimestre.

RF30 — Consulta semestral
O sistema deve permitir consultar as movimentações de um semestre.

RF31 — Consulta anual
O sistema deve permitir consultar as movimentações de um ano.

RF32 — Receitas versus despesas
O sistema deve apresentar a relação entre receitas e despesas de determinado período.

RF33 — Evolução do saldo
O sistema deve apresentar a evolução do saldo ao longo de determinado período.

RF34 — Identificação da maior despesa
O sistema deve permitir identificar a maior despesa de determinado período.

RF35 — Comparação entre períodos
O sistema deve permitir comparar informações financeiras entre diferentes períodos.

Dashboard e gráficos

RF36 — Dashboard financeiro
O sistema deve apresentar um painel com um resumo da situação financeira do usuário.

RF37 — Visualização gráfica
O sistema deve apresentar informações financeiras por meio de gráficos.

RF38 — Visualização percentual
O sistema deve apresentar informações financeiras em porcentagens quando aplicável.

RF39 — Agenda financeira
O sistema deve apresentar as movimentações organizadas cronologicamente.

RF40 — Seleção de período
O usuário deve poder selecionar uma data ou período para visualizar suas informações financeiras.

2. Requisitos não funcionais

Agora entram características de qualidade do sistema.

RNF01 — Segurança

As senhas dos usuários devem ser armazenadas de forma segura, utilizando mecanismo de hash apropriado.

RNF02 — Privacidade

Um usuário não deve conseguir visualizar ou alterar informações financeiras pertencentes a outro usuário.

RNF03 — Integridade

O sistema deve preservar a consistência entre as movimentações registradas e o saldo apresentado.

RNF04 — Validação

Os dados enviados pelo usuário devem ser validados antes de serem armazenados.

RNF05 — Responsividade

A interface deve funcionar adequadamente em computadores, tablets e dispositivos móveis.

RNF06 — Manutenibilidade

O código deve ser organizado em módulos e camadas, facilitando manutenção e evolução.

RNF07 — Escalabilidade

A arquitetura deve permitir a inclusão futura de funcionalidades como múltiplas contas, cartão de crédito e notificações sem necessidade de reconstrução completa do sistema.

RNF08 — Desempenho

Operações comuns, como consulta de saldo e cadastro de movimentações, devem apresentar resposta rápida em condições normais de utilização.

RNF09 — Persistência

As informações cadastradas pelo usuário devem permanecer armazenadas após o encerramento da sessão.

RNF10 — Rastreabilidade

As movimentações devem possuir informações suficientes para identificar seu registro, valor, tipo, categoria e data.
