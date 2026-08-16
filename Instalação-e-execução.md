# Instalação e execução

O BLX é **um único binário** com o frontend embutido — não há nada para instalar além dele. Escolha um dos caminhos abaixo.

## 1. Baixar o binário (recomendado)

Baixe o arquivo da sua plataforma em [Releases](https://github.com/Brunlx/BLX/releases) e descompacte:

| Plataforma                            | Arquivo na release              | Extrair                          |
| ------------------------------------- | ------------------------------- | -------------------------------- |
| Linux x64 (Intel/AMD)                 | `blx-linux-amd64.tar.gz`        | `tar xzf blx-linux-amd64.tar.gz` |
| Linux ARM64 (Raspberry Pi, etc.)      | `blx-linux-arm64.tar.gz`        | `tar xzf blx-linux-arm64.tar.gz` |
| macOS Apple Silicon                   | `blx-darwin-arm64.tar.gz`       | `tar xzf blx-darwin-arm64.tar.gz` |
| macOS Intel                           | `blx-darwin-amd64.tar.gz`       | `tar xzf blx-darwin-amd64.tar.gz` |
| Windows x64                           | `blx-windows-amd64.zip`         | botão direito → *Extrair tudo*   |

Depois execute:

```bash
# Linux/macOS
./blx-linux-amd64          # ajuste para o arquivo baixado

# Windows (Prompt/CMD)
blx-windows-amd64.exe
```

O navegador abre sozinho em **http://localhost:8080**.

> **Windows:** por não ser assinado, o SmartScreen/Defender pode exibir um aviso — clique em *Mais informações > Executar assim mesmo*. Para distribuir sem alerta, veja [Instalação no Windows (distribuição)](Instalação-no-Windows-distribuição).
>
> **macOS:** na primeira execução o Gatekeeper pode bloquear o binário. Clique com o botão direito no arquivo → *Abrir* (ou rode `xattr -d com.apple.quarantine blx-...`).

## 2. Compilar a partir do código

Requer [Go](https://go.dev/dl/) 1.26+ e `make` (opcional):

```bash
git clone https://github.com/Brunlx/BLX.git
cd BLX
make build            # gera bin/blx
# ou, sem make:
go build -o bin/blx ./cmd/server
```

## 3. Executar

```bash
make run              # build + sobe em http://localhost:8080
```

Ou direto no binário compilado:

```bash
PORT=8080 ./bin/blx
```

- **`-no-browser`** — não abre o navegador (útil em servidores headless/SSH).
- **`-version`** — mostra a versão do binário (ex.: `v0.2.0`).

Para servir **outras máquinas da rede** (ex.: notebooks da equipe), rode com `HOST=0.0.0.0` — o app avisa no log e você libera a porta no firewall.

## 4. Android (APK)

Também existe um [APK com o servidor embutido](https://github.com/Brunlx/BLX/blob/master/android/README.md): um WebView carrega `http://127.0.0.1:8080/` gerado localmente. Funciona **100% offline**, sem PC e sem internet.

> **Instalação:** baixe o `BLX-<versão>.apk` nas [Releases](https://github.com/Brunlx/BLX/releases) e instale manualmente (sideload — será preciso permitir "instalar apps desconhecidos"). A assinatura é auto-gerada; não é publicada na Play Store.

### Estrutura

- `app/src/main/AndroidManifest.xml` — manifesto do app (INTERNET, cleartext p/ localhost, `extractNativeLibs`)
- `app/src/main/java/com/brunlx/blx/MainActivity.java` — WebView + gerenciamento do processo do servidor
- `app/src/main/res/` — ícones do launcher (PNGs + adaptive icon)
- `build-apk.sh` — build completo sem Gradle (aapt2, d8, zipalign, apksigner)
- `keystore.jks` — keystore de assinatura (gerado no 1º build; **não commitar**)

### Requisitos

- Go (para compilar o servidor `GOOS=android GOARCH=arm64`)
- JDK (javac + keytool)
- Python 3 (empacotamento)
- Internet na 1ª execução (baixa o Android SDK se ausente)

### Como construir

```bash
make apk          # ou: VERSION=0.2.4 ./android/build-apk.sh
```

O SDK é baixado automaticamente para `$HOME/Android/Sdk` na primeira execução. O APK sai em `android/BLX-<versão>.apk` (padrão: tag git atual).

### Como funciona

O binário `cmd/server` é compilado com `GOOS=android GOARCH=arm64 CGO_ENABLED=0` (PIE, com o linker bionic `/system/bin/linker64`) e empacotado como **lib nativa** em `lib/arm64-v8a/libblxserver.so` (vem de `jniLibs/`).

Isso é obrigatório: desde o **Android 10**, o SELinux (política W^X) **bloqueia `exec()` em arquivos de `getFilesDir()`** (`chmod +x` não resolve). O instalador extrai a lib para `nativeLibraryDir`, que tem rótulo `exec_type` e é executável. Por isso o binário vai em `jniLibs/` e não em `assets/`.

1. No app, o caminho da lib é resolvido via `getApplicationInfo().nativeLibraryDir`.
2. O binário é iniciado via `ProcessBuilder` com `HOST=127.0.0.1 PORT=8080 -no-browser`.
3. O WebView espera o servidor responder em `127.0.0.1:8080` e carrega a interface.
4. Ao fechar o app, o processo é encerrado. Logs em `filesDir/blx-server.log`.

O servidor é 100% em memória (não grava arquivos), então roda de qualquer cwd.

### Arquiteturas

Só **arm64-v8a** (Android 7+). O Go sem cgo/NDK não compila `android/arm` nem `android/amd64`; a esmagadora maioria dos celulares modernos é arm64.

### Assinatura

Um keystore auto-assinado é gerado na primeira execução (`android/keystore.jks`) com uma senha **aleatória** persistida em `android/.keystore-pass` (ambos gitignored, não commitá-los). Para builds reproduzíveis/CI, gere o keystore uma vez e defina a variável `KEYSTORE_PASS` com a senha usada.

Serve para instalação manual (sideload). Para publicar na Play Store é preciso gerar um keystore de produção e guardá-lo com segurança.

## Variáveis de ambiente

| Variável      | Padrão      | Descrição                                        |
| ------------- | ----------- | ------------------------------------------------ |
| `HOST`        | `127.0.0.1` | Endereço de bind. Use `0.0.0.0` para acesso LAN. |
| `PORT`        | `8080`      | Porta HTTP.                                      |
| `CORS_ORIGIN` | (vazio)     | Habilita CORS apenas para esta origem (dev).     |

## Solução de problemas

| Sintoma | Causa provável | Solução |
| ------- | -------------- | ------- |
| `bind: address already in use` | Porta 8080 ocupada | Rode com outra porta: `PORT=8081 ./blx` |
| Interface não abre em outra máquina | Firewall bloqueando | Libere a porta: `sudo ufw allow 8080` (Linux) ou regra de firewall no Windows (ver `installer.iss`) |
| Acesso negado ao executar (Linux) | Permissão de execução | `chmod +x blx-linux-amd64` |
| Página abre, mas o catálogo não carrega | Versão antiga / cache do navegador | Recarregue com `Ctrl+Shift+R` ou use a versão mais recente da release |
