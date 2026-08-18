UC01 — Criar conta
UC02 — Realizar login
UC03 — Configurar saldo inicial
UC04 — Cadastrar receita
UC05 — Editar receita
UC06 — Excluir receita
UC07 — Cadastrar despesa
UC08 — Editar despesa
UC09 — Excluir despesa
UC10 — Consultar saldo
UC11 — Criar categoria
UC12 — Configurar recorrência
UC13 — Cadastrar movimentação parcelada
UC14 — Consultar agenda financeira
UC15 — Consultar relatório
UC16 — Visualizar gráficos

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
