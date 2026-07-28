# Differenza — Redesign

<p align="center">
  <img src="https://raw.githubusercontent.com/WessYu/WessYu/main/readme-assets/differenza-redesign-cover.svg" alt="Differenza Redesign" width="100%" />
</p>

<p align="center"><strong>Redesign de experiência para salão e barbearia com serviços, agendamento e gestão de atendimentos.</strong></p>

<p align="center"><a href="https://wessyu.github.io/differenza-redesign/">Live Demo</a> · <a href="https://wessyu-arquivo.vercel.app/">Portfólio</a></p>

## Demo

<p align="center"><img src="https://raw.githubusercontent.com/WessYu/WessYu/main/readme-assets/differenza-redesign-demo.gif" alt="Fluxo animado do Differenza" width="720" /></p>

## Interface

<p align="center"><img src="https://raw.githubusercontent.com/WessYu/WESSYU-ARQUIVO/main/public/projects/differenza/after.webp" alt="Redesign do Differenza" width="100%" /></p>

## Sobre

O projeto revisa uma interface anterior com foco em **hierarquia, clareza, navegação e percepção premium**. Além do redesign visual, a aplicação possui fluxo de agendamento e uma área administrativa para acompanhar solicitações.

## Funcionalidades

- catálogo e filtro de serviços;
- solicitação de agendamento;
- continuidade do atendimento pelo WhatsApp;
- API REST para criar e gerenciar solicitações;
- painel com métricas, filtros e status;
- persistência em `data/appointments.json`;
- validação no servidor;
- rate limiting;
- layout responsivo.

## Executando localmente

```bash
git clone https://github.com/WessYu/differenza-redesign.git
cd differenza-redesign
npm start
```

A aplicação fica disponível em `http://localhost:3000`.

## API

```text
GET   /api/health
POST  /api/appointments
GET   /api/appointments
PATCH /api/appointments/:id
```

As rotas administrativas exigem `X-Admin-Token`.

## Autor

**Wesley Cruz**  
[GitHub](https://github.com/WessYu) · [Portfólio](https://wessyu-arquivo.vercel.app/)
