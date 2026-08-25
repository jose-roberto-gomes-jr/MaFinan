
## 3. Modelagem

### 3.1 Modelo de Dados

**Tabela `users`**

| Campo | Tipo | Observação |
|---|---|---|
| id | SERIAL PK | |
| name | VARCHAR(100) | |
| email | VARCHAR(150) | UNIQUE, NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| created_at | TIMESTAMP | default now() |

**Tabela `transactions`**

| Campo | Tipo | Observação |
|---|---|---|
| id | SERIAL PK | |
| user_id | INTEGER FK → users.id | NOT NULL |
| description | VARCHAR(255) | NOT NULL |
| amount | NUMERIC(10,2) | NOT NULL |
| type | VARCHAR(10) | 'income' ou 'expense' |
| category | VARCHAR(50) | ex: alimentação, transporte, lazer |
| date | DATE | NOT NULL |
| created_at | TIMESTAMP | default now() |

**Relação:** 1 usuário → N transações

### 3.2 Endpoints da API

```
POST   /auth/register      → cria usuário
POST   /auth/login         → autentica, retorna token

GET    /transactions       → lista (com filtros ?category=&start=&end=)
POST   /transactions       → cria
GET    /transactions/{id}  → detalhe
PUT    /transactions/{id}  → edita
DELETE /transactions/{id}  → exclui

GET    /summary            → retorna {total_income, total_expense, balance}
```

### 3.3 Estrutura de pastas

```
MaFinan/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   ├── auth.py
│   │   └── routers/
│   │       ├── transactions.py
│   │       └── summary.py
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── docs/
│   └── requisitos-planejamento-modelagem.md
└── README.md
```

---

## 4. Status do Projeto

- [x] Levantamento de Requisitos
- [x] Planejamento
- [x] Modelagem
- [ ] Codificação
- [ ] Testes
- [ ] Implantação
- [ ] Manutenção