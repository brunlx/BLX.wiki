# Como usar

O BLX funciona com um **wizard em 3 passos**:

1. Na página inicial, **escolha uma ferramenta** (ex.: Nmap).
2. Responda às perguntas do wizard (alvos, tipo de varredura, opções…).
3. Receba os comandos gerados com sintaxe, hints e avisos de risco.

Depois que os comandos são gerados, você pode:

- **Copiar** um comando individual (botão de copiar ao lado de cada comando).
- **Copiar todos** os comandos de uma vez.
- **Baixar o script `.sh`** executável e rodar no seu terminal — não esqueça o `chmod +x` ao baixar scripts.

```bash
chmod +x script.sh
./script.sh
```

## Tipos de pergunta

O wizard usa os seguintes tipos de pergunta, dependendo da ferramenta:

| Tipo     | Descrição                                        |
| -------- | ------------------------------------------------ |
| `text`   | Campo de texto livre (ex.: alvo, domínio).       |
| `number` | Campo numérico (ex.: porta, workers).            |
| `select` | Escolha única entre opções.                      |
| `multi`  | Escolha múltipla (flags adicionais).             |
| `boolean`| Liga/desliga uma opção.                          |

## Validação

A entrada é validada **duas vezes**: no frontend (imediata) e no backend (autoritativa). Valores de opções são verificados contra os valores permitidos, e campos sensíveis como `LHOST` ou interfaces sofrem *shell-quoting* seguro com rejeição de metacaracteres — garantindo que os comandos gerados não possam ser injetados.
