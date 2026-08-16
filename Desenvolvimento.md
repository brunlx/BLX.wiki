# Desenvolvimento

## Estrutura do repositório

```
BLX/
├── cmd/
│   ├── server/main.go            # entrypoint + graceful shutdown
│   └── genicon/main.go           # gerador do ícone (assets/icon.ico)
├── internal/
│   ├── api/                      # handlers HTTP, middleware, testes
│   │   ├── server.go
│   │   └── handlers.go
│   ├── static/                   # frontend embutido via go:embed
│   │   └── web/
│   │       ├── index.html
│   │       └── assets/{styles.css, app.js, blx-logo.png}
│   └── tools/                    # catálogo + motor de geração
│       ├── catalog.go            # modelos, validação, registro
│       ├── tools.go              # definições das 24 ferramentas
│       ├── generators.go         # geração de comandos por ferramenta
│       └── helpers.go            # shell-quoting e utilitários
├── assets/                       # logo oficial + imagens do wizard
│   ├── blx-logo.png              # logo oficial (fonte do icon.ico)
│   ├── icon.ico                  # ícone do instalador/executável
│   ├── wizard-large.png          # painel lateral do instalador (164x314)
│   └── wizard-small.png          # ícone pequeno do instalador (55x58)
├── .github/workflows/ci.yml      # CI (vet, test, build Linux/Windows)
├── winres/winres.json            # recursos do .exe (ícone, versão, manifest)
├── installer.iss                 # script do instalador Windows (Inno Setup)
├── LICENSE.txt                   # termos exibidos na instalação
├── Makefile                      # build, run, test, vet, fmt
└── go.mod
```

## Testes e qualidade

```bash
make test-race    # go test ./... -race (detector de corridas)
make vet          # go vet ./...
make fmt          # gofmt -w .
```

O repositório inclui CI no GitHub Actions (`go vet`, `go test`, `go test -race` no Linux e build para Linux/Windows a cada push/PR).

## Adicionar uma nova ferramenta

1. Defina o `Tool` (perguntas) em `internal/tools/tools.go`.
2. Escreva a função geradora em `internal/tools/generators.go`.
3. Registre no `registerAll()` em `internal/tools/tools.go`.
4. Adicione um teste em `internal/tools/tools_test.go`.

Tipos de pergunta suportados: `text`, `number`, `select`, `multi`, `boolean`.
