MaFinan — Documentação de Projeto

Sistema web simples de controle de gastos pessoais (entradas/saídas), desenvolvido como projeto de estudo e prática.

Stack: HTML/CSS/JS puro (frontend) + Python/FastAPI (backend) + PostgreSQL + Docker (opcional)

1. Levantamento de Requisitos
1.1 Requisitos Funcionais (RF)
ID	Descrição
RF01	Usuário pode se cadastrar e fazer login
RF02	Usuário pode registrar uma transação (entrada ou saída) com: descrição, valor, categoria, data
RF03	Usuário pode listar suas transações
RF04	Usuário pode editar uma transação
RF05	Usuário pode excluir uma transação
RF06	Usuário pode ver um resumo (total de entradas, saídas e saldo)
RF07	Usuário pode filtrar transações por categoria e/ou período
1.2 Requisitos Não Funcionais (RNF)
ID	Descrição
RNF01	API RESTful (FastAPI)
RNF02	Dados persistidos em PostgreSQL
RNF03	Senha de usuário armazenada com hash (nunca em texto puro)
RNF04	Interface simples, responsiva, sem frameworks JS
1.3 Fora de escopo (v1)

Múltiplas moedas, relatórios avançados, gráficos complexos, notificações, apps mobile, múltiplos usuários compartilhando conta, orçamento/metas. (Podem virar v2.)