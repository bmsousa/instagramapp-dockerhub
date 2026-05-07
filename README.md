# Instagram-like frontend em Python + Docker

Projeto em Flask com interface inspirada no Instagram e endpoint de autenticação.

## Funcionalidades
- Página de login
- Feed com stories, sidebar e sugestões
- Sessão com Flask
- Endpoints JSON de autenticação
- Dockerfile e docker-compose

## Endpoints
- `POST /api/auth/login`
- `GET /api/auth/me`
- `POST /api/auth/logout`
- `GET /login`
- `GET /feed`

## Credenciais demo
- Utilizador: `demo`
<!-- - Password: `demo123` -->

## Executar com Docker
```bash
docker compose -f docker-compose.yml up -d
```

Abrir: `http://localhost:8080`


## Parando a Execução do Docker
```bash
docker compose -f docker-compose.yml down
```


## Exemplo de autenticação
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"demo","password":""}'
```
