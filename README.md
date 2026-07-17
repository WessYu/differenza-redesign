# Differenza

Redesign do site do Differenza Espaço de Beleza, com agendamento, painel administrativo e persistência local.

## Executando localmente

Requer Node.js 20 ou superior.

```powershell
npm start
```

A aplicação fica disponível em `http://localhost:3000`.

Para definir um token administrativo no PowerShell:

```powershell
$env:DIFFERENZA_ADMIN_TOKEN="troque-por-um-token-seguro"
npm start
```

## Funcionalidades

- Filtro de serviços
- Solicitação de agendamento
- API REST para criar, listar e atualizar solicitações
- Continuação do atendimento pelo WhatsApp
- Painel com métricas, filtros e gestão de status
- Persistência em `data/appointments.json`
- Validação no servidor, limite de payload e rate limiting

## API

- `GET /api/health`
- `POST /api/appointments`
- `GET /api/appointments` — requer `X-Admin-Token`
- `PATCH /api/appointments/:id` — requer `X-Admin-Token`

Em produção, configure HTTPS, um token administrativo e um banco de dados adequado.
