
# PoolFocus

**PoolFocus** é um MVP de gestão colaborativa de tempo de tela para famílias e grupos. Cada membro possui um limite diário dentro de um *pool* e, ao atingir o limite local, precisa solicitar minutos adicionais que só são liberados mediante **aprovação unânime** dos demais integrantes do grupo, com registro auditável de todas as ações.

---

## Funcionalidades do MVP

- **Autenticação segura:** cadastro e login com hash de senha via `bcrypt` e emissão de tokens JWT (`OAuth2PasswordBearer`).
- **Pools familiares/grupais:** criação de grupos, adição de membros por e-mail e controle de papéis (admin/membro).
- **Limite diário por membro:** definição de `base_minutes`, acompanhamento de `used_minutes` e acúmulo de `bonus_minutes` por data.
- **Solicitação e votação unânime:** qualquer voto `reject` encerra a solicitação imediatamente; a aprovação ocorre somente quando todos os demais membros do pool votam `approve`.
- **Bloqueio local no app Android:** ao atingir `used_minutes >= base_minutes + bonus_minutes`, o aplicativo ativa o estado de bloqueio interno até que um pedido extra seja aprovado.
- **Histórico auditável:** trilha imutável (`audit_logs`) registrando criação de pools, membros adicionados, alterações de limites, pedidos, votos e decisões finais.
- **Infraestrutura e qualidade:** migrations com Alembic, CORS configurável, testes automatizados com `pytest` e pipeline CI no GitHub Actions.

---

## Arquitetura

```text
PoolFocus/
├── .github/workflows/ci.yml   # CI: testes FastAPI + build Gradle Android
├── backend/
│   ├── alembic/               # Migrations do banco PostgreSQL
│   ├── app/
│   │   ├── config.py          # Configurações via variáveis de ambiente
│   │   ├── database.py        # Engine e sessão SQLAlchemy
│   │   ├── models.py          # Modelos ORM (User, Pool, DailyLimit, TimeRequest, AuditLog)
│   │   ├── schemas.py         # Contratos de entrada/saída Pydantic
│   │   ├── security.py        # Hash bcrypt e validação JWT
│   │   ├── crud.py            # Regras de negócio (unanimidade, limites, auditoria)
│   │   └── main.py            # Rotas REST FastAPI e middleware CORS
│   ├── tests/                 # Testes de integração da API
│   ├── Dockerfile
│   └── requirements.txt
├── android/                   # App nativo Kotlin + Jetpack Compose (Gradle)
├── docker-compose.yml         # Orquestração PostgreSQL 16 + API FastAPI
└── LICENSE                    # Licença MIT
```

### Fluxo de Decisão

1. O membro registra o uso diário ou atinge o teto (`base_minutes + bonus_minutes`).
2. O aplicativo exibe o bloqueio local e permite abrir uma `TimeRequest` informando minutos extras e motivo.
3. Os demais membros ativos do pool votam `approve` ou `reject` em `POST /requests/{request_id}/votes`.
4. Quando o último membro elegível aprova, o backend soma `extra_minutes` em `bonus_minutes` do dia atual e grava o evento `REQUEST_APPROVED_UNANIMOUS` em `audit_logs`.

---

## Como Executar

### 1. Backend e Banco de Dados (Docker Compose)

1. Copie o arquivo de exemplo de ambiente caso queira personalizar segredos:
   ```bash
   cp backend/.env.example backend/.env
   ```
2. Suba o PostgreSQL e a API (as migrations Alembic rodam automaticamente na inicialização):
   ```bash
   docker compose up --build
   ```
3. Acesse:
   - API: `http://localhost:8000`
   - Documentação Swagger UI: `http://localhost:8000/docs`
   - Healthcheck: `http://localhost:8000/health`

### 2. Testes Automatizados (Backend)

```bash
cd backend
pip install -r requirements.txt
DATABASE_URL=sqlite:// pytest tests/test_poolfocus.py -v
```

### 3. Aplicativo Android (Kotlin + Jetpack Compose)

1. Abra a pasta `android/` no Android Studio ou compile via linha de comando:
   ```bash
   cd android
   gradle assembleDebug
   ```
2. Execute em um emulador Android (API 26+). O cliente já aponta para `http://10.0.2.2:8000`, que redireciona ao `localhost:8000` da máquina host.

---

## Principais Endpoints REST

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/auth/register` | Cadastra um novo usuário |
| `POST` | `/auth/login` | Autentica e retorna o JWT (`access_token`) |
| `GET` | `/auth/me` | Retorna os dados do usuário autenticado |
| `POST` | `/pools` | Cria um novo pool e define o criador como admin |
| `GET` | `/pools` | Lista os pools dos quais o usuário participa |
| `POST` | `/pools/{pool_id}/members` | Adiciona um membro ao pool por e-mail (apenas admin) |
| `POST` | `/pools/{pool_id}/limits` | Define ou atualiza limite diário (`base_minutes` e `used_minutes`) |
| `GET` | `/pools/{pool_id}/limits` | Consulta os limites diários do pool |
| `POST` | `/pools/{pool_id}/requests` | Cria uma solicitação de tempo adicional |
| `GET` | `/pools/{pool_id}/requests` | Lista as solicitações e votos do pool |
| `POST` | `/requests/{request_id}/votes` | Registra voto (`approve` ou `reject`) em uma solicitação |
| `GET` | `/pools/{pool_id}/history` | Consulta o histórico auditável do pool |

---

## Limitações do Android neste MVP

Este MVP **não simula nem reivindica controle global do sistema operacional Android**. Por restrições de segurança e privacidade da plataforma:

- **Bloqueio restrito ao próprio app:** o bloqueio implementado atua exclusivamente sobre o fluxo interno do aplicativo **PoolFocus** ao atingir o limite configurado.
- **Monitoramento de terceiros exige APIs privilegiadas:** ler o tempo real de uso de outros aplicativos instalados requer integração explícita com `UsageStatsManager` (`android.permission.PACKAGE_USAGE_STATS`), concedida manualmente pelo usuário nas configurações de *Acesso de uso* do aparelho.
- **Bloqueio de outros aplicativos exige mecanismos especiais:** impedir a abertura de apps externos demanda `DevicePolicyManager` (modo *Device Owner* / gerenciamento corporativo ou controle parental dedicado), `AccessibilityService` ou permissão de sobreposição (`SYSTEM_ALERT_WINDOW`), sujeitos a políticas rigorosas de revisão da Google Play.

---

## Licença

Distribuído sob a licença **MIT**. Consulte o arquivo [`LICENSE`](LICENSE) para mais detalhes.
