# API REST

## Endpoints

| Método | Rota                 | Descrição                                       |
| ------ | -------------------- | ----------------------------------------------- |
| GET    | `/api/health`        | healthcheck                                     |
| GET    | `/api/tools`         | categorias + catálogo completo (com perguntas)  |
| GET    | `/api/tools/{id}`    | detalhe de uma ferramenta                       |
| POST   | `/api/generate`      | gera comandos a partir das respostas            |
| GET    | `/`                  | frontend SPA                                    |

## Exemplo de geração

```bash
curl -s -X POST http://localhost:8080/api/generate \
  -H 'Content-Type: application/json' \
  -d '{
    "toolId": "nmap",
    "answers": {
      "targets": "10.10.10.0/24",
      "scanType": "aggr",
      "verbose": "true"
    }
  }'
```

Resposta:

```json
{
  "toolId": "nmap",
  "toolName": "Nmap",
  "risk": "medium",
  "commands": [
    { "title": "Varredura principal", "language": "shell",
      "code": "nmap -A -vv 10.10.10.0/24", "hint": "…" }
  ],
  "notes": ["…"],
  "warnings": ["Varredura de redes sem autorização é ilegal…"]
}
```

## Campos da resposta de `/api/generate`

| Campo      | Tipo   | Descrição                                       |
| ---------- | ------ | ----------------------------------------------- |
| `toolId`   | string | Identificador da ferramenta.                    |
| `toolName` | string | Nome de exibição da ferramenta.                 |
| `risk`     | string | Nível de risco (`low`, `medium`, `high`).       |
| `commands` | array  | Lista de comandos (`title`, `language`, `code`, `hint`). |
| `notes`    | array  | Notas complementares.                           |
| `warnings` | array  | Alertas de risco/legalidade.                    |
