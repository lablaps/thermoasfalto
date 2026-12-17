# Front Thermoasfalto (Vite + nginx) no srv1

Imagem estática do front (build Vite em `node:22-alpine`, servida por
`nginx:1.27-alpine` na porta `8080`), publicada via Traefik na rede
`uemaia-edge`. A API já roda separada em `https://rssf-api.lapslab.com.br`.

## Deploy no srv1

Checkout do repositório em `/opt/uemaia/src/thermoasfalto`:

```bash
cd /opt/uemaia/src/thermoasfalto
git pull
docker compose -f deploy/srv1/compose.yml up -d --build
```

Verificar o estado:

```bash
docker compose -f deploy/srv1/compose.yml ps
docker logs rssf-front
```

## Smoke test

Via Traefik/rede edge (host `rssf.lapslab.com.br`):

```bash
curl -i -H "Host: rssf.lapslab.com.br" http://127.0.0.1/
```

Direto no container (saída `index.html` e status `200`):

```bash
docker exec rssf-front wget -qO- http://127.0.0.1:8080/
docker inspect --format '{{.State.Health.Status}}' rssf-front
```

## Nota: `VITE_API_BASE_URL` é em build time

O Vite embute `VITE_API_BASE_URL` no bundle durante o build
(default `https://rssf-api.lapslab.com.br`, via `ARG` no `Dockerfile`).
**Trocar a URL exige rebuild da imagem** — não adianta alterar env em
runtime:

```bash
docker compose -f deploy/srv1/compose.yml build --no-cache
docker compose -f deploy/srv1/compose.yml up -d
```

## Rollback

```bash
docker compose -f deploy/srv1/compose.yml down
```

Depois, reverter a rota/DNS no repo `devops` (PR companion) para voltar
a apontar para o serviço anterior (Vercel).
