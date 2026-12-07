<div align="center">

<a href="./Banner%20Cyberpunk%20Kali%20Linux%20e%20Medusa%20Animado.gif">
  <img src="./Banner%20Cyberpunk%20Kali%20Linux%20e%20Medusa%20Animado.gif" alt="Banner Cyberpunk Kali Linux e Medusa Animado" width="100%" />
</a>

<sub>Banner animado em loop · 1200 × 596 px · 12 quadros · GIF</sub>

# LAB | Brute Force com Medusa e Kali Linux

**Desafio DIO — Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux**

<br />

[![DIO](https://img.shields.io/badge/DIO-Desafio%20Pr%C3%A1tico-EC1C24?style=for-the-badge)](https://www.dio.me/)
[![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Lab-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)](https://www.kali.org/)
[![Medusa](https://img.shields.io/badge/Medusa-Auditoria-202020?style=for-the-badge)](https://github.com/jmk-foofus/medusa)
[![VirtualBox](https://img.shields.io/badge/VirtualBox-Host--Only-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)](https://www.virtualbox.org/)

[![Segurança](https://img.shields.io/badge/Seguran%C3%A7a-Auditoria%20de%20Credenciais-5B6DCD?style=for-the-badge)](#8-análise-crítica-e-mitigação--blue-team)
[![Status](https://img.shields.io/badge/Status-Educacional-2EA44F?style=for-the-badge)](#1-objetivo-e-escopo)
[![Uso Ético](https://img.shields.io/badge/Uso-%C3%89tico%20Controlado-00875A?style=for-the-badge)](#aviso-legal-e-ético)

</div>

## ⚠️ Aviso Legal e Ético

Uso **estritamente educacional** em ambiente virtualizado isolado, configurado em rede **Host-Only**, com sistemas vulneráveis sob controle do responsável pelo laboratório. Não execute testes contra sistemas, contas, redes ou serviços de terceiros. Qualquer avaliação fora do laboratório exige autorização explícita e documentada. Verifique o isolamento antes de cada execução.

**Autor:** Rafael Ornelas Tozato  
**Posicionamento:** Engenheiro Químico | Garantia da Qualidade & Governança 4.0 | Segurança da Informação & IA Aplicada (*Privacy-First / Offline-First*)  
**Localidade:** Mauá, SP

## Sumário

1. [Objetivo e Escopo](#1-objetivo-e-escopo)
2. [Arquitetura VirtualBox / Host-Only](#2-arquitetura-virtualbox--host-only)
3. [Reconhecimento com Nmap](#3-reconhecimento-com-nmap)
4. [FTP — Porta 21](#4-ftp--porta-21)
5. [Formulário Web DVWA](#5-formulário-web-dvwa)
6. [SMB — Enumeração e Password Spraying](#6-smb--enumeração-e-password-spraying)
7. [Wordlists e Script](#7-wordlists-e-script)
8. [Análise Crítica e Mitigação — Blue Team](#8-análise-crítica-e-mitigação--blue-team)
9. [Evidências e Reprodutibilidade](#9-evidências-e-reprodutibilidade)
10. [Estrutura do Repositório](#10-estrutura-do-repositório)

## 1. Objetivo e Escopo

O projeto documenta a utilização do **Kali Linux** e da ferramenta **Medusa** para estudar tentativas automatizadas de autenticação em serviços de laboratório, abrangendo reconhecimento via **Nmap**, avaliação de **FTP**, análise de formulário web **DVWA** e auditoria **SMB**. O objetivo é compreender riscos associados a credenciais fracas, validar evidências com critério técnico e propor controles defensivos.

O desafio DIO propõe duas VMs no **VirtualBox** (**Kali Linux** e **Metasploitable 2**) em rede **Host-Only**, exercícios práticos em FTP, formulário Web DVWA e SMB, wordlists enxutas, validação de acessos e recomendações de mitigação.

## 2. Arquitetura VirtualBox / Host-Only

| Componente | Papel no Laboratório |
|---|---|
| **Kali Linux** | Estação de auditoria com Nmap, Medusa e `smbclient` |
| **Metasploitable 2** | Alvo intencionalmente vulnerável |
| **DVWA** | Aplicação Web vulnerável local |
| **VirtualBox** | Hipervisor e rede isolada Host-Only |

> Topologia ilustrativa. Substitua os endereços pelos IPs efetivamente atribuídos no seu ambiente.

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

            
---

<p align="center">
  <a href="https://rafael-tozato-hub.vercel.app/"><img src="https://img.shields.io/badge/Hub_Profissional-Acessar-BFDBFE?style=flat-square&logo=vercel&logoColor=1E3A8A&labelColor=EFF6FF" alt="Hub Profissional"></a>
  <a href="https://tozato-ai-core.vercel.app/"><img src="https://img.shields.io/badge/Tozato_AI_Core-Acessar-BFDBFE?style=flat-square&logo=vercel&logoColor=1E3A8A&labelColor=EFF6FF" alt="Tozato AI Core"></a>
  <a href="Curr%C3%ADculo_Executivo_Rafael_Ornelas_Tozato.pdf"><img src="https://img.shields.io/badge/Curr%C3%ADculo_Executivo-PDF-BBF7D0?style=flat-square&logo=adobeacrobatreader&logoColor=14532D&labelColor=F0FDF4" alt="Currículo Executivo"></a>
  <a href="https://www.linkedin.com/in/rafaeltozato81"><img src="https://img.shields.io/badge/LinkedIn-Perfil-BAE6FD?style=flat-square&logo=linkedin&logoColor=0C4A6E&labelColor=F0F9FF" alt="LinkedIn"></a>
  <a href="https://github.com/Rafael-TOZATO"><img src="https://img.shields.io/badge/GitHub-Reposit%C3%B3rios-CBD5E1?style=flat-square&logo=github&logoColor=0F172A&labelColor=F8FAFC" alt="GitHub"></a>
  <br>
  <a href="https://www.agensi.io/creators/rafael-ornelas-tozato"><img src="https://img.shields.io/badge/Agensi.io-Creator-BFDBFE?style=flat-square&logoColor=1E3A8A&labelColor=EFF6FF" alt="Agensi.io"></a>
  <a href="https://medium.com/@ornelas.tozato"><img src="https://img.shields.io/badge/Medium-Artigos-E9D5FF?style=flat-square&logo=medium&logoColor=581C87&labelColor=FAF5FF" alt="Medium"></a>
  <a href="https://dev.to/rafaeltozato"><img src="https://img.shields.io/badge/DEV-Community-E2E8F0?style=flat-square&logo=devdotto&logoColor=1E293B&labelColor=F8FAFC" alt="DEV Community"></a>
  <a href="https://learn.microsoft.com/pt-br/users/rafaelornelastozato-2209"><img src="https://img.shields.io/badge/Microsoft_Learn-Transcript-E0F2FE?style=flat-square&logo=microsoft&logoColor=0369A1&labelColor=F0F9FF" alt="Microsoft Learn"></a>
  <a href="mailto:ornelas.tozato@gmail.com"><img src="https://img.shields.io/badge/E--mail-Contato-FECDD3?style=flat-square&logo=gmail&logoColor=881337&labelColor=FFF1F2" alt="E-mail"></a>
</p>

