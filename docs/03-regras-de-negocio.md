
3. Regras de negócio

Aqui está uma parte especialmente importante do projeto.

RB01 — Uma conta por usuário

No MVP, cada usuário poderá possuir somente uma conta financeira.

RB02 — Saldo inicial

O usuário poderá definir o saldo inicial de sua conta.

RB03 — Receita aumenta o saldo

Ao registrar uma receita válida, o valor correspondente deverá ser acrescentado ao saldo.

saldo = saldo anterior + receita
RB04 — Despesa diminui o saldo

Ao registrar uma despesa válida, o valor correspondente deverá ser subtraído do saldo.

saldo = saldo anterior - despesa
RB05 — Valores positivos

O valor de uma receita ou despesa deve ser maior que zero.

RB06 — Data da movimentação

Toda receita ou despesa deve possuir uma data.

RB07 — Título opcional

O título de uma receita ou despesa poderá ser informado pelo usuário, mas não será obrigatório.

RB08 — Categoria opcional

Uma receita ou despesa poderá possuir uma categoria.

RB09 — Tipo de categoria

Uma categoria de receita não poderá ser utilizada indevidamente como categoria de despesa e vice-versa.

RB10 — Categorias personalizadas

O usuário poderá criar categorias próprias para organizar suas movimentações.

RB11 — Recorrência

Uma movimentação configurada como recorrente deverá possuir uma periodicidade definida.

RB12 — Parcelamento

Uma movimentação parcelada deverá possuir uma quantidade de parcelas válida.

RB13 — Identificação de parcelas

Todas as parcelas originadas de uma mesma movimentação deverão possuir uma identificação que permita relacioná-las.

RB14 — Exclusão de movimentação

Ao excluir uma receita ou despesa, o impacto correspondente no saldo deverá ser revertido.

RB15 — Edição de movimentação

Ao editar uma receita ou despesa que já tenha afetado o saldo, o sistema deverá considerar o valor anterior antes de aplicar o novo valor.

Exemplo:

Saldo: R$ 2.000


Despesa original: R$ 500


Saldo: R$ 1.500


Usuário altera para R$ 300


Saldo correto: R$ 1.700
RB16 — Isolamento de dados

Cada usuário somente poderá acessar suas próprias movimentações e informações financeiras.

RB17 — Períodos

Os relatórios devem respeitar o período selecionado pelo usuário.

RB18 — Receitas e despesas

Receitas e despesas devem ser diferenciadas no sistema para permitir cálculos, relatórios e gráficos corretos.

E acrescentamos algumas regras específicas:

RB19 — E-mail único:
Um e-mail não pode estar associado a mais de um usuário.

RB20 — Formato do e-mail:
O sistema deve validar o formato do endereço de e-mail.

RB21 — Senha mínima:
A senha deve possuir pelo menos 4 caracteres.

RB22 — Confirmação de senha:
A confirmação deve ser idêntica à senha informada.

RB23 — Saldo inicial padrão:
Toda nova conta financeira deve iniciar com saldo de R$ 0,00.