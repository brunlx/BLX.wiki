# Ferramentas

O catálogo conta com **24 ferramentas**, cada uma com seu fluxo de perguntas específico:

| Ferramenta | Categoria | Uso típico |
| ---------- | --------- | ---------- |
| Nmap | Reconhecimento | Varredura de portas e detecção de serviços |
| Masscan | Reconhecimento | Varredura rápida em grandes ranges |
| Reverse Genie (rDNS) | Reconhecimento | Lookup reverso de DNS |
| Gobuster | Enumeração | Diretórios, subdomínios e vhosts |
| ffuf | Enumeração | Fuzzing rápido de diretórios/vhosts |
| Nikto | Enumeração | Scanner de vulnerabilidades web |
| SQLMap | Exploração | Detecção e exploração de SQLi |
| Commix | Exploração | Detecção e exploração de injeção de comandos |
| XSSer | Exploração | Detecção e exploração de XSS |
| Metasploit | Exploração | Framework de exploração |
| msfvenom | Exploração | Geração de payloads |
| Hydra | Ataque | Força bruta de credenciais |
| Hashcat | Ataque | Quebra de hashes |
| Aircrack-ng | Wireless | Auditoria de redes Wi-Fi |
| Fluxion | Wireless | Ataque Evil Twin |
| Kismet | Wireless | Detecção de redes sem fio |
| tcpdump | Rede | Captura e análise de pacotes |
| Impacket/NetExec | Rede | Administração/exploração de rede |
| Mimikatz | Pós-exploração | Extração de credenciais em memória |
| BloodHound | Pós-exploração | Análise de caminhos de ataque no AD |
| beEF | Web | Framework de exploração de navegador |
| Sherlock | OSINT | Busca de usuários em redes sociais |
| Holehe | OSINT | Verificação de e-mails em serviços |
| Caido | Web | Proxy/interceptação de tráfego |

Para ver a lista atualizada com as perguntas de cada ferramenta, use o endpoint [API REST](API-REST):

```bash
curl -s http://localhost:8080/api/tools
```
