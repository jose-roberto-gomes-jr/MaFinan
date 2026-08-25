## 2. Planejamento

### 2.1 Arquitetura

```
Frontend (HTML/CSS/JS puro)
      ↓ fetch (HTTP/JSON)
Backend (FastAPI)
      ↓ SQL
PostgreSQL
```

### 2.2 Módulos do backend

- **auth** — cadastro/login (hash de senha, autenticação)
- **transactions** — CRUD de transações
- **summary** — cálculo de totais/saldo

### 2.3 Cronograma de codificação

1. Setup do projeto (estrutura de pastas, FastAPI rodando, conexão com Postgres)
2. Modelagem do banco (tabelas)
3. Backend: endpoints de auth
4. Backend: endpoints de transações (CRUD)
5. Backend: endpoint de resumo/saldo
6. Frontend: tela de login/cadastro
7. Frontend: tela principal (listar, adicionar, editar, excluir transações + resumo)
8. Testes
9. Docker (empacotar tudo)
10. Deploy/implantação simples (opcional)

### 2.4 Ferramentas

- **Backend:** Python + FastAPI + SQLAlchemy (ORM) + Pydantic
- **Banco:** PostgreSQL
- **Frontend:** HTML/CSS/JS puro (fetch para consumir a API)
- **Versionamento:** Git/GitHub
- **Containerização:** Docker + docker-compose

---
