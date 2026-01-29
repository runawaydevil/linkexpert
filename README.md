# LinkExpert

Serviço de bookmarks pessoal, minimalista e rápido. Fork independente.

**Produção:** [https://links.expert](https://links.expert)  
**Contacto:** [runawaydevil@pm.me](mailto:runawaydevil@pm.me)  
**Repositório:** [https://github.com/runawaydevil/linkexpert](https://github.com/runawaydevil/linkexpert)

## Como subir (Docker)

```bash
docker compose up -d --build
```

A aplicação fica disponível na porta **8332** (ex.: http://localhost:8332). Ver [docker-compose.yml](docker-compose.yml) e [Dockerfile](Dockerfile).

## Configuração em produção (links.expert)

Em produção em **https://links.expert**, defina `general.root_url` = `https://links.expert` para que feeds, Open Graph e links absolutos fiquem corretos:

- **Admin > Configuração** (campo correspondente), ou  
- Edição direta em `data/config.php`.

## Licença

MIT.
