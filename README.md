# SaaS Barber API

API REST de um SaaS para barbearias, feita em Java com Quarkus: cadastro de barbearias, barbeiros, serviços e clientes, e agendamento de horários.

## Sobre

Cada barbearia tem seus barbeiros, serviços (com preço e duração) e clientes. O cliente se cadastra e agenda um serviço com um barbeiro; a API calcula o fim do atendimento pela duração do serviço e recusa o horário se o barbeiro já estiver ocupado. O agendamento nasce pendente e o barbeiro ou o administrador confirma ou cancela.

Perfis de acesso (JWT):

- `ADMIN`: gerencia barbearias, barbeiros, serviços, clientes e usuários.
- `BARBEIRO`: vê a própria agenda e o dashboard, confirma e cancela agendamentos.
- `CLIENTE`: consulta barbearias, barbeiros e serviços e faz agendamentos.

## Funcionalidades

- Login com JWT assinado por chave RSA e senha com BCrypt.
- Cadastro público de cliente.
- CRUD de barbearias, barbeiros, serviços e usuários, com desativação em vez de exclusão.
- Agendamento com checagem de conflito de horário do barbeiro.
- Status do agendamento: `PENDENTE`, `CONFIRMADO` e `CANCELADO`.
- Dashboard da barbearia: agendamentos de hoje, atendimentos ativos, faturamento do dia, barbeiros ativos e próximos agendamentos.
- Upload de imagens para o Cloudflare R2 (API compatível com S3).
- Dados iniciais de exemplo em `import.sql`.

## Endpoints principais

| Método | Rota | O que faz |
| --- | --- | --- |
| POST | `/auth/login` | Login, devolve o token JWT |
| POST | `/clientes` | Cadastro público de cliente |
| GET/POST | `/barbearias` | Lista e cadastra barbearias |
| GET/PUT/DELETE | `/barbearias/{id}` | Busca, atualiza ou desativa uma barbearia |
| POST | `/barbeiros` | Cadastra um barbeiro |
| GET | `/barbeiros/barbearia/{barbeariaId}` | Barbeiros de uma barbearia |
| POST | `/servicos` | Cadastra um serviço |
| GET | `/servicos/barbearia/{barbeariaId}` | Serviços de uma barbearia |
| POST | `/agendamentos` | Cria um agendamento |
| GET | `/agendamentos/barbearia/{barbeariaId}` | Agendamentos da barbearia |
| GET | `/agendamentos/barbeiro/{barbeiroId}` | Agenda de um barbeiro |
| PUT | `/agendamentos/{id}/confirmar` | Confirma o agendamento |
| PUT | `/agendamentos/{id}/cancelar` | Cancela o agendamento |
| GET | `/dashboard` | Indicadores da barbearia |
| POST | `/usuarios` | Cria usuário (admin) |
| POST | `/upload` | Envia uma imagem para o R2 e devolve a URL |

## Tecnologias

- Java 21
- Quarkus 3.30 (REST, Jackson, Hibernate ORM com Panache, Hibernate Validator, SmallRye JWT)
- PostgreSQL
- jBCrypt
- AWS SDK for Java (S3) apontado para o Cloudflare R2

## Como rodar

> **Chaves do JWT:** antes de rodar pela primeira vez, gere o par de chaves de desenvolvimento com `./scripts/gerar-chaves-jwt.sh` (ficam em `keys/`, fora do git). Em produção, aponte `JWT_PRIVATE_KEY_LOCATION` e `JWT_PUBLIC_KEY_LOCATION` para as chaves do servidor.

Pré-requisitos: JDK 21 e PostgreSQL rodando em `localhost:5432` com um banco `barber` (usuário e senha em `src/main/resources/application.properties`).

```bash
./mvnw quarkus:dev
```

A API sobe em `http://localhost:8080`. O schema é recriado a cada início (`drop-and-create`) e carrega os dados de `import.sql`. O CORS libera `http://localhost:3000`, onde roda o front.

## Variáveis de ambiente

- `R2_ACCESS_KEY`, `R2_SECRET_KEY`: credenciais do Cloudflare R2 para o upload de imagens.

## Estrutura

```
src/main/java/br/com/saasbarber/
  config/       filtro de CORS
  domain/       entidades (Barbearia, Barbeiro, Servico, Cliente, Agendamento, Usuario) e enums
  dto/          requests e responses
  repository/   repositórios Panache
  resource/     endpoints REST
  service/      regras de negócio, token JWT e storage R2
src/main/resources/
  application.properties
  import.sql
```

## Projetos relacionados

- Front-end: [saas-barber-front](https://github.com/rafaelsdiniz/saas-barber-front)

---

Desenvolvido por [Rafael Diniz](https://www.rafaeldiniz.dev).
