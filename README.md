<div align="center">

![Banner Animado](./Banner Cyberpunk Kali Linux e Medusa Animado.gif)

<sub>Banner animado em loop infinito · 1200 × 596 px · 12 quadros · GIF otimizado</sub>

# LAB | Brute Force com Medusa e Kali Linux

**Desafio DIO — Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux**

![DIO](https://img.shields.io/badge/DIO-Desafio%20Pr%C3%A1tico-EC1C24?style=for-the-badge)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Lab-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Medusa](https://img.shields.io/badge/Medusa-Auditoria-202020?style=for-the-badge)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Host--Only-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Segurança](https://img.shields.io/badge/Seguran%C3%A7a-Auditoria%20de%20Credenciais-5B6DCD?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Educacional-2EA44F?style=for-the-badge)
![Uso Ético](https://img.shields.io/badge/Uso-%C3%89tico%20Controlado-00875A?style=for-the-badge)

</div>

---

## Aviso legal e ético

Uso estritamente educacional em ambiente virtualizado isolado, configurado em rede **Host-Only**, com sistemas vulneráveis sob controle do responsável pelo laboratório. Não execute testes contra sistemas, contas, redes ou serviços de terceiros. Qualquer avaliação fora do laboratório exige autorização explícita e documentada. Verifique o isolamento antes de cada execução.

**Autor:** Rafael Ornelas Tozato  
**Posicionamento:** Engenheiro Químico | Garantia da Qualidade & Governança 4.0 | Segurança da Informação & IA Aplicada — Privacy-First / Offline-First  
**Localidade:** Mauá, SP

## 1. Objetivo e escopo

O projeto documenta a utilização do Kali Linux e da ferramenta Medusa para estudar tentativas automatizadas de autenticação em serviços de laboratório, com reconhecimento via Nmap, avaliação do FTP, análise de formulário Web DVWA e auditoria SMB. O objetivo é compreender riscos de credenciais fracas, validar evidências e propor controles defensivos.

O desafio DIO propõe duas VMs no VirtualBox, Kali Linux e Metasploitable 2, em rede Host-Only, exercícios em FTP, formulário Web DVWA e SMB, wordlists simples, validação de acessos e recomendações de mitigação.

## 2. Arquitetura VirtualBox / Host-Only

| Componente | Papel |
|---|---|
| Kali Linux | Estação de auditoria com Nmap, Medusa e smbclient |
| Metasploitable 2 | Alvo intencionalmente vulnerável |
| DVWA | Aplicação Web vulnerável local |
| VirtualBox | Hipervisor e rede isolada Host-Only |

Topologia ilustrativa. Os IPs devem ser substituídos pelos endereços efetivamente atribuídos no laboratório.

```text
Host físico
   |
VirtualBox - Host-Only
   |-----------------------|
Kali Linux             Metasploitable 2
192.168.56.101         192.168.56.102
   |                       |
   +---- FTP / SMB --------+
              |
        DVWA local
```

**Controles de isolamento:** não utilizar modo Bridge; desabilitar roteamento entre a rede Host-Only e redes externas; limitar o escopo ao IP privado do alvo; criar snapshots antes dos testes; registrar endereços, versões e horário de execução.

## 3. Reconhecimento com Nmap

Verifique as portas relevantes no host de laboratório:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102
```

| Porta TCP | Serviço esperado | Objetivo |
|---:|---|---|
| 21 | FTP | Exposição e autenticação |
| 80 | HTTP | Aplicação Web / DVWA |
| 139 | NetBIOS/SMB | Serviço de compartilhamento |
| 445 | SMB | Autenticação e compartilhamentos |

A identificação de versão é indicativa. Preserve as saídas relevantes como evidência sanitizada.

## 4. FTP — porta 21

O cenário FTP ilustra a auditoria de credenciais fracas em serviço deliberadamente vulnerável. Execute o script de apoio somente no alvo autorizado e isolado:

```bash
chmod +x scripts/enum_and_audit.sh
./scripts/enum_and_audit.sh 192.168.56.102
```

O script executa reconhecimento limitado e auditoria com Medusa. A concorrência é limitada. Monitore logs, bloqueios e disponibilidade do serviço; interrompa o exercício se houver efeito inesperado.

## 5. Formulário Web DVWA

O fluxo de autenticação Web não equivale aos módulos FTP ou SMB. Um módulo de formulário como `web-form` depende do endpoint, método HTTP, parâmetros, cookies, tokens anti-CSRF e nível de segurança configurado na instância DVWA. Esses valores devem ser obtidos da própria aplicação local, sem presumir nomes de campos ou tokens.

### DENY-SIGNAL e falsos-positivos HTTP 200

Um marcador negativo como `DENY-SIGNAL` só é útil quando sua ocorrência em respostas de falha foi previamente observada e validada. A ausência do marcador não comprova sucesso.

**HTTP 200 não significa autenticação válida.** A aplicação pode retornar status 200 para credenciais incorretas, exibindo novamente o formulário. Valide por sinais independentes: estado autenticado da sessão, cookie esperado, redirecionamento, conteúdo exclusivo da área autenticada e confirmação manual. Não classifique sucesso apenas pelo status HTTP, tamanho da resposta ou ausência de uma mensagem.

## 6. SMB — enumeração e password spraying

O SMB é avaliado na porta TCP 445, com o módulo `smbnt` do Medusa. A lista de usuários está em `wordlists/users.txt`.

**Distinção conceitual:** password spraying testa uma senha por rodada contra múltiplas contas. Testar todas as senhas contra cada usuário caracteriza uma busca combinatória de credenciais, não spraying estrito. O script realiza rodadas de uma senha por vez para manter essa distinção.

Após identificar uma credencial de laboratório, valide pontualmente o acesso com smbclient:

```bash
smbclient -L //192.168.56.102 -U usuario
```

Não publique senhas funcionais, tokens ou dados de sessão. A validação deve ocorrer somente contra o alvo controlado.

## 7. Wordlists e script

- `wordlists/users.txt`: conjunto pequeno de contas demonstrativas.
- `wordlists/passwords.txt`: conjunto pequeno de senhas de laboratório, sem credenciais reais.
- `scripts/enum_and_audit.sh`: reconhecimento Nmap e auditoria Medusa FTP/SMB, com validação de IPv4 privado RFC1918 e spraying SMB em rodadas unitárias.
- `images/.gitkeep`: mantém a pasta de evidências no repositório.

## 8. Análise crítica e mitigação — Blue Team

| Risco | Mitigação |
|---|---|
| Senhas fracas/reutilizadas | Política de senhas, bloqueio de senhas comprometidas e gerenciador corporativo |
| Tentativas repetidas | Rate limiting, bloqueio adaptativo, backoff e alertas |
| Ausência de MFA | MFA resistente a phishing sempre que possível |
| FTP legado | Desabilitar FTP ou substituir por SFTP/FTPS conforme necessidade |
| SMB exposto | Restringir 445 por firewall, segmentar rede e desabilitar SMBv1 |
| Enumeração de contas | Respostas genéricas e monitoramento de consultas anômalas |
| Privilégios excessivos | Menor privilégio e revisão periódica de contas |
| Falta de rastreabilidade | Logs centralizados, correlação e retenção |
| Falso positivo Web | Verificar estado da sessão e sinais de autenticação independentes |

**Indicadores para monitoramento:** volume anormal de falhas, uma mesma senha distribuída entre várias contas, origens ou horários incomuns, acessos SMB atípicos, bloqueios de conta e alterações inesperadas de privilégios.

## 9. Evidências e reprodutibilidade

Armazene capturas e saídas sanitizadas em `images/`. Remova senhas, tokens, cookies e dados pessoais. Registre versões das ferramentas, configuração de rede, IPs do laboratório e limitações do experimento. Não publique evidências de terceiros.

## 10. Estrutura

```text
lab-brute-force-medusa-kali-dio/
├── README.md
├── Banner Cyberpunk Kali Linux e Medusa Animado.gif
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
├── scripts/
│   └── enum_and_audit.sh
└── images/
    └── .gitkeep
```

---

## 📬 PERFIS E CONTATOS

💻 **PROJETOS E PORTFÓLIOS**
* App Ecosystem / Dev Hub: https://tozato-ai-core.vercel.app
* Professional Technical Hub: https://rafael-tozato-hub.vercel.app

🐙 **CÓDIGOS E REPOSITÓRIOS**
* GitHub: https://github.com/Rafael-TOZATO

💼 **REDE PROFISSIONAL**
* LinkedIn: https://www.linkedin.com/in/rafaeltozato81

✍️ **ARTIGOS E PUBLICAÇÕES**
* Medium: https://medium.com/@ornelas.tozato
* DEV Community: https://dev.to/rafaeltozato

🧩 **AGENSI**
* Criador de Skills: https://www.agensi.io/creators/rafael-ornelas-tozato

🪟 **MICROSOFT LEARN**
* Perfil Técnico: https://learn.microsoft.com/pt-br/users/rafaelornelastozato-2209

📬 **CONTATO**
* E-mail: ornelas.tozato@gmail.com
