# Limpeza Geral do Docker

## Limpeza Completa (tudo de uma vez)

```bash
docker system prune -a --volumes
```

## Limpeza Seletiva

```bash
# Remover containers parados
docker container prune

# Remover imagens não utilizadas
docker image prune -a

# Remover volumes não utilizados
docker volume prune

# Remover networks não utilizadas
docker network prune

# Remover build cache
docker builder prune
```

## Comandos Úteis para Análise Antes da Limpeza

```bash
# Ver espaço usado pelo Docker
docker system df

# Listar containers (incluindo parados)
docker ps -a

# Listar imagens
docker images -a

# Listar volumes
docker volume ls
```

## Limpeza Forçada (sem confirmação)

```bash
docker system prune -a --volumes -f
```

## ⚠️ Atenção

O comando `docker system prune -a --volumes` remove:

- Todos os containers parados
- Todas as imagens sem pelo menos um container associado
- Todos os volumes não utilizados
- Todas as networks não utilizadas
- Todo o build cache

**Use com cuidado em ambientes de produção!**
