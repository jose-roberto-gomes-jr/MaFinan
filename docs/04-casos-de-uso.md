UC01 — Criar conta
UC02 — Realizar login
UC03 — Configurar e ajustar saldo
UC04 — Cadastrar receita
UC05 — Editar receita
UC06 — Excluir receita
UC07 — Cadastrar despesa
UC08 — Editar despesa
UC09 — Excluir despesa
UC10 — Gerenciar categorias
UC11 — Consultar e visualizar movimentações
UC12 — Consultar relatórios financeiros
UC13 — Visualizar dashboard financeiro
UC14 — Gerenciar recorrências
UC15 — Gerenciar parcelamentos

# UC01 — Criar Conta

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que uma pessoa crie uma conta no sistema para começar a controlar suas finanças.

---

## 2. Pré-condições

* O usuário não precisa estar autenticado.
* O e-mail informado ainda não pode estar cadastrado no sistema.

---

## 3. Pós-condições

* Uma nova conta de usuário é criada.
* Uma conta financeira é associada ao usuário.
* O saldo inicial é definido como **R$ 0,00**.
* O usuário é direcionado para o dashboard.

---

## 4. Dados de Entrada

| Campo                | Obrigatório | Regra                                   |
| -------------------- | ----------- | --------------------------------------- |
| Nome                 | Sim         | Deve ser informado                      |
| E-mail               | Sim         | Deve possuir formato válido e ser único |
| Senha                | Sim         | Mínimo de 4 caracteres                  |
| Confirmação de senha | Sim         | Deve ser igual à senha                  |

---

## 5. Fluxo Principal

1. Usuário acessa a tela de cadastro.
2. Sistema apresenta o formulário de cadastro.
3. Usuário informa seu nome.
4. Usuário informa seu e-mail.
5. Usuário informa sua senha.
6. Usuário confirma sua senha.
7. Usuário solicita a criação da conta.
8. Sistema valida os dados informados.
9. Sistema verifica se o e-mail já está cadastrado.
10. Sistema cria o usuário.
11. Sistema cria a conta financeira associada ao usuário.
12. Sistema define o saldo inicial como R$ 0,00.
13. Sistema autentica ou identifica o novo usuário.
14. Sistema direciona o usuário para o dashboard.

---

## 6. Fluxos Alternativos

### A1 — E-mail inválido

1. Usuário informa um e-mail em formato inválido.
2. Sistema identifica que o e-mail é inválido.
3. Sistema impede a criação da conta.
4. Sistema informa o erro.
5. Usuário corrige o e-mail.
6. O fluxo retorna para a validação dos dados.

### A2 — E-mail já cadastrado

1. Usuário informa um e-mail já existente.
2. Sistema identifica que o e-mail já está cadastrado.
3. Sistema impede a criação da conta.
4. Sistema informa que o e-mail já está em uso.

### A3 — Senhas diferentes

1. Usuário informa a senha.
2. Usuário informa uma confirmação diferente.
3. Sistema identifica a divergência.
4. Sistema informa que as senhas precisam ser iguais.
5. Usuário corrige a confirmação.

### A4 — Senha muito curta

1. Usuário informa uma senha com menos de 4 caracteres.
2. Sistema rejeita a senha.
3. Sistema informa o requisito mínimo.
4. Usuário informa uma nova senha.

### A5 — Campo obrigatório não preenchido

1. Usuário tenta criar a conta.
2. Um ou mais campos obrigatórios estão vazios.
3. Sistema impede o cadastro.
4. Sistema informa quais campos precisam ser preenchidos.

---

## 7. Configuração Inicial

Após a criação da conta:

1. O sistema cria automaticamente uma conta financeira para o usuário.
2. O saldo inicial é definido como **R$ 0,00**.
3. O usuário é direcionado para o dashboard.
4. O usuário poderá posteriormente ajustar seu saldo inicial.

---

## 8. Regras de Negócio Relacionadas

**RB01 — Uma conta por usuário**
No MVP, cada usuário poderá possuir somente uma conta financeira.

**RB05 — Valores e dados válidos**
Os dados obrigatórios devem ser preenchidos e possuir formato válido.

**RB16 — Isolamento de dados**
Cada usuário somente poderá acessar seus próprios dados financeiros.

**RB19 — E-mail único**
Um e-mail não pode estar associado a mais de um usuário.

**RB20 — Formato do e-mail**
O sistema deve validar o formato do endereço de e-mail.

**RB21 — Senha mínima**
A senha deve possuir pelo menos 4 caracteres.

**RB22 — Confirmação de senha**
A confirmação deve ser idêntica à senha informada.

**RB23 — Saldo inicial padrão**
Toda nova conta financeira deve iniciar com saldo de R$ 0,00.

---

## 9. Requisitos Funcionais Relacionados

* **RF01 — Cadastro de usuário**
* **RF04 — Conta financeira única**
* **RF05 — Saldo inicial**
* **RF06 — Consulta de saldo**

---

## 10. Requisitos Não Funcionais Relacionados

* **RNF01 — Segurança**
* **RNF02 — Privacidade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF09 — Persistência**




# UC02 — Realizar Login

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que um usuário cadastrado se autentique no sistema e tenha acesso às suas informações financeiras.

---

## 2. Pré-condições

* O usuário deve possuir uma conta cadastrada.
* O usuário deve possuir e-mail e senha válidos.

---

## 3. Pós-condições

* O usuário é autenticado.
* O sistema gera um token JWT válido.
* O usuário é direcionado para o dashboard.
* O usuário passa a ter acesso aos recursos protegidos do sistema.

---

## 4. Dados de Entrada

| Campo  | Obrigatório | Regra                                |
| ------ | ----------- | ------------------------------------ |
| E-mail | Sim         | Deve possuir formato válido          |
| Senha  | Sim         | Deve corresponder à senha cadastrada |

---

## 5. Fluxo Principal

1. Usuário acessa a tela de login.
2. Sistema apresenta os campos de e-mail e senha.
3. Usuário informa seu e-mail.
4. Usuário informa sua senha.
5. Usuário solicita o login.
6. Sistema valida os dados enviados.
7. Sistema localiza o usuário pelo e-mail.
8. Sistema verifica a senha informada.
9. Sistema gera um JWT para o usuário autenticado.
10. Sistema envia o token ao cliente.
11. Sistema direciona o usuário para o dashboard.
12. O sistema utiliza o JWT para autorizar as requisições protegidas.

---

## 6. Fluxos Alternativos

### A1 — E-mail não cadastrado

1. Usuário informa um e-mail inexistente.
2. Sistema não encontra um usuário correspondente.
3. Sistema rejeita a autenticação.
4. Sistema apresenta uma mensagem de erro.

### A2 — Senha incorreta

1. Usuário informa um e-mail existente.
2. Usuário informa uma senha incorreta.
3. Sistema rejeita a autenticação.
4. Sistema apresenta uma mensagem de erro.
5. Sistema registra a tentativa para controle de rate limit.

### A3 — Rate Limit atingido

1. Usuário realiza várias tentativas de autenticação inválidas.
2. Sistema identifica que o limite de tentativas foi atingido.
3. Sistema bloqueia temporariamente novas tentativas.
4. Sistema informa que novas tentativas deverão aguardar.

### A4 — Acesso sem autenticação

1. Usuário tenta acessar o dashboard.
2. Sistema verifica a autenticação.
3. Sistema identifica que não existe um JWT válido.
4. Sistema impede o acesso.
5. Sistema direciona o usuário para a tela de login.

### A5 — JWT inválido ou expirado

1. Usuário realiza uma requisição utilizando um JWT inválido ou expirado.
2. Sistema rejeita a requisição.
3. Sistema solicita nova autenticação.
4. Sistema direciona o usuário para a tela de login.

---

## 7. Recuperação de Senha

A recuperação de senha será disponibilizada futuramente.

### Fluxo previsto

1. Usuário seleciona "Esqueci minha senha".
2. Usuário informa seu e-mail.
3. Sistema verifica se o usuário existe.
4. Sistema inicia o processo de recuperação.
5. Usuário redefine sua senha.
6. Sistema armazena a nova senha de forma segura.

**Prioridade:** Baixa no MVP.

---

## 8. Regras de Negócio Relacionadas

**RB24 — Autenticação**
Somente usuários cadastrados podem realizar login.

**RB25 — JWT**
Após uma autenticação bem-sucedida, o sistema deve fornecer um token JWT para identificação e autorização do usuário.

**RB26 — Proteção de Recursos**
Recursos privados do sistema devem exigir autenticação válida.

**RB27 — Expiração do Token**
O JWT deverá possuir período de validade.

**RB28 — Rate Limit**
O sistema deve limitar tentativas consecutivas de autenticação para reduzir tentativas abusivas.

**RB29 — Mensagem de Autenticação**
O sistema deve informar ao usuário quando a autenticação não for realizada com sucesso.

---

## 9. Requisitos Funcionais Relacionados

* **RF02 — Autenticação**
* **RF03 — Exclusão de conta**
* **RF06 — Consulta de saldo**
* **RF08 — Cadastro de receita**
* **RF14 — Cadastro de despesa**
* **RF36 — Dashboard financeiro**

---

## 10. Requisitos Não Funcionais Relacionados

* **RNF01 — Segurança**
* **RNF02 — Privacidade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**


# UC03 — Configurar e Ajustar Saldo

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário visualize e ajuste manualmente o saldo da sua conta financeira diretamente pelo dashboard, mantendo o histórico das alterações realizadas.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* O dashboard deve estar disponível para o usuário.

---

## 3. Pós-condições

* O saldo da conta é atualizado conforme o valor informado pelo usuário.
* A alteração realizada é registrada no histórico.
* O sistema mantém as receitas e despesas previamente cadastradas.
* O novo saldo passa a ser considerado no sistema.

---

## 4. Dados de Entrada

| Campo               | Obrigatório | Regra                                      |
| ------------------- | ----------- | ------------------------------------------ |
| Novo saldo          | Sim         | Pode ser positivo, zero ou negativo        |
| Motivo da alteração | Sim         | Deve ser informado para registrar o ajuste |

---

## 5. Fluxo Principal

1. Usuário acessa o dashboard.
2. Sistema apresenta o saldo atual.
3. Usuário seleciona a opção de ajustar saldo.
4. Sistema apresenta o campo para informar o novo saldo.
5. Usuário informa o novo saldo.
6. Usuário informa o motivo da alteração.
7. Usuário confirma o ajuste.
8. Sistema valida os dados informados.
9. Sistema registra o ajuste no histórico.
10. Sistema atualiza o saldo apresentado no dashboard.
11. Sistema informa que o saldo foi atualizado.

---

## 6. Fluxos Alternativos

### A1 — Saldo negativo

1. Usuário informa um saldo negativo.
2. Sistema valida o valor.
3. Sistema aceita o valor informado.
4. Sistema registra o ajuste.
5. Sistema atualiza o saldo no dashboard.

### A2 — Saldo igual a zero

1. Usuário informa R$ 0,00.
2. Sistema aceita o valor.
3. Sistema registra o ajuste.
4. Sistema atualiza o saldo no dashboard.

### A3 — Dados inválidos

1. Usuário informa um valor inválido.
2. Sistema identifica o erro.
3. Sistema impede o ajuste.
4. Sistema informa o problema.
5. Usuário corrige o valor.

### A4 — Motivo não informado

1. Usuário informa o novo saldo.
2. Usuário não informa o motivo.
3. Sistema impede o registro do ajuste.
4. Sistema solicita o preenchimento do motivo.

### A5 — Redefinir saldo para zero

1. Usuário informa R$ 0,00 como novo saldo.
2. Sistema aceita o valor normalmente.
3. Sistema registra o ajuste no histórico.
4. Sistema atualiza o saldo apresentado no dashboard.

---

## 7. Comportamento do Saldo

O saldo financeiro será calculado automaticamente considerando as movimentações registradas.

A lógica geral será:

**Saldo = Saldo Base + Receitas - Despesas**

O ajuste manual realizado pelo usuário deverá estabelecer um novo saldo de referência, sem apagar ou alterar as receitas e despesas anteriormente cadastradas.

Exemplo:

```text
Saldo atual: R$ 1.500,00

Usuário realiza ajuste:

Novo saldo: R$ 2.000,00
Motivo: Dinheiro já existente

Novo saldo apresentado: R$ 2.000,00
```

As movimentações existentes permanecem armazenadas.

Toda conta financeira é criada automaticamente com saldo de R$ 0,00 (RB23). Este é o fluxo pelo qual o usuário define ou corrige esse valor de referência posteriormente, informando o saldo que já possuía antes de começar a registrar suas movimentações no sistema.

---

## 8. Histórico de Ajustes

Cada alteração manual de saldo deverá ser registrada contendo, no mínimo:

* identificador do ajuste;
* usuário responsável;
* valor anterior;
* novo valor;
* diferença entre os valores;
* motivo;
* data e hora da alteração.

Exemplo:

```text
Saldo anterior: R$ 1.500,00
Novo saldo: R$ 2.000,00
Diferença: +R$ 500,00
Motivo: Dinheiro já existente
Data: 10/08/2026 14:30
```

---

## 9. Regras de Negócio Relacionadas

**RB02 — Saldo inicial**
Toda conta financeira deve possuir um saldo inicial, sendo R$ 0,00 o valor padrão.

**RB23 — Saldo inicial padrão**
Toda nova conta financeira deve iniciar com saldo de R$ 0,00.

**RB03 — Receita aumenta o saldo**
Receitas devem aumentar o saldo financeiro conforme suas regras de processamento.

**RB04 — Despesa diminui o saldo**
Despesas devem diminuir o saldo financeiro conforme suas regras de processamento.

**RB30 — Ajuste manual de saldo**
O usuário poderá ajustar manualmente o saldo diretamente pelo dashboard.

**RB31 — Saldo negativo permitido**
O sistema deve permitir valores de saldo negativos.

**RB32 — Histórico de ajustes**
Toda alteração manual de saldo deve ser registrada no histórico.

**RB33 — Preservação das movimentações**
Um ajuste manual de saldo não deve excluir ou modificar receitas e despesas já cadastradas.

**RB34 — Identificação do ajuste**
Todo ajuste manual deve possuir data, hora, valor anterior, novo valor e motivo.

---

## 10. Requisitos Funcionais Relacionados

* **RF05 — Saldo inicial**
* **RF06 — Consulta de saldo**
* **RF07 — Atualização automática do saldo**
* **RF36 — Dashboard financeiro**

---

## 11. Requisitos Não Funcionais Relacionados

* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**

# UC04 — Cadastrar Receita

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário registre uma nova receita no sistema, podendo definir valor, data, categoria e recorrência.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* O sistema deve estar disponível.

---

## 3. Pós-condições

* A receita é registrada no sistema.
* O saldo é atualizado conforme a data e as regras da receita.
* A receita aparece na agenda financeira.
* A receita pode aparecer nos relatórios e gráficos.
* Caso seja recorrente, os próximos lançamentos podem ser visualizados sem serem efetivamente registrados antes da data correspondente.

---

## 4. Dados de Entrada

| Campo       | Obrigatório | Regra                                                               |
| ----------- | ----------- | ------------------------------------------------------------------- |
| Título      | Não         | Pode ser informado livremente                                       |
| Valor       | Sim         | Deve ser maior que zero                                             |
| Data        | Sim         | Por padrão utiliza a data atual, mas pode ser alterada              |
| Categoria   | Não         | Caso não seja informada, será utilizada a categoria "Sem categoria" |
| Recorrência | Não         | Ativada pelo usuário por meio de opção específica                   |

### Opções de recorrência

Quando a recorrência for ativada, o usuário poderá selecionar:

* Diariamente
* Semanalmente
* Mensalmente
* Trimestralmente
* Semestralmente
* Anualmente

---

## 5. Fluxo Principal

1. Usuário acessa o dashboard.
2. Usuário seleciona a opção para adicionar uma receita.
3. Sistema apresenta o formulário de cadastro.
4. Usuário informa o título, se desejar.
5. Usuário informa o valor da receita.
6. Sistema apresenta a data atual como padrão.
7. Usuário pode alterar a data.
8. Usuário seleciona uma categoria, se desejar.
9. Caso nenhuma categoria seja selecionada, o sistema utiliza "Sem categoria".
10. Usuário pode ativar a opção de recorrência.
11. Caso a recorrência seja ativada, o sistema apresenta as opções disponíveis.
12. Usuário seleciona a periodicidade desejada.
13. Usuário confirma o cadastro.
14. Sistema valida os dados.
15. Sistema registra a receita.
16. Sistema verifica a data da receita.
17. Caso a receita seja aplicável ao saldo atual, o sistema atualiza o saldo.
18. Sistema disponibiliza a receita na agenda financeira.
19. Sistema apresenta uma mensagem informando que a receita foi cadastrada com sucesso.

---

## 6. Fluxos Alternativos

### A1 — Título não informado

1. Usuário não informa um título.
2. Sistema permite o prosseguimento do cadastro.
3. A receita é registrada normalmente.

### A2 — Categoria não informada

1. Usuário não seleciona uma categoria.
2. Sistema atribui a categoria "Sem categoria".
3. A receita é registrada normalmente.

### A3 — Valor inválido

1. Usuário informa um valor igual ou inferior a zero.
2. Sistema rejeita o cadastro.
3. Sistema informa que o valor deve ser maior que zero.
4. Usuário corrige o valor.

### A4 — Data personalizada

1. Usuário altera a data padrão.
2. Sistema valida a data informada.
3. Sistema registra a receita utilizando a data selecionada.

### A5 — Receita com data futura

1. Usuário informa uma data futura.
2. Sistema registra o lançamento como previsto.
3. O valor não é incorporado ao saldo atual antes da data definida.
4. A receita pode ser visualizada na agenda financeira.
5. Quando a data da receita for atingida, o lançamento passa a ser efetivamente considerado no saldo.

### A6 — Receita recorrente

1. Usuário ativa a opção de recorrência.
2. Sistema apresenta as periodicidades disponíveis.
3. Usuário seleciona uma periodicidade.
4. Sistema calcula os próximos lançamentos previstos.
5. Sistema permite que o usuário visualize os próximos lançamentos.
6. Os lançamentos futuros não são efetivamente registrados antes de suas respectivas datas.
7. Quando cada data for atingida, o lançamento correspondente passa a ser registrado.

### A7 — Dados obrigatórios inválidos

1. Usuário tenta confirmar o cadastro.
2. Sistema identifica dados obrigatórios inválidos ou ausentes.
3. Sistema impede o cadastro.
4. Sistema informa os campos que precisam ser corrigidos.
5. Usuário corrige os dados.
6. O fluxo retorna para a validação.

---

## 7. Comportamento do Saldo

Uma receita válida deve aumentar o saldo da conta quando sua data de ocorrência for atingida.

Para uma receita com data atual:

```text
Saldo anterior: R$ 2.000,00
Receita: +R$ 3.200,00

Novo saldo: R$ 5.200,00
```

Para uma receita futura:

```text
Saldo atual: R$ 2.000,00
Receita futura: +R$ 3.200,00

Saldo atual permanece: R$ 2.000,00
```

Quando a data da receita futura for atingida, o valor passa a ser considerado no saldo.

---

## 8. Recorrência

Ao configurar uma receita como recorrente, o sistema deverá:

1. Armazenar a configuração de recorrência.
2. Identificar a periodicidade selecionada.
3. Calcular os próximos lançamentos.
4. Permitir que o usuário visualize os lançamentos futuros.
5. Não considerar os lançamentos futuros no saldo antes de suas respectivas datas.
6. Registrar cada lançamento quando sua data correspondente for atingida.

Exemplo:

```text
Receita:
Salário
R$ 3.200,00
10/06/2026
Recorrência: Mensal

Próximos lançamentos previstos:

10/07/2026 — R$ 3.200,00
10/08/2026 — R$ 3.200,00
10/09/2026 — R$ 3.200,00
```

Os lançamentos futuros permanecem como previstos até suas respectivas datas.

---

## 9. Regras de Negócio Relacionadas

**RB03 — Receita aumenta o saldo**
Uma receita válida deve aumentar o saldo quando sua data de ocorrência for atingida.

**RB05 — Valor positivo**
O valor de uma receita deve ser maior que zero.

**RB06 — Data da movimentação**
Toda receita deve possuir uma data.

**RB07 — Título opcional**
O título da receita é opcional.

**RB08 — Categoria opcional**
A categoria da receita é opcional.

**RB09 — Tipo de categoria**
Uma receita somente poderá utilizar categorias classificadas como categorias de receita.

**RB11 — Recorrência**
Uma receita poderá possuir uma configuração de recorrência.

**RB35 — Categoria padrão**
Quando nenhuma categoria for selecionada, a receita deverá utilizar a categoria "Sem categoria".

**RB36 — Data personalizada**
O usuário poderá cadastrar receitas utilizando datas diferentes da data atual.

**RB37 — Receita futura**
Uma receita com data futura não deve alterar o saldo atual antes da data de ocorrência.

**RB38 — Lançamento recorrente previsto**
Lançamentos futuros de uma receita recorrente devem ser visualizáveis sem serem efetivamente registrados antes de suas respectivas datas.

**RB39 — Efetivação de receita futura**
Quando a data de um lançamento futuro for atingida, o sistema deverá registrá-lo e considerar seu valor no saldo.

---

## 10. Requisitos Funcionais Relacionados

* **RF08 — Cadastro de receita**
* **RF09 — Consulta de receitas**
* **RF12 — Categorias de receita**
* **RF13 — Recorrência de receita**
* **RF06 — Consulta de saldo**
* **RF07 — Atualização automática do saldo**
* **RF17 — Atualização do saldo após receita**
* **RF21 — Lançamentos recorrentes**
* **RF23 — Consulta por período**
* **RF39 — Agenda financeira**
* **RF40 — Seleção de período**

---

## 11. Requisitos Não Funcionais Relacionados

* **RNF01 — Segurança**
* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF08 — Desempenho**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**

# UC05 — Editar Receita

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário altere os dados de uma receita já cadastrada, mantendo a integridade do saldo e registrando as alterações realizadas.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* A receita deve existir.
* A receita deve pertencer ao usuário autenticado.

---

## 3. Pós-condições

* Os dados da receita são atualizados.
* O saldo é recalculado quando a alteração afetar o valor considerado no saldo.
* Alterações relevantes são registradas no histórico.
* A receita atualizada é refletida na agenda, relatórios e gráficos.

---

## 4. Dados que Podem ser Alterados

| Campo       | Obrigatório | Regra                   |
| ----------- | ----------- | ----------------------- |
| Título      | Não         | Pode ser alterado       |
| Valor       | Sim         | Deve ser maior que zero |
| Data        | Sim         | Pode ser alterada       |
| Categoria   | Não         | Pode ser alterada       |
| Recorrência | Não         | Pode ser alterada       |

---

## 5. Fluxo Principal

1. Usuário acessa o dashboard ou a agenda financeira.
2. Usuário localiza uma receita cadastrada.
3. Usuário seleciona a opção "Editar".
4. Sistema apresenta os dados atuais da receita.
5. Usuário altera um ou mais campos.
6. Usuário confirma a alteração.
7. Sistema valida os dados informados.
8. Sistema identifica quais informações foram modificadas.
9. Sistema atualiza a receita.
10. Sistema recalcula o saldo quando necessário.
11. Sistema registra as alterações no histórico.
12. Sistema atualiza as informações da agenda, relatórios e gráficos.
13. Sistema informa que a receita foi atualizada com sucesso.

---

## 6. Fluxos Alternativos

### A1 — Valor da receita alterado

1. Usuário altera o valor da receita.
2. Sistema identifica o valor anterior.
3. Sistema identifica o novo valor.
4. Sistema calcula a diferença entre os valores.
5. Sistema atualiza o saldo de acordo com a diferença.
6. Sistema registra a alteração no histórico.

Exemplo:

```text
Receita anterior: R$ 1.000,00
Nova receita: R$ 1.500,00

Diferença: +R$ 500,00

Saldo anterior: R$ 3.000,00
Novo saldo: R$ 3.500,00
```

### A2 — Data alterada para o futuro

1. Usuário altera a data de uma receita já registrada.
2. A nova data passa a ser futura.
3. Sistema retira o impacto da receita do saldo atual.
4. Sistema mantém a receita armazenada como lançamento futuro.
5. A receita volta a impactar o saldo quando sua nova data for atingida.

### A3 — Data futura alterada para a data atual ou passada

1. Usuário altera a data de uma receita futura.
2. A nova data passa a ser atual ou passada.
3. Sistema identifica que a receita deve ser considerada no saldo.
4. Sistema atualiza o saldo conforme o valor da receita.
5. Sistema registra a alteração.

### A4 — Categoria alterada

1. Usuário altera a categoria da receita.
2. Sistema valida a nova categoria.
3. Sistema atualiza a categoria.
4. O saldo não é alterado.
5. Sistema registra a alteração no histórico.

### A5 — Título alterado

1. Usuário altera o título da receita.
2. Sistema atualiza o título.
3. O saldo não é alterado.
4. Sistema registra a alteração no histórico.

### A6 — Recorrência alterada

1. Usuário altera a configuração de recorrência.
2. Sistema apresenta as opções:

   * Alterar somente este lançamento;
   * Alterar este lançamento e os próximos.
3. Usuário seleciona uma das opções.
4. Sistema aplica a alteração conforme a escolha.
5. Sistema mantém os lançamentos anteriores já registrados.
6. Sistema atualiza os lançamentos futuros quando aplicável.
7. Sistema registra a alteração no histórico.

### A7 — Dados inválidos

1. Usuário informa dados inválidos.
2. Sistema identifica o erro.
3. Sistema impede a atualização.
4. Sistema informa o problema.
5. Usuário corrige os dados.

---

## 7. Edição de Receitas Recorrentes

Quando uma receita recorrente for editada, o sistema deverá permitir que o usuário escolha entre:

### Opção A — Somente este lançamento

A alteração será aplicada somente à receita selecionada.

Os demais lançamentos da recorrência permanecerão inalterados.

### Opção B — Este lançamento e os próximos

A alteração será aplicada à receita selecionada e aos próximos lançamentos previstos da mesma recorrência.

Os lançamentos anteriores que já tenham sido registrados permanecerão inalterados.

Exemplo:

```text
Salário — R$ 3.200 — Mensal

01/06 — R$ 3.200 — Registrado
01/07 — R$ 3.200 — Registrado
01/08 — R$ 3.200 — Selecionado
01/09 — R$ 3.200 — Previsto
01/10 — R$ 3.200 — Previsto
```

Se o usuário alterar para R$ 3.500 e escolher **"este lançamento e os próximos"**:

```text
01/06 — R$ 3.200 — permanece
01/07 — R$ 3.200 — permanece
01/08 — R$ 3.500 — alterado
01/09 — R$ 3.500 — alterado
01/10 — R$ 3.500 — alterado
```

---

## 8. Histórico de Alterações

Toda edição de receita deverá gerar um registro no histórico.

O histórico deverá conter, no mínimo:

* identificador da receita;
* usuário responsável;
* campo alterado;
* valor anterior;
* novo valor;
* data e hora da alteração.

Exemplo:

```text
Receita: Salário

Campo alterado: Valor
Valor anterior: R$ 3.200,00
Novo valor: R$ 3.500,00

Alterado em: 18/08/2026 16:30
```

Caso vários campos sejam alterados simultaneamente, o sistema deverá registrar todas as alterações relevantes.

---

## 9. Regras de Negócio Relacionadas

**RB40 — Edição de receita**
O usuário poderá alterar qualquer campo permitido de uma receita cadastrada.

**RB41 — Recálculo do saldo**
Alterações que afetem o valor ou a data de uma receita deverão provocar o recálculo do saldo quando necessário.

**RB42 — Integridade do saldo**
O sistema deve considerar o valor anterior antes de aplicar o novo valor ao saldo.

**RB43 — Data futura**
Uma receita alterada para uma data futura não deve impactar o saldo atual até que sua data seja atingida.

**RB44 — Categoria na edição**
A alteração da categoria de uma receita não deve alterar o saldo.

**RB45 — Preservação de lançamentos anteriores**
Alterações em uma receita recorrente não devem modificar lançamentos anteriores já registrados.

**RB46 — Alteração de recorrência**
O usuário poderá escolher se uma alteração de recorrência será aplicada somente ao lançamento atual ou também aos próximos lançamentos.

**RB47 — Histórico de alterações**
Toda alteração realizada em uma receita deve ser registrada no histórico.

**RB48 — Receita pertencente ao usuário**
O usuário somente poderá editar receitas pertencentes à sua própria conta.

---

## 10. Requisitos Funcionais Relacionados

* **RF08 — Cadastro de receita**
* **RF09 — Consulta de receitas**
* **RF10 — Edição de receita**
* **RF12 — Categorias de receita**
* **RF13 — Recorrência de receita**
* **RF06 — Consulta de saldo**
* **RF07 — Atualização automática do saldo**
* **RF39 — Agenda financeira**
* **RF40 — Seleção de período**

---

## 11. Requisitos Não Funcionais Relacionados

* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**

# UC06 — Excluir Receita

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário exclua uma receita cadastrada, revertendo seu impacto no saldo quando aplicável e mantendo o registro da exclusão no histórico.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* A receita deve existir.
* A receita deve pertencer ao usuário autenticado.

---

## 3. Pós-condições

* A receita é removida permanentemente do sistema.
* Caso a receita tenha afetado o saldo, seu impacto é revertido.
* O histórico registra a exclusão da receita.
* A agenda, os relatórios e os gráficos são atualizados.

---

## 4. Fluxo Principal

1. Usuário acessa o dashboard ou a agenda financeira.
2. Usuário localiza a receita que deseja excluir.
3. Usuário seleciona a opção "Excluir".
4. Sistema apresenta uma mensagem solicitando confirmação.
5. Usuário confirma a exclusão.
6. Sistema verifica se a receita já afetou o saldo.
7. Caso tenha afetado o saldo, sistema reverte seu impacto.
8. Sistema exclui permanentemente a receita.
9. Sistema registra a exclusão no histórico.
10. Sistema atualiza o saldo, quando necessário.
11. Sistema atualiza a agenda, relatórios e gráficos.
12. Sistema informa que a receita foi excluída com sucesso.

---

## 5. Fluxos Alternativos

### A1 — Usuário cancela a exclusão

1. Sistema apresenta a confirmação.
2. Usuário cancela a operação.
3. Sistema não realiza nenhuma alteração.
4. Receita permanece cadastrada.

### A2 — Exclusão de receita já considerada no saldo

1. Usuário confirma a exclusão.
2. Sistema identifica que a receita já afetou o saldo.
3. Sistema subtrai o valor da receita do saldo atual.
4. Sistema exclui a receita.
5. Sistema registra a exclusão no histórico.

Exemplo:

```text
Saldo atual: R$ 4.000,00
Receita: +R$ 1.000,00

Após exclusão:

Novo saldo: R$ 3.000,00
```

### A3 — Exclusão de receita futura

1. Usuário confirma a exclusão.
2. Sistema identifica que a receita ainda não afetou o saldo.
3. Sistema remove a receita.
4. Sistema não altera o saldo atual.
5. Sistema registra a exclusão no histórico.

### A4 — Receita recorrente

1. Usuário seleciona uma receita recorrente.
2. Sistema apresenta as opções de exclusão.
3. Usuário escolhe como deseja realizar a exclusão.
4. Sistema aplica a opção escolhida.

As opções disponíveis são:

* Excluir somente este lançamento;
* Excluir este lançamento e os próximos;
* Excluir toda a recorrência.

### A5 — Exclusão somente deste lançamento

1. Usuário seleciona "Excluir somente este lançamento".
2. Sistema remove somente o lançamento selecionado.
3. Os demais lançamentos da recorrência permanecem.
4. Caso o lançamento tenha afetado o saldo, seu impacto é revertido.
5. Sistema registra a exclusão.

### A6 — Exclusão deste lançamento e dos próximos

1. Usuário seleciona "Excluir este lançamento e os próximos".
2. Sistema remove o lançamento selecionado.
3. Sistema remove os lançamentos futuros da mesma recorrência.
4. Lançamentos anteriores já registrados permanecem.
5. Caso o lançamento selecionado tenha afetado o saldo, seu impacto é revertido.
6. Sistema registra a exclusão.

### A7 — Exclusão de toda a recorrência

1. Usuário seleciona "Excluir toda a recorrência".
2. Sistema identifica todos os lançamentos relacionados.
3. Sistema remove os lançamentos da recorrência.
4. O sistema mantém o histórico dos lançamentos já registrados.
5. O impacto no saldo dos lançamentos efetivamente registrados é revertido.
6. Os lançamentos futuros deixam de existir.
7. Sistema registra a exclusão.

---

## 6. Exclusão Permanente

A exclusão de uma receita será permanente.

Após a exclusão:

* a receita não poderá ser recuperada pelo usuário;
* a receita não deverá aparecer nas consultas normais;
* o impacto financeiro deverá ser revertido quando aplicável;
* o registro da ação permanecerá no histórico.

O histórico da exclusão deverá preservar informações suficientes para rastreabilidade.

---

## 7. Histórico da Exclusão

O sistema deverá registrar a exclusão contendo, no mínimo:

* identificador da receita;
* usuário responsável;
* título da receita;
* valor;
* data da receita;
* categoria;
* tipo da ação;
* data e hora da exclusão.

Exemplo:

```text
Receita: Salário
Valor: R$ 3.200,00
Data da receita: 10/08/2026
Ação: Excluída
Data da exclusão: 18/08/2026 16:45
Usuário: Usuário responsável
```

---

## 8. Comportamento do Saldo

Quando uma receita já registrada for excluída, seu impacto deverá ser revertido.

```text
Saldo antes da exclusão: R$ 4.000,00
Receita excluída: R$ 1.000,00

Saldo após a exclusão: R$ 3.000,00
```

Receitas futuras que ainda não tenham afetado o saldo não deverão gerar alteração no saldo durante a exclusão.

---

## 9. Regras de Negócio Relacionadas

**RB49 — Exclusão de receita**
O usuário poderá excluir permanentemente uma receita pertencente à sua conta.

**RB50 — Reversão do saldo**
A exclusão de uma receita que tenha afetado o saldo deverá reverter seu impacto financeiro.

**RB51 — Receita futura**
A exclusão de uma receita futura não deve alterar o saldo atual.

**RB52 — Confirmação de exclusão**
O sistema deve solicitar confirmação antes de excluir uma receita.

**RB53 — Exclusão de recorrência**
O sistema deve permitir ao usuário escolher o escopo da exclusão de uma receita recorrente.

**RB54 — Preservação de lançamentos anteriores**
A exclusão de lançamentos futuros de uma recorrência não deve remover o histórico de lançamentos anteriores já registrados.

**RB55 — Exclusão permanente**
Receitas excluídas não poderão ser recuperadas pelo usuário.

**RB56 — Histórico de exclusão**
Toda exclusão de receita deve ser registrada no histórico.

**RB57 — Receita pertencente ao usuário**
O usuário somente poderá excluir receitas pertencentes à sua própria conta.

---

## 10. Requisitos Funcionais Relacionados

* **RF08 — Cadastro de receita**
* **RF09 — Consulta de receitas**
* **RF11 — Exclusão de receita**
* **RF13 — Recorrência de receita**
* **RF06 — Consulta de saldo**
* **RF07 — Atualização automática do saldo**
* **RF39 — Agenda financeira**
* **RF40 — Seleção de período**

---

## 11. Requisitos Não Funcionais Relacionados

* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**

# UC07 — Cadastrar Despesa

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário registre uma nova despesa no sistema, podendo definir valor, data, categoria, recorrência e parcelamento.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* O sistema deve estar disponível.

---

## 3. Pós-condições

* A despesa é registrada no sistema.
* O saldo é atualizado quando a despesa for considerada no saldo.
* A despesa aparece na agenda financeira.
* A despesa pode aparecer nos relatórios e gráficos.
* Caso seja recorrente ou parcelada, os próximos lançamentos podem ser visualizados sem afetar o saldo antes das respectivas datas.

---

## 4. Dados de Entrada

| Campo        | Obrigatório | Regra                                                   |
| ------------ | ----------- | ------------------------------------------------------- |
| Título       | Não         | Pode ser informado livremente                           |
| Valor        | Sim         | Deve ser maior que zero                                 |
| Data         | Sim         | Por padrão utiliza a data atual, mas pode ser alterada  |
| Categoria    | Não         | Caso não seja informada, será utilizada "Sem categoria" |
| Recorrência  | Não         | Ativada pelo usuário por meio de opção específica       |
| Parcelamento | Não         | Pode ser ativado pelo usuário                           |

### Opções de recorrência

Quando a recorrência for ativada, o usuário poderá selecionar:

* Diariamente
* Semanalmente
* Mensalmente
* Trimestralmente
* Semestralmente
* Anualmente

---

## 5. Fluxo Principal

1. Usuário acessa o dashboard.
2. Usuário seleciona a opção para adicionar uma despesa.
3. Sistema apresenta o formulário de cadastro.
4. Usuário informa o título, se desejar.
5. Usuário informa o valor da despesa.
6. Sistema apresenta a data atual como padrão.
7. Usuário pode alterar a data.
8. Usuário seleciona uma categoria, se desejar.
9. Caso nenhuma categoria seja selecionada, o sistema utiliza "Sem categoria".
10. Usuário pode ativar a opção de recorrência.
11. Caso a recorrência seja ativada, o sistema apresenta as opções disponíveis.
12. Usuário pode ativar a opção de parcelamento.
13. Caso o parcelamento seja ativado, o sistema solicita a quantidade de parcelas.
14. Usuário confirma o cadastro.
15. Sistema valida os dados.
16. Sistema registra a despesa ou seus lançamentos correspondentes.
17. Sistema verifica a data da despesa.
18. Caso a despesa seja aplicável ao saldo atual, o sistema diminui o valor correspondente do saldo.
19. Sistema disponibiliza a despesa na agenda financeira.
20. Sistema apresenta uma mensagem informando que a despesa foi cadastrada com sucesso.

---

## 6. Fluxos Alternativos

### A1 — Título não informado

1. Usuário não informa um título.
2. Sistema permite o prosseguimento do cadastro.
3. A despesa é registrada normalmente.

### A2 — Categoria não informada

1. Usuário não seleciona uma categoria.
2. Sistema atribui a categoria "Sem categoria".
3. A despesa é registrada normalmente.

### A3 — Valor inválido

1. Usuário informa um valor igual ou inferior a zero.
2. Sistema rejeita o cadastro.
3. Sistema informa que o valor deve ser maior que zero.
4. Usuário corrige o valor.

### A4 — Data personalizada

1. Usuário altera a data padrão.
2. Sistema valida a data informada.
3. Sistema registra a despesa utilizando a data selecionada.

### A5 — Despesa com data futura

1. Usuário informa uma data futura.
2. Sistema registra a despesa como lançamento previsto.
3. O valor não é descontado do saldo atual.
4. A despesa pode ser visualizada na agenda financeira.
5. Quando a data da despesa for atingida, o lançamento passa a ser efetivamente registrado.
6. O valor é descontado do saldo.

### A6 — Despesa com data passada

1. Usuário informa uma data anterior à data atual.
2. Sistema identifica que a despesa possui data passada.
3. Sistema pergunta ao usuário se deseja considerar a despesa no saldo atual.
4. Usuário escolhe uma das opções.

**Caso o usuário escolha "Sim":**

5. Sistema registra a despesa.
6. Sistema desconta o valor do saldo atual.
7. Sistema registra a movimentação.

**Caso o usuário escolha "Não":**

5. Sistema registra a despesa.
6. Sistema não altera o saldo atual.
7. A despesa permanece disponível no histórico e nos relatórios.

### A7 — Despesa recorrente

1. Usuário ativa a opção de recorrência.
2. Sistema apresenta as periodicidades disponíveis.
3. Usuário seleciona uma periodicidade.
4. Sistema calcula os próximos lançamentos previstos.
5. Sistema permite que o usuário visualize os próximos lançamentos.
6. Os lançamentos futuros não são efetivamente registrados antes de suas respectivas datas.
7. Quando cada data for atingida, o lançamento correspondente passa a ser registrado.
8. O valor correspondente é descontado do saldo.

### A8 — Despesa parcelada

1. Usuário ativa a opção de parcelamento.
2. Sistema solicita a quantidade de parcelas.
3. Usuário informa a quantidade de parcelas.
4. Sistema calcula o valor de cada parcela.
5. Sistema cria os lançamentos previstos correspondentes.
6. Cada parcela aparece individualmente na agenda financeira.
7. As parcelas futuras não afetam o saldo antes de suas respectivas datas.
8. Quando uma parcela for efetivada, seu valor é descontado do saldo.

### A9 — Despesa recorrente e parcelada

Caso o usuário utilize simultaneamente recorrência e parcelamento, o sistema deverá validar a combinação e aplicar as regras correspondentes.

A definição detalhada do comportamento dessa combinação será especificada posteriormente, caso essa funcionalidade seja mantida no MVP.

### A10 — Dados obrigatórios inválidos

1. Usuário tenta confirmar o cadastro.
2. Sistema identifica dados obrigatórios inválidos ou ausentes.
3. Sistema impede o cadastro.
4. Sistema informa os campos que precisam ser corrigidos.
5. Usuário corrige os dados.
6. O fluxo retorna para a validação.

---

## 7. Comportamento do Saldo

Uma despesa válida deve diminuir o saldo quando sua data de ocorrência for atingida e quando a despesa for considerada no saldo.

Exemplo:

```text
Saldo anterior: R$ 2.000,00
Despesa: -R$ 500,00

Novo saldo: R$ 1.500,00
```

Para uma despesa futura:

```text
Saldo atual: R$ 2.000,00
Despesa futura: -R$ 500,00

Saldo atual permanece: R$ 2.000,00
```

Quando a data da despesa futura for atingida:

```text
Saldo: R$ 1.500,00
```

---

## 8. Recorrência

Ao configurar uma despesa como recorrente, o sistema deverá:

1. Armazenar a configuração de recorrência.
2. Identificar a periodicidade selecionada.
3. Calcular os próximos lançamentos.
4. Permitir que o usuário visualize os lançamentos futuros.
5. Não considerar os lançamentos futuros no saldo antes de suas respectivas datas.
6. Registrar cada lançamento quando sua data correspondente for atingida.

Exemplo:

```text
Despesa:
Aluguel
R$ 1.500,00
10/06/2026
Recorrência: Mensal

Próximos lançamentos previstos:

10/07/2026 — R$ 1.500,00
10/08/2026 — R$ 1.500,00
10/09/2026 — R$ 1.500,00
```

---

## 9. Parcelamento

Quando uma despesa for parcelada:

1. O sistema deverá registrar a quantidade total de parcelas.
2. O sistema deverá calcular o valor das parcelas.
3. Cada parcela deverá possuir sua própria data.
4. Cada parcela deverá aparecer individualmente na agenda financeira.
5. As parcelas futuras não deverão afetar o saldo atual.
6. Cada parcela deverá afetar o saldo quando sua data for atingida.

Exemplo:

```text
Compra:
Notebook
Valor total: R$ 3.600,00
Parcelamento: 12x

Parcelas:

1/12 — R$ 300,00
2/12 — R$ 300,00
3/12 — R$ 300,00
...
12/12 — R$ 300,00
```

---

## 10. Regras de Negócio Relacionadas

**RB58 — Valor positivo da despesa**
O valor de uma despesa deve ser maior que zero.

**RB59 — Despesa diminui o saldo**
Uma despesa considerada no saldo deve diminuir o saldo da conta.

**RB60 — Data da despesa**
Toda despesa deve possuir uma data.

**RB61 — Categoria padrão**
Quando nenhuma categoria for selecionada, a despesa deverá utilizar "Sem categoria".

**RB62 — Categoria de despesa**
Uma despesa somente poderá utilizar categorias classificadas como categorias de despesa.

**RB63 — Despesa futura**
Uma despesa com data futura não deve alterar o saldo atual antes da data de ocorrência.

**RB64 — Despesa passada**
Ao cadastrar uma despesa com data passada, o sistema deverá perguntar ao usuário se ela deve ser considerada no saldo atual.

**RB65 — Recorrência de despesa**
Uma despesa poderá possuir uma configuração de recorrência.

**RB66 — Lançamento recorrente previsto**
Lançamentos futuros de uma despesa recorrente devem ser visualizáveis sem serem efetivamente registrados antes de suas respectivas datas.

**RB67 — Efetivação de despesa futura**
Quando a data de um lançamento futuro for atingida, o sistema deverá registrá-lo e considerar seu valor no saldo.

**RB68 — Parcelamento**
Uma despesa poderá ser dividida em múltiplas parcelas.

**RB69 — Identificação das parcelas**
As parcelas de uma mesma despesa deverão possuir uma identificação que permita relacioná-las.

**RB70 — Parcelas futuras**
Parcelas futuras não devem afetar o saldo antes de suas respectivas datas.

**RB71 — Efetivação das parcelas**
Cada parcela deverá afetar o saldo quando sua data for atingida.

---

## 11. Requisitos Funcionais Relacionados

* **RF14 — Cadastro de despesa**
* **RF15 — Consulta de despesas**
* **RF18 — Categorias de despesa**
* **RF19 — Recorrência de despesa**
* **RF23 — Lançamento parcelado**
* **RF24 — Definição de parcelas**
* **RF25 — Controle das parcelas**
* **RF06 — Consulta de saldo**
* **RF07 — Atualização automática do saldo**
* **RF39 — Agenda financeira**
* **RF40 — Seleção de período**

---

## 12. Requisitos Não Funcionais Relacionados

* **RNF01 — Segurança**
* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF08 — Desempenho**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**

# UC08 — Editar Despesa

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário altere os dados de uma despesa já cadastrada, mantendo a integridade do saldo, das recorrências e dos parcelamentos.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* A despesa deve existir.
* A despesa deve pertencer ao usuário autenticado.

---

## 3. Pós-condições

* Os dados da despesa são atualizados.
* O saldo é recalculado quando a alteração afetar uma despesa já considerada.
* Recorrências e parcelamentos são atualizados conforme a escolha do usuário.
* As alterações são registradas no histórico.
* A agenda, os relatórios e os gráficos são atualizados.

---

## 4. Dados que Podem ser Alterados

| Campo        | Obrigatório | Regra                   |
| ------------ | ----------- | ----------------------- |
| Título       | Não         | Pode ser alterado       |
| Valor        | Sim         | Deve ser maior que zero |
| Data         | Sim         | Pode ser alterada       |
| Categoria    | Não         | Pode ser alterada       |
| Recorrência  | Não         | Pode ser alterada       |
| Parcelamento | Não         | Pode ser alterado       |

---

## 5. Fluxo Principal

1. Usuário acessa o dashboard ou a agenda financeira.
2. Usuário localiza uma despesa cadastrada.
3. Usuário seleciona a opção "Editar".
4. Sistema apresenta os dados atuais da despesa.
5. Usuário altera um ou mais campos.
6. Usuário confirma a alteração.
7. Sistema valida os dados informados.
8. Sistema identifica quais informações foram modificadas.
9. Sistema atualiza a despesa.
10. Sistema recalcula o saldo quando necessário.
11. Sistema atualiza recorrências ou parcelas quando aplicável.
12. Sistema registra as alterações no histórico.
13. Sistema atualiza a agenda, relatórios e gráficos.
14. Sistema informa que a despesa foi atualizada com sucesso.

---

## 6. Fluxos Alternativos

### A1 — Valor da despesa alterado

1. Usuário altera o valor da despesa.
2. Sistema identifica o valor anterior.
3. Sistema identifica o novo valor.
4. Sistema calcula a diferença.
5. Sistema recalcula o saldo.
6. Sistema registra a alteração no histórico.

Exemplo:

```text
Saldo: R$ 2.000,00
Despesa anterior: -R$ 500,00
Saldo após despesa: R$ 1.500,00

Nova despesa: R$ 300,00

Novo saldo: R$ 1.700,00
```

### A2 — Despesa já registrada alterada para data futura

1. Usuário altera a data de uma despesa já considerada no saldo.
2. Sistema identifica que a nova data é futura.
3. Sistema reverte o impacto da despesa no saldo.
4. Sistema mantém a despesa cadastrada como lançamento futuro.
5. O valor não será descontado novamente até a nova data.
6. Sistema registra a alteração.

### A3 — Despesa futura alterada para data atual ou passada

1. Usuário altera a data de uma despesa futura.
2. Sistema identifica que a nova data é atual ou passada.
3. Sistema pergunta ao usuário se deseja considerar a despesa no saldo.
4. Usuário escolhe uma opção.

**Caso escolha "Sim":**

5. Sistema considera a despesa no saldo.
6. Sistema desconta o valor correspondente.
7. Sistema registra a alteração.

**Caso escolha "Não":**

5. Sistema mantém a despesa registrada.
6. Sistema não altera o saldo.
7. Sistema registra a alteração.

### A4 — Categoria alterada

1. Usuário altera a categoria.
2. Sistema valida a nova categoria.
3. Sistema atualiza a categoria.
4. O saldo não é alterado.
5. Sistema registra a alteração no histórico.

### A5 — Título alterado

1. Usuário altera o título.
2. Sistema atualiza o título.
3. O saldo não é alterado.
4. Sistema registra a alteração no histórico.

### A6 — Recorrência alterada

1. Usuário altera a configuração de recorrência.
2. Sistema apresenta as opções:

   * Alterar somente este lançamento;
   * Alterar este lançamento e os próximos.
3. Usuário seleciona uma opção.
4. Sistema aplica a alteração conforme a escolha.
5. Lançamentos anteriores já registrados permanecem inalterados.
6. Sistema atualiza os lançamentos futuros quando aplicável.
7. Sistema registra a alteração.

### A7 — Parcelamento alterado

1. Usuário altera uma despesa parcelada.
2. Sistema apresenta as opções de edição:

   * Alterar somente a parcela selecionada;
   * Alterar a parcela selecionada e as parcelas futuras.
3. Usuário seleciona uma opção.
4. Sistema aplica a alteração conforme a escolha.
5. Parcelas anteriores já efetivadas permanecem inalteradas.
6. Sistema recalcula as parcelas futuras quando necessário.
7. Sistema atualiza os valores e datas das parcelas futuras.
8. Sistema registra a alteração no histórico.

### A8 — Alteração do número de parcelas

1. Usuário altera a quantidade de parcelas.
2. Sistema identifica a nova quantidade.
3. Sistema recalcula as parcelas futuras.
4. Parcelas já efetivadas permanecem inalteradas.
5. Sistema atualiza os lançamentos futuros.
6. Sistema registra a alteração.

### A9 — Dados inválidos

1. Usuário informa dados inválidos.
2. Sistema identifica o erro.
3. Sistema impede a atualização.
4. Sistema informa o problema.
5. Usuário corrige os dados.

---

## 7. Edição de Despesas Recorrentes

Quando uma despesa recorrente for editada, o sistema deverá permitir:

### Opção A — Somente este lançamento

A alteração será aplicada somente à despesa selecionada.

Os demais lançamentos da recorrência permanecerão inalterados.

### Opção B — Este lançamento e os próximos

A alteração será aplicada à despesa selecionada e aos próximos lançamentos previstos.

Os lançamentos anteriores já registrados permanecerão inalterados.

Exemplo:

```text
Aluguel — R$ 1.500 — Mensal

10/06 — R$ 1.500 — Registrado
10/07 — R$ 1.500 — Registrado
10/08 — R$ 1.500 — Selecionado
10/09 — R$ 1.500 — Previsto
10/10 — R$ 1.500 — Previsto
```

Se o usuário alterar para R$ 1.700 e escolher **"este lançamento e os próximos"**:

```text
10/06 — R$ 1.500 — permanece
10/07 — R$ 1.500 — permanece
10/08 — R$ 1.700 — alterado
10/09 — R$ 1.700 — alterado
10/10 — R$ 1.700 — alterado
```

---

## 8. Edição de Despesas Parceladas

Quando uma despesa parcelada for editada, o sistema deverá permitir:

### Opção A — Somente esta parcela

A alteração será aplicada somente à parcela selecionada.

### Opção B — Esta parcela e as futuras

A alteração será aplicada à parcela selecionada e às parcelas futuras.

As parcelas anteriores que já tenham sido efetivadas permanecerão inalteradas.

Exemplo:

```text
Compra: Notebook
Total: R$ 3.600,00
12 parcelas de R$ 300,00

1/12 — R$ 300 — Efetivada
2/12 — R$ 300 — Efetivada
3/12 — R$ 300 — Selecionada
4/12 — R$ 300 — Futura
...
12/12 — R$ 300 — Futura
```

Caso o usuário escolha alterar a parcela selecionada e as futuras, somente a partir da parcela 3 serão aplicadas as alterações.

---

## 9. Histórico de Alterações

Toda edição deverá gerar um registro no histórico.

O histórico deverá conter, no mínimo:

* identificador da despesa;
* usuário responsável;
* campo alterado;
* valor anterior;
* novo valor;
* data e hora da alteração.

Exemplo:

```text
Despesa: Mercado

Campo alterado: Valor
Valor anterior: R$ 500,00
Novo valor: R$ 650,00

Alterado em: 18/08/2026 17:00
```

Caso vários campos sejam alterados, o sistema deverá registrar todas as alterações relevantes.

---

## 10. Comportamento do Saldo

Quando uma despesa já considerada no saldo for alterada, o sistema deverá considerar o valor anterior antes de aplicar o novo valor.

Exemplo:

```text
Saldo atual: R$ 2.000,00
Despesa: -R$ 500,00
Saldo: R$ 1.500,00

Despesa alterada para: R$ 300,00

Novo saldo: R$ 1.700,00
```

Se uma despesa já considerada for alterada para uma data futura:

```text
Saldo atual: R$ 1.500,00

Despesa: R$ 300,00
Nova data: futura

Novo saldo: R$ 1.800,00
```

A despesa permanecerá prevista até sua nova data.

---

## 11. Regras de Negócio Relacionadas

**RB72 — Edição de despesa**
O usuário poderá alterar qualquer campo permitido de uma despesa cadastrada.

**RB73 — Recálculo do saldo**
Alterações que afetem o valor ou a data de uma despesa deverão provocar o recálculo do saldo quando necessário.

**RB74 — Integridade do saldo**
O sistema deve considerar o valor anterior antes de aplicar o novo valor da despesa.

**RB75 — Despesa futura**
Uma despesa alterada para uma data futura não deve impactar o saldo atual.

**RB76 — Despesa passada**
Quando uma despesa futura for alterada para uma data passada, o sistema deverá perguntar se ela deve ser considerada no saldo.

**RB77 — Categoria na edição**
A alteração da categoria não deve alterar o saldo.

**RB78 — Título na edição**
A alteração do título não deve alterar o saldo.

**RB79 — Alteração de recorrência**
O usuário poderá escolher se a alteração será aplicada somente ao lançamento atual ou também aos próximos.

**RB80 — Alteração de parcelamento**
O usuário poderá escolher se a alteração será aplicada somente à parcela atual ou também às parcelas futuras.

**RB81 — Preservação de parcelas anteriores**
Parcelas já efetivadas não deverão ser alteradas ao modificar parcelas futuras.

**RB82 — Recálculo de parcelas**
Quando o número ou valor das parcelas futuras for alterado, o sistema deverá recalcular os lançamentos futuros correspondentes.

**RB83 — Histórico de alterações**
Toda alteração realizada em uma despesa deverá ser registrada no histórico.

**RB84 — Despesa pertencente ao usuário**
O usuário somente poderá editar despesas pertencentes à sua própria conta.

---

## 12. Requisitos Funcionais Relacionados

* **RF14 — Cadastro de despesa**
* **RF15 — Consulta de despesas**
* **RF16 — Edição de despesa**
* **RF18 — Categorias de despesa**
* **RF19 — Recorrência de despesa**
* **RF23 — Lançamento parcelado**
* **RF24 — Definição de parcelas**
* **RF25 — Controle das parcelas**
* **RF06 — Consulta de saldo**
* **RF07 — Atualização automática do saldo**
* **RF39 — Agenda financeira**
* **RF40 — Seleção de período**

---

## 13. Requisitos Não Funcionais Relacionados

* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF08 — Desempenho**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**


# UC09 — Excluir Despesa

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário exclua uma despesa cadastrada, revertendo seu impacto no saldo quando aplicável e mantendo o registro da exclusão no histórico.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* A despesa deve existir.
* A despesa deve pertencer ao usuário autenticado.

---

## 3. Pós-condições

* A despesa é removida permanentemente do sistema.
* Caso a despesa tenha afetado o saldo, seu impacto é revertido.
* O histórico registra a exclusão.
* A agenda, os relatórios e os gráficos são atualizados.

---

## 4. Fluxo Principal

1. Usuário acessa o dashboard ou a agenda financeira.
2. Usuário localiza a despesa que deseja excluir.
3. Usuário seleciona a opção "Excluir".
4. Sistema apresenta uma mensagem solicitando confirmação.
5. Usuário confirma a exclusão.
6. Sistema verifica se a despesa já afetou o saldo.
7. Caso tenha afetado o saldo, sistema reverte seu impacto.
8. Sistema exclui permanentemente a despesa.
9. Sistema registra a exclusão no histórico.
10. Sistema atualiza o saldo, quando necessário.
11. Sistema atualiza a agenda, relatórios e gráficos.
12. Sistema informa que a despesa foi excluída com sucesso.

---

## 5. Fluxos Alternativos

### A1 — Usuário cancela a exclusão

1. Sistema apresenta a confirmação.
2. Usuário cancela a operação.
3. Sistema não realiza nenhuma alteração.
4. A despesa permanece cadastrada.

### A2 — Exclusão de despesa já considerada no saldo

1. Usuário confirma a exclusão.
2. Sistema identifica que a despesa já afetou o saldo.
3. Sistema devolve o valor da despesa ao saldo.
4. Sistema exclui a despesa.
5. Sistema registra a exclusão no histórico.

Exemplo:

```text
Saldo atual: R$ 1.500,00
Despesa: -R$ 500,00

Após exclusão:

Novo saldo: R$ 2.000,00
```

### A3 — Exclusão de despesa futura

1. Usuário confirma a exclusão.
2. Sistema identifica que a despesa ainda não afetou o saldo.
3. Sistema remove a despesa.
4. Sistema não altera o saldo atual.
5. Sistema registra a exclusão no histórico.

### A4 — Despesa recorrente

1. Usuário seleciona uma despesa recorrente.
2. Sistema apresenta as opções de exclusão.
3. Usuário escolhe como deseja realizar a exclusão.
4. Sistema aplica a opção escolhida.

As opções disponíveis são:

* Excluir somente este lançamento;
* Excluir este lançamento e os próximos;
* Excluir toda a recorrência.

### A5 — Excluir somente este lançamento

1. Usuário seleciona "Excluir somente este lançamento".
2. Sistema remove somente o lançamento selecionado.
3. Os demais lançamentos da recorrência permanecem.
4. Caso o lançamento tenha afetado o saldo, seu impacto é revertido.
5. Sistema registra a exclusão.

### A6 — Excluir este lançamento e os próximos

1. Usuário seleciona "Excluir este lançamento e os próximos".
2. Sistema remove o lançamento selecionado.
3. Sistema remove os lançamentos futuros da mesma recorrência.
4. Lançamentos anteriores já registrados permanecem.
5. Caso o lançamento selecionado tenha afetado o saldo, seu impacto é revertido.
6. Sistema registra a exclusão.

### A7 — Excluir toda a recorrência

1. Usuário seleciona "Excluir toda a recorrência".
2. Sistema identifica os lançamentos relacionados.
3. Sistema remove os lançamentos da recorrência.
4. Lançamentos anteriores já efetivados permanecem no histórico.
5. O impacto no saldo dos lançamentos efetivamente registrados é revertido conforme aplicável.
6. Os lançamentos futuros deixam de existir.
7. Sistema registra a exclusão.

---

## 6. Exclusão de Despesas Parceladas

Quando o usuário selecionar uma despesa parcelada, o sistema deverá oferecer:

* Excluir somente esta parcela;
* Excluir esta parcela e as parcelas futuras.

### A8 — Excluir somente esta parcela

1. Usuário seleciona "Excluir somente esta parcela".
2. Sistema remove a parcela selecionada.
3. As demais parcelas permanecem.
4. Caso a parcela tenha afetado o saldo, seu impacto é revertido.
5. Sistema registra a exclusão.

### A9 — Excluir esta parcela e as futuras

1. Usuário seleciona "Excluir esta parcela e as futuras".
2. Sistema remove a parcela selecionada.
3. Sistema remove todas as parcelas futuras relacionadas.
4. Parcelas anteriores já efetivadas permanecem no histórico.
5. O impacto das parcelas já consideradas no saldo é mantido ou revertido conforme cada parcela removida.
6. Sistema registra a exclusão.

---

## 7. Exclusão Permanente

A exclusão de uma despesa será permanente.

Após a exclusão:

* a despesa não poderá ser recuperada pelo usuário;
* a despesa não deverá aparecer nas consultas normais;
* seu impacto financeiro deverá ser revertido quando aplicável;
* o registro da ação permanecerá no histórico.

---

## 8. Histórico da Exclusão

O sistema deverá registrar a exclusão contendo, no mínimo:

* identificador da despesa;
* usuário responsável;
* título da despesa;
* valor;
* data da despesa;
* categoria;
* tipo da ação;
* data e hora da exclusão.

Exemplo:

```text
Despesa: Mercado
Valor: R$ 500,00
Data da despesa: 18/08/2026
Ação: Excluída
Data da exclusão: 18/08/2026 18:00
Usuário: Usuário responsável
```

---

## 9. Comportamento do Saldo

Quando uma despesa já registrada for excluída, seu impacto deverá ser revertido.

```text
Saldo antes da exclusão: R$ 1.500,00
Despesa excluída: R$ 500,00

Saldo após a exclusão: R$ 2.000,00
```

Despesas futuras que ainda não tenham afetado o saldo não deverão gerar alteração no saldo durante a exclusão.

---

## 10. Regras de Negócio Relacionadas

**RB85 — Exclusão de despesa**
O usuário poderá excluir permanentemente uma despesa pertencente à sua conta.

**RB86 — Reversão do saldo**
A exclusão de uma despesa que tenha afetado o saldo deverá reverter seu impacto financeiro.

**RB87 — Despesa futura**
A exclusão de uma despesa futura não deve alterar o saldo atual.

**RB88 — Confirmação de exclusão**
O sistema deve solicitar confirmação antes de excluir uma despesa.

**RB89 — Exclusão de recorrência**
O sistema deve permitir ao usuário escolher o escopo da exclusão de uma despesa recorrente.

**RB90 — Exclusão de parcelamento**
O sistema deve permitir excluir somente uma parcela ou a parcela selecionada e as parcelas futuras.

**RB91 — Preservação de lançamentos anteriores**
A exclusão de lançamentos futuros não deve remover o histórico de lançamentos anteriores já efetivados.

**RB92 — Exclusão permanente**
Despesas excluídas não poderão ser recuperadas pelo usuário.

**RB93 — Histórico de exclusão**
Toda exclusão de despesa deve ser registrada no histórico.

**RB94 — Despesa pertencente ao usuário**
O usuário somente poderá excluir despesas pertencentes à sua própria conta.

---

## 11. Requisitos Funcionais Relacionados

* **RF14 — Cadastro de despesa**
* **RF15 — Consulta de despesas**
* **RF17 — Exclusão de despesa**
* **RF19 — Recorrência de despesa**
* **RF23 — Lançamento parcelado**
* **RF24 — Definição de parcelas**
* **RF25 — Controle das parcelas**
* **RF06 — Consulta de saldo**
* **RF07 — Atualização automática do saldo**
* **RF39 — Agenda financeira**
* **RF40 — Seleção de período**

---

## 12. Requisitos Não Funcionais Relacionados

* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF08 — Desempenho**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**

# UC10 — Gerenciar Categorias

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário visualize, crie, edite e exclua categorias utilizadas para organizar suas receitas e despesas.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* O sistema deve possuir categorias pré-definidas ou permitir a criação de categorias personalizadas.

---

## 3. Pós-condições

* Uma categoria pode ser criada, editada ou excluída.
* As categorias ficam disponíveis nos formulários de receitas e despesas.
* Categorias excluídas deixam de aparecer para novos lançamentos.
* Movimentações que utilizavam uma categoria excluída passam para "Sem categoria".

---

## 4. Categorias Pré-definidas

O sistema deverá possuir categorias pré-definidas inicialmente.

### Receitas

* Salário
* Freelancer
* Investimentos

### Despesas

* Aluguel
* Alimentação
* Assinaturas

As categorias pré-definidas poderão ser excluídas pelo usuário.

O usuário não poderá alterar o nome das categorias pré-definidas.

---

## 5. Dados de Entrada

Ao criar uma categoria, o usuário poderá definir os dados de acordo com sua preferência.

| Campo        | Obrigatório | Regra                             |
| ------------ | ----------- | --------------------------------- |
| Nome         | Sim         | Deve ser informado                |
| Tipo         | Sim         | Receita, Despesa ou ambos         |
| Ícone        | Não         | Opcional                          |
| Outros dados | Não         | Podem ser adicionados futuramente |

---

## 6. Fluxo Principal — Criar Categoria

1. Usuário acessa o formulário de criação de receita ou despesa.
2. Usuário seleciona a opção para adicionar uma nova categoria.
3. Sistema apresenta os campos disponíveis.
4. Usuário informa o nome da categoria.
5. Usuário define o tipo da categoria.
6. Usuário pode adicionar um ícone ou outras informações disponíveis.
7. Usuário confirma a criação.
8. Sistema valida os dados.
9. Sistema verifica se existe uma categoria com o mesmo nome.
10. Caso exista, sistema apresenta um alerta informando a duplicidade.
11. Usuário pode decidir se deseja continuar.
12. Sistema cria a categoria.
13. Sistema disponibiliza a nova categoria para utilização.
14. Sistema informa que a categoria foi criada com sucesso.

---

## 7. Fluxos Alternativos

### A1 — Categoria duplicada

1. Usuário informa um nome já utilizado.
2. Sistema identifica a duplicidade.
3. Sistema apresenta um card ou alerta informando que já existe uma categoria com aquele nome.
4. Usuário pode decidir se deseja continuar.
5. Caso confirme, sistema permite a criação da categoria duplicada.

Exemplo:

> ⚠️ Já existe uma categoria chamada "Mercado".

A duplicidade não impede obrigatoriamente a criação.

---

### A2 — Nome não informado

1. Usuário tenta criar uma categoria sem informar o nome.
2. Sistema impede a criação.
3. Sistema informa que o nome é obrigatório.
4. Usuário informa o nome.
5. O fluxo retorna para a validação.

---

### A3 — Editar categoria personalizada

1. Usuário seleciona uma categoria personalizada.
2. Usuário seleciona a opção "Editar".
3. Sistema apresenta os dados atuais.
4. Usuário altera os dados desejados.
5. Usuário confirma.
6. Sistema valida os dados.
7. Sistema atualiza a categoria.
8. Sistema informa que a categoria foi atualizada com sucesso.

---

### A4 — Tentativa de editar categoria pré-definida

1. Usuário seleciona uma categoria pré-definida.
2. Usuário tenta alterar seu nome.
3. Sistema impede a alteração do nome.
4. Sistema informa que categorias pré-definidas não podem ter seus nomes alterados.

---

### A5 — Excluir categoria

1. Usuário seleciona uma categoria.
2. Usuário seleciona a opção "Excluir".
3. Sistema solicita confirmação.
4. Usuário confirma.
5. Sistema verifica se existem movimentações associadas à categoria.
6. Sistema exclui a categoria.
7. Movimentações que utilizavam a categoria passam para "Sem categoria".
8. Sistema informa que a categoria foi excluída com sucesso.

---

### A6 — Categoria utilizada por movimentações

1. Usuário solicita a exclusão de uma categoria utilizada.
2. Sistema identifica as movimentações associadas.
3. Sistema permite a exclusão.
4. As movimentações existentes deixam de utilizar a categoria.
5. As movimentações passam para "Sem categoria".
6. O histórico financeiro das movimentações é preservado.

---

## 8. Organização das Categorias

As categorias serão apresentadas separadamente para facilitar a visualização:

### Receitas

```text
Salário
Freelancer
Investimentos
...
```

### Despesas

```text
Aluguel
Alimentação
Assinaturas
...
```

Apesar da separação visual, uma categoria poderá ser configurada para ser utilizada tanto em receitas quanto em despesas.

Exemplo:

```text
Categoria: Outros
Tipo: Receita e Despesa
```

---

## 9. Gerenciamento Diretamente no Formulário

O gerenciamento de categorias será realizado diretamente nos formulários de receita e despesa.

O usuário poderá:

* selecionar uma categoria existente;
* criar uma nova categoria;
* editar uma categoria;
* excluir uma categoria.

Não será necessário, inicialmente, criar uma tela exclusiva para gerenciamento de categorias.

As categorias serão utilizadas de forma compartilhada por outras funcionalidades do sistema, servindo de base para receitas, despesas, agenda, dashboard, relatórios e gráficos.

---

## 10. Comportamento das Categorias Excluídas

Quando uma categoria for excluída:

```text
Categoria:
Mercado

Movimentações:

Despesa 1 → Mercado
Despesa 2 → Mercado
Despesa 3 → Mercado
```

Após a exclusão:

```text
Despesa 1 → Sem categoria
Despesa 2 → Sem categoria
Despesa 3 → Sem categoria
```

As movimentações não serão excluídas e seus valores não serão alterados.

---

## 11. Regras de Negócio Relacionadas

**RB95 — Categorias pré-definidas**
O sistema deverá possuir categorias pré-definidas para receitas e despesas.

**RB96 — Exclusão de categorias pré-definidas**
O usuário poderá excluir categorias pré-definidas.

**RB97 — Edição de categorias pré-definidas**
O usuário não poderá alterar o nome das categorias pré-definidas.

**RB98 — Categorias personalizadas**
O usuário poderá criar suas próprias categorias.

**RB99 — Edição de categorias personalizadas**
O usuário poderá editar suas categorias personalizadas.

**RB100 — Exclusão de categorias personalizadas**
O usuário poderá excluir suas categorias personalizadas.

**RB101 — Categoria para receita e despesa**
Uma categoria poderá ser configurada para utilização em receitas, despesas ou ambos.

**RB102 — Duplicidade de categorias**
O sistema deverá alertar o usuário quando houver uma categoria com o mesmo nome, mas poderá permitir a criação da categoria duplicada.

**RB103 — Categoria excluída**
Ao excluir uma categoria utilizada por movimentações, as movimentações deverão passar para "Sem categoria".

**RB104 — Preservação das movimentações**
A exclusão de uma categoria não deverá excluir ou alterar os valores das movimentações associadas.

**RB105 — Gerenciamento de categorias**
O gerenciamento de categorias deverá ocorrer diretamente nos formulários de receitas e despesas.

**RB106 — Categorias separadas visualmente**
Categorias de receita e despesa deverão ser apresentadas separadamente para facilitar a visualização.

---

## 12. Requisitos Funcionais Relacionados

* **RF12 — Categorias de receita**
* **RF18 — Categorias de despesa**
* **RF26 — Criar categoria personalizada**
* **RF27 — Editar categoria**
* **RF28 — Excluir categoria**
* **RF29 — Utilizar categoria em movimentação**
* **RF30 — Categorias para receita e despesa**

---

## 13. Requisitos Não Funcionais Relacionados

* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**

# UC11 — Consultar e Visualizar Movimentações

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário consulte suas receitas e despesas por meio de uma agenda financeira, utilizando filtros e períodos para visualizar suas movimentações.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* O sistema deve possuir ou não movimentações registradas.

---

## 3. Pós-condições

* O usuário consegue visualizar suas movimentações.
* As receitas e despesas são apresentadas em conjunto.
* O usuário pode filtrar e consultar diferentes períodos.
* O usuário pode visualizar detalhes de uma movimentação.
* O usuário pode acessar as opções de edição e exclusão.

---

## 4. Forma de Visualização

A **agenda financeira** será a principal forma de visualização das movimentações.

As receitas e despesas serão apresentadas juntas e organizadas por data.

Exemplo:

```text
23/08/2026

+ R$ 3.200,00 — Salário
- R$ 150,00 — Alimentação
- R$ 80,00 — Assinatura

22/08/2026

- R$ 50,00 — Transporte
```

Receitas e despesas deverão possuir diferenciação visual para facilitar a identificação.

---

## 5. Filtros Disponíveis

O usuário poderá filtrar as movimentações por:

* Data;
* Tipo;
* Categoria;
* Valor;
* Recorrência;
* Parcelamento.

### Tipo

O usuário poderá selecionar:

```text
Todas
Receitas
Despesas
```

### Categoria

O usuário poderá selecionar uma ou mais categorias disponíveis.

### Valor

O usuário poderá utilizar filtros relacionados ao valor das movimentações.

### Recorrência

O usuário poderá filtrar movimentações recorrentes.

### Parcelamento

O usuário poderá filtrar movimentações parceladas.

---

## 6. Períodos Pré-definidos

O sistema deverá disponibilizar períodos de consulta pré-definidos:

* Hoje;
* Esta semana;
* Este mês;
* Este trimestre;
* Este semestre;
* Este ano.

---

## 7. Período Personalizado

O usuário poderá selecionar um intervalo de datas personalizado.

Exemplo:

```text
Data inicial: 01/08/2026
Data final: 23/08/2026
```

O sistema deverá apresentar todas as movimentações correspondentes ao período selecionado.

---

## 8. Fluxo Principal

1. Usuário acessa o dashboard.
2. Sistema apresenta a agenda financeira.
3. Sistema apresenta as movimentações organizadas por data.
4. Usuário visualiza receitas e despesas em conjunto.
5. Usuário pode selecionar um período.
6. Sistema atualiza a agenda conforme o período selecionado.
7. Usuário pode aplicar filtros adicionais.
8. Sistema atualiza os resultados conforme os filtros.
9. Usuário pode selecionar uma movimentação.
10. Sistema apresenta os detalhes da movimentação.
11. Usuário pode selecionar "Editar" ou "Excluir".

---

## 9. Fluxos Alternativos

### A1 — Período pré-definido

1. Usuário seleciona um período.
2. Sistema identifica o intervalo correspondente.
3. Sistema busca as movimentações do período.
4. Sistema apresenta os resultados na agenda.

### A2 — Período personalizado

1. Usuário seleciona a opção de período personalizado.
2. Sistema solicita a data inicial.
3. Sistema solicita a data final.
4. Usuário informa as datas.
5. Sistema valida o intervalo.
6. Sistema apresenta as movimentações correspondentes.

### A3 — Aplicação de filtros

1. Usuário seleciona um ou mais filtros.
2. Sistema processa os critérios selecionados.
3. Sistema apresenta somente as movimentações correspondentes.

Os filtros poderão ser combinados.

Exemplo:

```text
Período: Este mês
Tipo: Despesa
Categoria: Alimentação
Valor: R$ 100 — R$ 500
```

### A4 — Visualização de detalhes

1. Usuário seleciona uma movimentação.
2. Sistema apresenta os dados completos.

Exemplo:

```text
Salário
R$ 3.200,00
10/08/2026
Categoria: Salário
Recorrência: Mensal
Status: Registrado
```

### A5 — Edição da movimentação

1. Usuário visualiza os detalhes.
2. Usuário seleciona "Editar".
3. Sistema direciona para o fluxo de edição correspondente.
4. Após a edição, a agenda é atualizada.

### A6 — Exclusão da movimentação

1. Usuário visualiza os detalhes.
2. Usuário seleciona "Excluir".
3. Sistema direciona para o fluxo de exclusão correspondente.
4. Após a exclusão, a agenda é atualizada.

### A7 — Nenhuma movimentação encontrada

1. Usuário seleciona um período ou aplica filtros.
2. Sistema não encontra movimentações correspondentes.
3. Sistema apresenta:

> "Nenhuma movimentação encontrada."

---

## 10. Lançamentos Futuros

Lançamentos futuros deverão aparecer na agenda financeira, porém diferenciados visualmente dos lançamentos já registrados.

Exemplo:

```text
10/09/2026

+ R$ 3.200,00 — Salário
  Previsto

- R$ 1.500,00 — Aluguel
  Previsto
```

Os lançamentos futuros não deverão ser tratados como movimentações efetivadas até que suas respectivas datas sejam atingidas.

---

## 11. Parcelamentos

Parcelas deverão aparecer individualmente na agenda.

Exemplo:

```text
10/09/2026

- R$ 300,00 — Notebook
  Parcela 3/12
  Prevista
```

Cada parcela deverá possuir identificação própria dentro do parcelamento.

---

## 12. Organização da Agenda

As movimentações deverão ser agrupadas por data e apresentadas em ordem cronológica.

Exemplo:

```text
23/08/2026

+ R$ 3.200,00 — Salário
- R$ 200,00 — Mercado
- R$ 50,00 — Assinatura

22/08/2026

- R$ 100,00 — Transporte
+ R$ 500,00 — Freelancer
```

---

## 13. Regras de Negócio Relacionadas

**RB107 — Agenda financeira**
A agenda será a principal forma de visualização das movimentações.

**RB108 — Movimentações combinadas**
Receitas e despesas deverão ser apresentadas juntas na agenda.

**RB109 — Ordenação por data**
As movimentações deverão ser organizadas por data.

**RB110 — Filtros**
O sistema deverá permitir filtrar movimentações por data, tipo, categoria, valor, recorrência e parcelamento.

**RB111 — Períodos pré-definidos**
O sistema deverá disponibilizar períodos pré-definidos para consulta.

**RB112 — Período personalizado**
O usuário poderá consultar qualquer intervalo de datas válido.

**RB113 — Filtros combinados**
O usuário poderá utilizar mais de um filtro simultaneamente.

**RB114 — Lançamentos futuros**
Lançamentos futuros deverão ser apresentados como previstos e diferenciados dos lançamentos registrados.

**RB115 — Parcelas individuais**
Cada parcela deverá aparecer individualmente na agenda.

**RB116 — Detalhes da movimentação**
O usuário poderá visualizar os detalhes completos de uma movimentação.

**RB117 — Ações da movimentação**
A partir dos detalhes, o usuário poderá acessar as opções de edição e exclusão.

**RB118 — Movimentações do usuário**
O usuário somente poderá visualizar movimentações pertencentes à sua própria conta.

---

## 14. Requisitos Funcionais Relacionados

* **RF09 — Consulta de receitas**
* **RF15 — Consulta de despesas**
* **RF31 — Agenda financeira**
* **RF32 — Filtro por data**
* **RF33 — Filtro por tipo**
* **RF34 — Filtro por categoria**
* **RF35 — Filtro por valor**
* **RF36 — Filtro por recorrência**
* **RF37 — Filtro por parcelamento**
* **RF38 — Período personalizado**
* **RF39 — Visualização de detalhes**
* **RF40 — Visualização de lançamentos futuros**

---

## 15. Requisitos Não Funcionais Relacionados

* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF08 — Desempenho**
* **RNF09 — Persistência**


# UC12 — Consultar Relatórios Financeiros

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário analise sua situação financeira por meio de relatórios, indicadores, gráficos, porcentagens, comparações e lançamentos futuros.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* O sistema deve possuir dados financeiros ou permitir a geração de um relatório vazio.

---

## 3. Pós-condições

* O sistema apresenta um relatório referente ao período selecionado.
* O usuário consegue visualizar receitas, despesas e saldo.
* O usuário consegue analisar a distribuição dos gastos.
* O usuário consegue visualizar lançamentos futuros.
* O usuário consegue comparar períodos.
* O usuário consegue acessar as movimentações relacionadas aos dados apresentados.

---

## 4. Períodos Disponíveis

O relatório deverá permitir os seguintes períodos:

* Hoje;
* Semana;
* Mês;
* Trimestre;
* Semestre;
* Ano;
* Período personalizado.

O usuário poderá selecionar uma data específica ou um intervalo personalizado.

Exemplo:

```text
Data inicial: 01/08/2026
Data final: 23/08/2026
```

---

## 5. Informações do Relatório

O relatório deverá apresentar:

### Resumo financeiro

* Total de receitas;
* Total de despesas;
* Saldo do período;
* Quantidade de receitas;
* Quantidade de despesas.

Exemplo:

```text
Receitas:        R$ 5.000,00
Despesas:        R$ 3.200,00
Saldo:           R$ 1.800,00

Receitas: 5 lançamentos
Despesas: 18 lançamentos
```

---

## 6. Receitas x Despesas

O relatório deverá permitir visualizar a relação entre receitas e despesas.

Essa informação será apresentada graficamente.

O sistema deverá utilizar:

* **Gráfico de linha** para representar a evolução ao longo do tempo;
* **Gráfico de pizza** para representar a composição proporcional.

---

## 7. Evolução do Saldo

O sistema deverá apresentar a evolução do saldo durante o período selecionado.

Exemplo:

```text
01/08 → R$ 1.000,00
05/08 → R$ 1.500,00
10/08 → R$ 1.200,00
15/08 → R$ 2.000,00
23/08 → R$ 1.800,00
```

O objetivo é permitir que o usuário identifique visualmente como seu saldo evoluiu durante o período.

---

## 8. Maiores Movimentações

O relatório deverá apresentar:

### Maior despesa

Exemplo:

```text
Maior despesa:
Aluguel — R$ 1.500,00
```

### Maior receita

Exemplo:

```text
Maior receita:
Salário — R$ 3.200,00
```

---

## 9. Gastos por Categoria

O sistema deverá apresentar a distribuição das despesas por categoria.

Exemplo:

```text
Alimentação     R$ 800,00 — 35%
Moradia         R$ 700,00 — 30%
Assinaturas     R$ 300,00 — 13%
Transporte      R$ 200,00 — 9%
Outros          R$ 300,00 — 13%
```

O relatório deverá apresentar tanto:

* valor absoluto;
* porcentagem do total.

---

## 10. Comparação entre Períodos

O sistema deverá permitir comparar dois períodos.

Serão disponibilizadas duas formas:

### A — Comparação automática

Exemplo:

```text
Julho x Agosto
```

O sistema poderá comparar o período atual com o período anterior equivalente.

### B — Comparação personalizada

O usuário poderá selecionar dois períodos diferentes.

Exemplo:

```text
Período 1:
01/07/2026 — 31/07/2026

Período 2:
01/08/2026 — 31/08/2026
```

O sistema deverá apresentar as diferenças entre os períodos.

Exemplo:

```text
Despesas

Julho:  R$ 3.000,00
Agosto: R$ 3.500,00

Variação: +16,67%
```

---

## 11. Lançamentos Efetivados e Futuros

O relatório deverá trabalhar com **dois modos de visualização**.

### Lançamentos efetivados

Apresenta somente movimentações que já foram efetivamente registradas.

### Lançamentos futuros

Apresenta movimentações previstas para datas futuras.

O usuário deverá possuir uma função específica para visualizar esses lançamentos.

Exemplo:

```text
Lançamentos futuros

10/09 — Salário — +R$ 3.200
10/09 — Aluguel — -R$ 1.500
15/09 — Assinatura — -R$ 50
```

Os lançamentos futuros não devem ser tratados como efetivados.

---

## 12. Parcelamentos no Relatório

O sistema deverá permitir duas formas de visualização dos parcelamentos:

### Visualização individual

Cada parcela é considerada separadamente.

Exemplo:

```text
Notebook

1/12 — R$ 300
2/12 — R$ 300
3/12 — R$ 300
```

### Visualização agrupada

O sistema poderá apresentar o parcelamento como uma única operação.

Exemplo:

```text
Notebook
Total: R$ 3.600,00
12 parcelas
```

A forma de visualização poderá ser escolhida pelo usuário.

---

## 13. Recorrências no Relatório

As despesas e receitas recorrentes deverão ser consideradas individualmente conforme forem efetivadas.

Exemplo:

```text
Aluguel — R$ 1.500
10/06 — Efetivado
10/07 — Efetivado
10/08 — Efetivado
10/09 — Futuro
```

Os lançamentos futuros poderão ser consultados separadamente.

---

## 14. Fluxo Principal

1. Usuário acessa a área de relatórios.
2. Sistema apresenta os períodos disponíveis.
3. Usuário seleciona um período.
4. Sistema busca as movimentações correspondentes.
5. Sistema calcula os indicadores financeiros.
6. Sistema calcula receitas e despesas.
7. Sistema calcula o saldo do período.
8. Sistema identifica as maiores movimentações.
9. Sistema calcula os gastos por categoria.
10. Sistema calcula as porcentagens.
11. Sistema gera os gráficos.
12. Sistema apresenta a evolução do saldo.
13. Sistema apresenta os resultados ao usuário.
14. Usuário pode consultar lançamentos futuros.
15. Usuário pode acessar os detalhes das categorias e movimentações.

---

## 15. Fluxos Alternativos

### A1 — Período personalizado

1. Usuário seleciona "Período personalizado".
2. Sistema solicita data inicial e final.
3. Usuário informa as datas.
4. Sistema valida o intervalo.
5. Sistema gera o relatório correspondente.

### A2 — Comparação de períodos

1. Usuário seleciona a opção de comparação.
2. Sistema disponibiliza a comparação automática ou personalizada.
3. Usuário seleciona os períodos.
4. Sistema calcula os indicadores de cada período.
5. Sistema calcula as diferenças e porcentagens.
6. Sistema apresenta a comparação.

### A3 — Visualização de lançamentos futuros

1. Usuário seleciona "Lançamentos futuros".
2. Sistema identifica os lançamentos previstos.
3. Sistema apresenta os lançamentos futuros.
4. O usuário pode visualizar seus detalhes.

### A4 — Consulta de categoria

1. Usuário seleciona uma categoria apresentada no relatório.
2. Sistema identifica as movimentações relacionadas.
3. Sistema apresenta as movimentações da categoria.
4. Usuário pode consultar seus detalhes.

### A5 — Nenhuma movimentação

1. Usuário seleciona um período.
2. Sistema não encontra movimentações.
3. Sistema informa que não existem dados suficientes para gerar o relatório.

Exemplo:

> "Não existem movimentações suficientes para gerar este relatório."

---

## 16. Acesso às Movimentações

O usuário poderá acessar os detalhes das movimentações a partir dos dados apresentados no relatório.

Exemplo:

```text
Alimentação
R$ 800,00 — 35%

[Ver movimentações]
```

Ao selecionar a opção, o sistema deverá apresentar as movimentações correspondentes à categoria.

---

## 17. Regras de Negócio Relacionadas

**RB119 — Períodos de relatório**
O sistema deverá disponibilizar relatórios para hoje, semana, mês, trimestre, semestre, ano e período personalizado.

**RB120 — Resumo financeiro**
O relatório deverá apresentar receitas, despesas e saldo do período.

**RB121 — Quantidade de movimentações**
O relatório deverá apresentar a quantidade de receitas e despesas do período.

**RB122 — Evolução do saldo**
O sistema deverá permitir visualizar a evolução do saldo durante o período.

**RB123 — Maior despesa**
O relatório deverá identificar a maior despesa do período.

**RB124 — Maior receita**
O relatório deverá identificar a maior receita do período.

**RB125 — Gastos por categoria**
O sistema deverá permitir visualizar os gastos agrupados por categoria.

**RB126 — Porcentagem por categoria**
O sistema deverá apresentar a participação percentual de cada categoria no total de despesas.

**RB127 — Comparação de períodos**
O usuário poderá comparar dois períodos.

**RB128 — Comparação automática**
O sistema deverá permitir comparação automática entre períodos equivalentes.

**RB129 — Comparação personalizada**
O usuário poderá escolher os dois períodos que deseja comparar.

**RB130 — Lançamentos futuros**
O relatório deverá possuir uma função específica para visualizar lançamentos futuros.

**RB131 — Separação entre efetivado e futuro**
Lançamentos futuros não deverão ser tratados como movimentações efetivadas.

**RB132 — Parcelamentos individuais**
O relatório deverá permitir visualizar parcelas individualmente.

**RB133 — Parcelamentos agrupados**
O relatório deverá permitir visualizar um parcelamento de forma agrupada.

**RB134 — Recorrências**
Lançamentos recorrentes deverão ser considerados individualmente conforme forem efetivados.

**RB135 — Consulta por categoria**
O usuário poderá acessar as movimentações relacionadas a uma categoria diretamente pelo relatório.

**RB136 — Ausência de dados**
O sistema deverá informar quando não houver dados suficientes para gerar o relatório.

---

## 18. Requisitos Funcionais Relacionados

* **RF41 — Gerar relatório financeiro**
* **RF42 — Relatório por período**
* **RF43 — Relatório personalizado**
* **RF44 — Resumo financeiro**
* **RF45 — Evolução do saldo**
* **RF46 — Identificação da maior despesa**
* **RF47 — Identificação da maior receita**
* **RF48 — Gastos por categoria**
* **RF49 — Porcentagem por categoria**
* **RF50 — Comparação de períodos**
* **RF51 — Visualização de lançamentos futuros**
* **RF52 — Visualização de parcelamentos**
* **RF53 — Consulta de movimentações por categoria**
* **RF54 — Gráficos financeiros**

---

## 19. Requisitos Não Funcionais Relacionados

* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF08 — Desempenho**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**

# UC13 — Visualizar Dashboard Financeiro

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário visualize, em uma única tela, um resumo de sua situação financeira, incluindo saldo, receitas, despesas, movimentações, lançamentos futuros e gráficos.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* O sistema deve possuir um saldo inicial, definido pelo sistema como R$ 0,00 caso o usuário não tenha configurado outro valor.

---

## 3. Pós-condições

* O usuário consegue visualizar sua situação financeira.
* O usuário consegue consultar receitas, despesas e saldo.
* O usuário consegue alterar o saldo inicial.
* O usuário consegue acessar rapidamente as principais funcionalidades do sistema.
* O usuário consegue visualizar os próximos lançamentos.
* O dashboard apresenta informações de acordo com o período selecionado.

---

## 4. Estrutura do Dashboard

O dashboard deverá apresentar, inicialmente:

```text
┌─────────────────────────────────────────────┐
│ Olá, João!                                  │
│                                             │
│ Saldo atual                                  │
│ R$ 2.500,00                                  │
│                                             │
│ Receitas        Despesas        Saldo        │
│ R$ 5.000        R$ 2.500        R$ 2.500    │
│                                             │
│ [ + Receita ] [ + Despesa ]                 │
│                                             │
│ Agenda financeira                            │
│                                             │
│ 23/08                                        │
│ + R$ 3.200 — Salário                        │
│ - R$ 150 — Alimentação                      │
│                                             │
│ Próximos lançamentos                         │
│ 10/09 — Aluguel — R$ 1.500                  │
│                                             │
│ Gráficos                                     │
│                                             │
│ [Ver todas as movimentações]                │
└─────────────────────────────────────────────┘
```

---

## 5. Mensagem de Boas-vindas

Ao acessar o dashboard, o sistema deverá apresentar uma mensagem personalizada.

Exemplo:

> "Olá, João! 👋"

O nome deverá ser obtido a partir dos dados do usuário autenticado.

---

## 6. Saldo Atual

O saldo atual deverá ser apresentado em destaque.

O cálculo deverá considerar:

```text
Saldo atual =
Saldo inicial
+ Receitas efetivadas
- Despesas efetivadas
```

Lançamentos futuros não deverão alterar o saldo atual.

---

## 7. Alteração do Saldo Inicial

O usuário poderá alterar o saldo inicial diretamente no dashboard.

### Fluxo

1. Usuário seleciona a opção de editar saldo.
2. Sistema apresenta o saldo atual.
3. Usuário informa o novo valor.
4. Sistema solicita confirmação.
5. Usuário confirma.
6. Sistema atualiza o saldo inicial.
7. Sistema recalcula o saldo atual.
8. Sistema atualiza as informações do dashboard.

O usuário poderá realizar essa alteração quantas vezes desejar.

---

## 8. Saldo Negativo

O sistema deverá permitir que o saldo fique negativo.

Exemplo:

```text
Saldo atual:
-R$ 500,00
```

Quando o saldo estiver negativo, o dashboard deverá apresentar um alerta visual para chamar a atenção do usuário.

---

## 9. Cards Financeiros

Além do saldo, o dashboard deverá apresentar cards contendo:

### Receitas

Total de receitas do período selecionado.

### Despesas

Total de despesas do período selecionado.

### Saldo

Resultado financeiro correspondente ao período selecionado.

Exemplo:

```text
Receitas
R$ 5.000,00

Despesas
R$ 3.200,00

Saldo
R$ 1.800,00
```

---

## 10. Seleção de Período

O usuário poderá selecionar o período utilizado para as informações do dashboard.

Opções:

* Hoje;
* Esta semana;
* Este mês;
* Este trimestre;
* Este semestre;
* Este ano;
* Período personalizado.

Ao alterar o período, os dados correspondentes deverão ser atualizados.

---

## 11. Agenda Financeira

A agenda financeira deverá aparecer diretamente no dashboard.

Ela será a principal forma de visualização das movimentações.

As receitas e despesas deverão aparecer juntas e organizadas por data.

O dashboard deverá apresentar inicialmente **5 movimentações**.

Exemplo:

```text
23/08/2026

+ R$ 3.200,00 — Salário
- R$ 150,00 — Alimentação

22/08/2026

- R$ 80,00 — Assinatura
+ R$ 500,00 — Freelancer

21/08/2026

- R$ 100,00 — Transporte
```

---

## 12. Visualização Completa da Agenda

O dashboard deverá possuir uma opção:

> **Ver todas as movimentações**

Ao selecionar essa opção, o usuário será direcionado para a agenda financeira completa definida no **UC11**.

---

## 13. Próximos Lançamentos

O dashboard deverá apresentar os próximos lançamentos previstos.

Exemplo:

```text
Próximos lançamentos

10/09 — Salário — +R$ 3.200
10/09 — Aluguel — -R$ 1.500
15/09 — Assinatura — -R$ 50
```

Os lançamentos futuros deverão possuir diferenciação visual indicando que são **previstos**.

---

## 14. Gráficos

O dashboard deverá apresentar gráficos resumidos das informações financeiras.

Poderão ser apresentados:

* Receitas x despesas;
* Gastos por categoria;
* Evolução do saldo.

Os dados dos gráficos deverão respeitar o período selecionado pelo usuário.

---

## 15. Ações Rápidas

O dashboard deverá possuir acesso rápido às principais operações:

```text
+ Receita
+ Despesa
Relatórios
Categorias
```

Essas opções deverão permitir que o usuário acesse rapidamente as funcionalidades correspondentes.

---

## 16. Fluxo Principal

1. Usuário realiza login.
2. Sistema autentica o usuário.
3. Sistema direciona o usuário para o dashboard.
4. Sistema apresenta a mensagem de boas-vindas.
5. Sistema calcula o saldo atual.
6. Sistema apresenta o saldo em destaque.
7. Sistema apresenta os cards financeiros.
8. Sistema apresenta o período selecionado.
9. Sistema apresenta as cinco movimentações mais relevantes do período.
10. Sistema apresenta os próximos lançamentos.
11. Sistema apresenta os gráficos.
12. Usuário pode acessar as ações rápidas.
13. Usuário pode acessar a agenda completa.
14. Usuário pode alterar o saldo inicial.

---

## 17. Fluxos Alternativos

### A1 — Alteração do período

1. Usuário seleciona outro período.
2. Sistema identifica o novo período.
3. Sistema recalcula os indicadores.
4. Sistema atualiza a agenda.
5. Sistema atualiza os gráficos.
6. Sistema atualiza os dados apresentados.

### A2 — Alteração do saldo inicial

1. Usuário seleciona a opção de editar saldo.
2. Sistema apresenta o valor atual.
3. Usuário informa o novo valor.
4. Sistema solicita confirmação.
5. Usuário confirma.
6. Sistema atualiza o saldo inicial.
7. Sistema recalcula o saldo.
8. Sistema atualiza o dashboard.

### A3 — Saldo negativo

1. Sistema identifica que o saldo é menor que zero.
2. Sistema mantém o saldo negativo.
3. Sistema apresenta um alerta visual.
4. O restante do dashboard permanece funcional.

### A4 — Nenhuma movimentação

1. Usuário acessa o dashboard.
2. Sistema não encontra movimentações no período.
3. Sistema mantém os indicadores zerados ou correspondentes ao saldo existente.
4. Sistema apresenta uma mensagem informativa na agenda.

Exemplo:

> "Nenhuma movimentação encontrada neste período."

### A5 — Acesso às movimentações

1. Usuário seleciona "Ver todas as movimentações".
2. Sistema direciona para a agenda financeira.
3. Usuário passa a utilizar as funcionalidades definidas no UC11.

---

## 18. Responsividade

O dashboard deverá ser responsivo e adaptar sua interface para:

* Computadores;
* Tablets;
* Smartphones.

Os principais elementos deverão permanecer acessíveis independentemente do tamanho da tela.

---

## 19. Regras de Negócio Relacionadas

**RB137 — Dashboard principal**
Após a autenticação, o usuário deverá ser direcionado ao dashboard.

**RB138 — Boas-vindas**
O dashboard deverá apresentar uma mensagem personalizada ao usuário.

**RB139 — Saldo atual**
O dashboard deverá apresentar o saldo atual do usuário.

**RB140 — Cálculo do saldo**
O saldo deverá considerar saldo inicial, receitas efetivadas e despesas efetivadas.

**RB141 — Saldo inicial editável**
O usuário poderá alterar o saldo inicial diretamente pelo dashboard.

**RB142 — Confirmação do saldo**
A alteração do saldo inicial deverá exigir confirmação.

**RB143 — Alteração ilimitada**
O usuário poderá alterar o saldo inicial quantas vezes desejar.

**RB144 — Saldo negativo**
O sistema deverá permitir saldo negativo.

**RB145 — Alerta de saldo negativo**
O dashboard deverá apresentar um alerta visual quando o saldo for negativo.

**RB146 — Cards financeiros**
O dashboard deverá apresentar receitas, despesas e saldo do período.

**RB147 — Período do dashboard**
Os indicadores e gráficos deverão respeitar o período selecionado.

**RB148 — Agenda no dashboard**
A agenda financeira deverá ser apresentada diretamente no dashboard.

**RB149 — Limite inicial da agenda**
O dashboard deverá apresentar inicialmente cinco movimentações.

**RB150 — Próximos lançamentos**
O dashboard deverá apresentar os próximos lançamentos previstos.

**RB151 — Lançamentos previstos**
Lançamentos futuros deverão ser visualmente diferenciados dos efetivados.

**RB152 — Gráficos**
O dashboard deverá apresentar gráficos financeiros baseados nos dados do período selecionado.

**RB153 — Ações rápidas**
O dashboard deverá disponibilizar acesso rápido às principais funcionalidades.

**RB154 — Agenda completa**
O usuário deverá poder acessar a agenda completa através do dashboard.

**RB155 — Responsividade**
O dashboard deverá ser utilizável em dispositivos móveis e desktops.

---

## 20. Requisitos Funcionais Relacionados

* **RF01 — Autenticação do usuário**
* **RF06 — Consulta de saldo**
* **RF07 — Atualização automática do saldo**
* **RF08 — Alteração do saldo inicial**
* **RF09 — Consulta de receitas**
* **RF15 — Consulta de despesas**
* **RF31 — Agenda financeira**
* **RF41 — Gerar relatório financeiro**
* **RF54 — Gráficos financeiros**
* **RF55 — Visualização de próximos lançamentos**
* **RF56 — Seleção de período no dashboard**
* **RF57 — Ações rápidas**
* **RF58 — Visualização resumida das movimentações**

---

## 21. Requisitos Não Funcionais Relacionados

* **RNF01 — Usabilidade**
* **RNF02 — Privacidade**
* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF08 — Desempenho**
* **RNF09 — Persistência**
* **RNF10 — Responsividade**
* **RNF11 — Acessibilidade**

# UC14 — Gerenciar Recorrências

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário crie, visualize, edite e cancele receitas e despesas recorrentes, automatizando lançamentos que se repetem em determinados períodos.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* Para criar uma recorrência, o usuário deve estar cadastrando uma receita ou despesa.

---

## 3. Pós-condições

* A recorrência é criada, alterada ou cancelada.
* Os lançamentos futuros são gerados conforme a configuração.
* Lançamentos futuros permanecem como previstos até suas respectivas datas.
* Lançamentos efetivados impactam o saldo.
* Alterações individuais podem criar exceções na recorrência.

---

## 4. Tipos de Recorrência

O sistema deverá disponibilizar:

* Diária;
* Semanal;
* Mensal;
* Trimestral;
* Semestral;
* Anual.

Exemplo:

```text
Salário
R$ 3.200,00
Recorrência: Mensal
```

---

## 5. Configuração da Recorrência

Ao ativar a opção de recorrência, o usuário deverá poder definir:

* Frequência;
* Data de início;
* Data de término;
* Ausência de data de término.

Exemplo:

```text
Despesa: Aluguel
Valor: R$ 1.500,00

Frequência: Mensal
Início: 10/01/2026
Fim: 10/12/2026
```

---

## 6. Recorrência sem Data de Término

O sistema deverá permitir que o usuário crie uma recorrência sem data de término.

Exemplo:

```text
Salário
R$ 3.200,00
Mensal
Início: 10/01/2026
Fim: Sem término
```

Nesse caso, a recorrência permanecerá ativa até que o usuário a altere ou cancele.

---

## 7. Fluxo Principal — Criar Recorrência

1. Usuário inicia o cadastro de uma receita ou despesa.
2. Usuário ativa a opção "Recorrência".
3. Sistema apresenta as opções de frequência.
4. Usuário seleciona a frequência.
5. Usuário informa a data de início.
6. Usuário informa uma data de término ou seleciona a opção sem término.
7. Usuário confirma o lançamento.
8. Sistema valida os dados.
9. Sistema cria a recorrência.
10. Sistema gera os lançamentos futuros correspondentes.
11. Sistema identifica os lançamentos futuros como previstos.
12. Sistema apresenta os próximos lançamentos na agenda.
13. Quando chegar a data de cada lançamento, ele será efetivado.
14. Caso seja uma receita ou despesa efetivada, o saldo será atualizado.

---

## 8. Lançamentos Futuros

Os lançamentos futuros de uma recorrência deverão ser gerados antecipadamente.

Exemplo:

```text
Aluguel — R$ 1.500,00 — Mensal

10/09 — Previsto
10/10 — Previsto
10/11 — Previsto
10/12 — Previsto
```

Esses lançamentos não deverão impactar o saldo enquanto forem apenas previstos.

Quando a data chegar:

```text
10/09 — Efetivado
10/10 — Previsto
10/11 — Previsto
10/12 — Previsto
```

O lançamento de 10/09 passará a ser considerado no saldo.

---

## 9. Fluxo de Efetivação

1. Sistema identifica que a data de um lançamento recorrente foi atingida.
2. Sistema altera o lançamento de previsto para efetivado.
3. Sistema registra a movimentação.
4. Caso seja uma receita, adiciona o valor ao saldo.
5. Caso seja uma despesa, subtrai o valor do saldo.
6. Sistema atualiza a agenda, dashboard e relatórios.

---

## 10. Edição da Recorrência

O usuário poderá editar uma recorrência já criada.

Ao editar, o sistema deverá permitir que o usuário escolha o escopo da alteração.

### Opção A — Somente este lançamento

A alteração será aplicada somente ao lançamento selecionado.

### Opção B — Este lançamento e os próximos

A alteração será aplicada ao lançamento selecionado e aos próximos lançamentos da recorrência.

Lançamentos anteriores já efetivados permanecerão inalterados.

---

## 11. Alteração Individual de Lançamento

O usuário poderá alterar individualmente um lançamento futuro.

Exemplo:

```text
Aluguel

10/09 — R$ 1.500
10/10 — R$ 1.500
10/11 — R$ 1.500
```

Usuário altera:

```text
10/10 → R$ 1.600
```

Resultado:

```text
10/09 — R$ 1.500
10/10 — R$ 1.600 ← exceção
10/11 — R$ 1.500
```

Essa alteração será tratada como uma **exceção**, não alterando automaticamente os demais lançamentos da recorrência.

---

## 12. Cancelamento da Recorrência

O usuário poderá cancelar uma recorrência.

Ao cancelar, o sistema deverá permitir que o usuário escolha como deseja tratar os lançamentos relacionados.

As opções deverão incluir:

* Cancelar somente este lançamento;
* Cancelar este lançamento e os próximos;
* Cancelar toda a recorrência.

---

## 13. Fluxo — Cancelar Somente Este Lançamento

1. Usuário seleciona um lançamento.
2. Usuário escolhe cancelar somente aquele lançamento.
3. Sistema remove ou cancela o lançamento selecionado.
4. Os demais lançamentos permanecem.
5. Caso o lançamento já tenha afetado o saldo, o impacto deverá ser revertido conforme as regras de exclusão.
6. Sistema registra a alteração.

---

## 14. Fluxo — Cancelar Este Lançamento e os Próximos

1. Usuário seleciona o lançamento.
2. Usuário escolhe cancelar o lançamento e os próximos.
3. Sistema cancela o lançamento selecionado.
4. Sistema cancela os lançamentos futuros.
5. Lançamentos anteriores já efetivados permanecem.
6. Sistema atualiza a recorrência.
7. Sistema registra a alteração.

---

## 15. Fluxo — Cancelar Toda a Recorrência

1. Usuário seleciona a opção de cancelar toda a recorrência.
2. Sistema identifica todos os lançamentos relacionados.
3. Sistema cancela a recorrência.
4. Lançamentos futuros deixam de ser considerados.
5. Lançamentos já efetivados permanecem no histórico.
6. O saldo é ajustado quando necessário.
7. Sistema registra o cancelamento.

---

## 16. Recorrências de Receitas e Despesas

Receitas e despesas poderão possuir configurações de recorrência independentes.

Exemplo:

```text
Receitas

Salário → Mensal
Freelancer → Semanal

Despesas

Aluguel → Mensal
Academia → Mensal
Seguro → Anual
```

Cada movimentação possuirá sua própria configuração.

---

## 17. Fluxos Alternativos

### A1 — Recorrência sem término

1. Usuário não informa uma data final.
2. Sistema mantém a recorrência ativa.
3. Sistema gera os lançamentos futuros conforme a configuração.
4. A recorrência permanece ativa até ser alterada ou cancelada.

### A2 — Alteração de valor

1. Usuário seleciona um lançamento futuro.
2. Usuário altera o valor.
3. Sistema registra o novo valor.
4. Sistema trata a alteração como uma exceção.
5. Os demais lançamentos permanecem com seus valores originais.

### A3 — Data de início alterada

1. Usuário edita a recorrência.
2. Altera a data inicial.
3. Sistema recalcula os lançamentos futuros.
4. Sistema atualiza os lançamentos correspondentes.

### A4 — Data de término alterada

1. Usuário edita a recorrência.
2. Altera a data final.
3. Sistema recalcula os lançamentos futuros.
4. Lançamentos fora do novo período deixam de ser considerados.

---

## 18. Regras de Negócio Relacionadas

**RB170 — Tipos de recorrência**
O sistema deverá permitir recorrências diárias, semanais, mensais, trimestrais, semestrais e anuais.

**RB171 — Data inicial**
Toda recorrência deverá possuir uma data de início.

**RB172 — Data final opcional**
O usuário poderá definir uma data de término ou deixar a recorrência sem término.

**RB173 — Geração de lançamentos**
O sistema deverá gerar os lançamentos futuros da recorrência.

**RB174 — Lançamentos previstos**
Lançamentos futuros deverão permanecer como previstos até suas respectivas datas.

**RB175 — Efetivação automática**
Ao atingir a data configurada, o lançamento deverá ser efetivado automaticamente.

**RB176 — Impacto no saldo**
Somente lançamentos efetivados deverão impactar o saldo.

**RB177 — Edição de recorrência**
O usuário poderá editar uma recorrência existente.

**RB178 — Escopo da edição**
O usuário poderá escolher se uma alteração será aplicada somente ao lançamento atual ou também aos próximos.

**RB179 — Exceções**
Alterações individuais em lançamentos futuros deverão ser tratadas como exceções.

**RB180 — Cancelamento de recorrência**
O usuário poderá cancelar uma recorrência.

**RB181 — Escopo do cancelamento**
O usuário poderá escolher o escopo do cancelamento.

**RB182 — Preservação do histórico**
Lançamentos já efetivados deverão permanecer no histórico mesmo após o cancelamento da recorrência.

**RB183 — Recorrências independentes**
Receitas e despesas poderão possuir recorrências independentes.

**RB184 — Valores variáveis**
O usuário poderá alterar individualmente o valor de lançamentos futuros.

---

## 19. Requisitos Funcionais Relacionados

* **RF19 — Criar recorrência**
* **RF20 — Configurar frequência**
* **RF21 — Definir início e término**
* **RF22 — Gerar lançamentos recorrentes**
* **RF23 — Visualizar lançamentos futuros**
* **RF24 — Efetivar lançamento recorrente**
* **RF25 — Editar recorrência**
* **RF26 — Cancelar recorrência**
* **RF27 — Criar exceção em lançamento recorrente**
* **RF31 — Agenda financeira**
* **RF07 — Atualização automática do saldo**

---

## 20. Requisitos Não Funcionais Relacionados

* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF08 — Desempenho**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**

# UC15 — Gerenciar Parcelamentos

## 1. Identificação

**Ator principal:** Usuário

**Objetivo:**
Permitir que o usuário crie, visualize, edite e exclua receitas ou despesas parceladas, gerenciando automaticamente suas parcelas futuras e seus respectivos impactos financeiros.

---

## 2. Pré-condições

* O usuário deve estar autenticado.
* O usuário deve possuir uma conta financeira.
* O usuário deve possuir uma receita ou despesa para parcelar.

---

## 3. Pós-condições

* O parcelamento é criado e suas parcelas são geradas.
* As parcelas futuras ficam registradas como previstas.
* Parcelas efetivadas impactam o saldo.
* O usuário consegue acompanhar o progresso do parcelamento.
* O usuário pode editar ou excluir parcelas conforme as opções disponíveis.

---

## 4. Aplicação

O parcelamento poderá ser utilizado tanto para:

* Receitas;
* Despesas.

Exemplo:

```text
Receita:
R$ 12.000,00 em 12 parcelas

Despesa:
R$ 3.600,00 em 12 parcelas
```

---

## 5. Dados do Parcelamento

Ao criar um parcelamento, o sistema deverá solicitar:

* Tipo da movimentação;
* Valor total;
* Quantidade de parcelas;
* Data da primeira parcela.

Exemplo:

```text
Descrição: Notebook
Tipo: Despesa
Valor total: R$ 3.600,00
Parcelas: 12x
Primeira parcela: 10/09/2026
```

---

## 6. Cálculo das Parcelas

Inicialmente, o sistema deverá calcular automaticamente o valor das parcelas.

Exemplo:

```text
R$ 1.200,00 ÷ 12 = R$ 100,00
```

Resultado:

```text
1/12 — R$ 100,00
2/12 — R$ 100,00
3/12 — R$ 100,00
...
12/12 — R$ 100,00
```

O usuário poderá posteriormente alterar o valor das parcelas, caso deseje.

---

## 7. Divisão com Valores Decimais

Quando o valor total não puder ser dividido igualmente, o sistema deverá distribuir a diferença entre as parcelas.

Exemplo:

```text
R$ 1.000,00 ÷ 3
```

Resultado:

```text
1/3 — R$ 333,33
2/3 — R$ 333,33
3/3 — R$ 333,34
```

A soma das parcelas deverá sempre corresponder ao valor total informado.

---

## 8. Frequência

Inicialmente, o parcelamento será realizado exclusivamente de forma **mensal**.

Exemplo:

```text
1ª parcela → 10/09
2ª parcela → 10/10
3ª parcela → 10/11
4ª parcela → 10/12
```

---

## 9. Geração das Parcelas

As parcelas deverão ser geradas automaticamente no momento da criação do parcelamento.

Exemplo:

```text
Compra: Notebook
Valor: R$ 3.600,00
Parcelamento: 12x

Sistema gera:

1/12
2/12
3/12
...
12/12
```

---

## 10. Parcelas Futuras

As parcelas cuja data ainda não chegou deverão ser classificadas como **previstas**.

Exemplo:

```text
10/09 — 1/12 — R$ 300 — Efetivada
10/10 — 2/12 — R$ 300 — Prevista
10/11 — 3/12 — R$ 300 — Prevista
```

Parcelas previstas não deverão afetar o saldo atual.

---

## 11. Efetivação das Parcelas

Quando chegar a data de uma parcela:

1. Sistema identifica a parcela.
2. Sistema altera seu status para efetivada.
3. Sistema registra a movimentação.
4. Caso seja uma receita, adiciona o valor ao saldo.
5. Caso seja uma despesa, subtrai o valor do saldo.
6. Sistema atualiza dashboard, agenda e relatórios.

---

## 12. Visualização na Agenda

Cada parcela deverá aparecer individualmente na agenda.

Exemplo:

```text
10/09
Notebook — Parcela 1/12 — R$ 300,00

10/10
Notebook — Parcela 2/12 — R$ 300,00

10/11
Notebook — Parcela 3/12 — R$ 300,00
```

---

## 13. Identificação das Parcelas

Cada parcela deverá possuir uma identificação visual indicando sua posição no parcelamento.

Exemplo:

```text
Parcela 3/12
```

Isso deverá permitir ao usuário identificar facilmente:

* Número da parcela atual;
* Quantidade total de parcelas.

---

## 14. Progresso do Parcelamento

O sistema deverá apresentar o progresso do parcelamento.

Exemplo:

```text
Notebook
R$ 3.600,00

3 de 12 parcelas pagas
9 parcelas restantes

Valor restante:
R$ 2.700,00
```

Para receitas, a mesma lógica deverá ser aplicada.

Exemplo:

```text
Projeto Freelancer
R$ 6.000,00

4 de 6 parcelas recebidas
2 parcelas restantes

Valor restante:
R$ 2.000,00
```

---

## 15. Edição do Parcelamento

O usuário poderá editar um parcelamento existente.

Ao editar, o sistema deverá permitir escolher o escopo da alteração.

### Opção A — Somente esta parcela

A alteração será aplicada somente à parcela selecionada.

### Opção B — Esta parcela e as futuras

A alteração será aplicada à parcela selecionada e às parcelas futuras.

Parcelas anteriores já efetivadas permanecerão inalteradas.

---

## 16. Alteração Individual de Parcela

O usuário poderá alterar uma parcela futura individualmente.

Exemplo:

```text
1/12 — R$ 100,00
2/12 — R$ 100,00
3/12 — R$ 150,00 ← alteração
4/12 — R$ 100,00
```

Essa alteração deverá ser tratada como uma **exceção**.

As demais parcelas permanecerão com seus valores originais.

---

## 17. Exclusão de Parcelas

O usuário poderá excluir:

* Somente uma parcela;
* Uma parcela e todas as parcelas futuras.

Exemplo:

```text
[Excluir esta parcela]

[Excluir esta e as próximas]
```

---

## 18. Parcelas Efetivadas e Exclusão

Quando parcelas futuras forem excluídas, as parcelas já efetivadas deverão permanecer no histórico.

Exemplo:

```text
1/12 — Efetivada — R$ 100
2/12 — Efetivada — R$ 100
3/12 — Efetivada — R$ 100

4/12 — Excluída
5/12 — Excluída
...
12/12 — Excluída
```

A exclusão de parcelas já efetivadas **não deverá devolver automaticamente o valor ao saldo**.

---

## 19. Fluxo Principal — Criar Parcelamento

1. Usuário inicia uma receita ou despesa.
2. Usuário seleciona a opção de parcelamento.
3. Sistema solicita o valor total.
4. Sistema solicita a quantidade de parcelas.
5. Sistema solicita a data da primeira parcela.
6. Sistema calcula o valor das parcelas.
7. Sistema apresenta uma prévia.
8. Usuário confirma.
9. Sistema gera as parcelas.
10. Sistema identifica as parcelas futuras como previstas.
11. Sistema registra a primeira parcela conforme sua data.
12. Sistema apresenta as parcelas na agenda.
13. Sistema atualiza os indicadores financeiros quando parcelas forem efetivadas.

---

## 20. Fluxos Alternativos

### A1 — Usuário altera o valor da parcela

1. Sistema calcula automaticamente as parcelas.
2. Usuário decide alterar o valor.
3. Usuário informa o novo valor.
4. Sistema valida a alteração.
5. Sistema atualiza a parcela conforme a configuração escolhida.
6. Caso necessário, a alteração é registrada como exceção.

### A2 — Alteração somente desta parcela

1. Usuário seleciona uma parcela.
2. Seleciona "Alterar somente esta".
3. Sistema altera somente a parcela.
4. As demais permanecem inalteradas.

### A3 — Alteração desta parcela e futuras

1. Usuário seleciona uma parcela.
2. Seleciona "Alterar esta e as próximas".
3. Sistema altera a parcela selecionada.
4. Sistema altera as parcelas futuras.
5. Parcelas anteriores permanecem inalteradas.

### A4 — Exclusão de uma parcela

1. Usuário seleciona uma parcela.
2. Seleciona "Excluir esta parcela".
3. Sistema remove/cancela a parcela.
4. As demais permanecem.

### A5 — Exclusão desta e das futuras

1. Usuário seleciona uma parcela.
2. Seleciona "Excluir esta e as próximas".
3. Sistema cancela a parcela selecionada.
4. Sistema cancela as parcelas futuras.
5. Parcelas já efetivadas permanecem no histórico.

---

## 21. Relatórios

Os parcelamentos deverão ser apresentados nos relatórios de duas formas:

### Individual

Cada parcela será apresentada separadamente.

```text
Notebook

Parcela 1/12 — R$ 300
Parcela 2/12 — R$ 300
Parcela 3/12 — R$ 300
```

### Agrupada

O sistema poderá apresentar o parcelamento como uma única operação.

```text
Notebook
Total: R$ 3.600
12 parcelas
```

---

## 22. Regras de Negócio Relacionadas

**RB185 — Parcelamento de receitas e despesas**
O sistema deverá permitir parcelamento para receitas e despesas.

**RB186 — Dados obrigatórios**
Um parcelamento deverá possuir valor total, quantidade de parcelas e data da primeira parcela.

**RB187 — Cálculo automático**
O sistema deverá calcular automaticamente o valor das parcelas.

**RB188 — Alteração manual**
O usuário poderá alterar posteriormente o valor das parcelas.

**RB189 — Distribuição de centavos**
Quando a divisão não for exata, o sistema deverá distribuir os centavos garantindo que a soma das parcelas corresponda ao valor total.

**RB190 — Frequência mensal**
Inicialmente, os parcelamentos terão frequência mensal.

**RB191 — Geração automática**
As parcelas deverão ser geradas automaticamente após a criação do parcelamento.

**RB192 — Parcelas previstas**
Parcelas futuras deverão permanecer como previstas.

**RB193 — Impacto no saldo**
Somente parcelas efetivadas deverão impactar o saldo.

**RB194 — Agenda**
As parcelas deverão aparecer individualmente na agenda.

**RB195 — Identificação**
Cada parcela deverá apresentar sua posição dentro do parcelamento.

**RB196 — Progresso**
O sistema deverá apresentar o progresso do parcelamento.

**RB197 — Edição**
O usuário poderá editar um parcelamento existente.

**RB198 — Escopo da edição**
O usuário poderá escolher entre alterar somente a parcela selecionada ou a parcela e as futuras.

**RB199 — Exceções**
Alterações individuais deverão ser tratadas como exceções.

**RB200 — Exclusão**
O usuário poderá excluir uma parcela ou uma parcela e todas as futuras.

**RB201 — Histórico**
Parcelas já efetivadas deverão permanecer no histórico quando parcelas futuras forem excluídas.

**RB202 — Exclusão de parcela efetivada**
A exclusão de uma parcela efetivada não deverá devolver automaticamente seu valor ao saldo.

**RB203 — Relatórios individuais**
Parcelamentos poderão ser visualizados parcela por parcela nos relatórios.

**RB204 — Relatórios agrupados**
Parcelamentos poderão ser visualizados de forma agrupada nos relatórios.

---

## 23. Requisitos Funcionais Relacionados

* **RF28 — Criar parcelamento**
* **RF29 — Calcular parcelas**
* **RF30 — Gerar parcelas futuras**
* **RF31 — Visualizar parcelas na agenda**
* **RF32 — Efetivar parcela**
* **RF33 — Acompanhar progresso do parcelamento**
* **RF34 — Editar parcelamento**
* **RF35 — Alterar parcela individual**
* **RF36 — Excluir parcela**
* **RF37 — Excluir parcela e futuras**
* **RF38 — Visualizar parcelamento agrupado**
* **RF39 — Visualizar parcelas individualmente**

---

## 24. Requisitos Não Funcionais Relacionados

* **RNF03 — Integridade**
* **RNF04 — Validação**
* **RNF06 — Manutenibilidade**
* **RNF07 — Escalabilidade**
* **RNF08 — Desempenho**
* **RNF09 — Persistência**
* **RNF10 — Rastreabilidade**