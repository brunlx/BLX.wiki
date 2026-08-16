# Instalação no Windows (distribuição)

Gere o instalador `BLX-Setup.exe` para distribuir aos notebooks Windows da equipe:

```bash
# Linux (uma única máquina de build):
make build-icon      # regenera ícone + recursos (versão/manifest) do .exe (opcional)
make build-windows   # gera bin/blx.exe com ícone, versão e manifest embutidos
make build-installer # gera output/BLX-Setup.exe via Inno Setup (wine)
```

O executável Windows da release inclui **ícone oficial, metadados de versão (aba "Detalhes" do Explorer) e manifest** (DPI-aware, long-path, sem prompt de UAC). Ainda assim, por não ser assinado digitalmente, o **SmartScreen pode exibir aviso**.

O instalador:

- instala em `Program Files\BLX`;
- cria atalhos no Menu Iniciar e Área de Trabalho;
- exibe os termos de uso (`LICENSE.txt`) antes de instalar;
- é assinado? **Não** — por não possuir certificado de assinatura de código, o **Windows Defender / SmartScreen exibe alerta** ao executar. O usuário clica em *Mais informações > Executar assim mesmo*. Para eliminar o aviso, a organização precisa assinar o `.exe` com um certificado de código (ex.: via Azure Trusted Signing) ou criar exceção em políticas de TI.

O app sobe em **http://localhost:8080** (bind `127.0.0.1`). Para acesso a partir de outras máquinas da rede, rode com `HOST=0.0.0.0` e crie uma regra de firewall no Windows (há instrução comentada em `installer.iss`).
