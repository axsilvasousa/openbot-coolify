# openbot-coolify
Config para rodar openbot dentro do coolify

## Passos no Coolify
1 - Suba os dois arquivos em um repositório Git.
2 - Projeto → Ambiente → + New → repositório → build Docker Compose.
3 - Base Directory: /
4 - Docker Compose Location: /compose.coolify.yaml
5 - Ative Preserve repository during deployment em General > Build pipeline (para o ./seccomp.json existir no deploy).
6 - Não adicione domínio nem portas.

Deploy e depois rode o login no terminal do container:
```sh docker exec -it <container-openbot> openbot login```
