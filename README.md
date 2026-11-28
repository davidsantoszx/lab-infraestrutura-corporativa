# Lab FortiGate + Active Directory + PKI (PNETLab / VMware)

Lab virtual que replica, em escala reduzida, uma arquitetura corporativa: firewall, switch, AD, CA interna e estação no domínio. Por limite de hardware (i3-7100, 16 GB de RAM), parte da topologia está **apenas desenhada**. A seção 1 mostra o que é real e o que é simulado.

## 1. Topologia

### Lab executado (real + simulado)

![Topologia do lab](docs/img/00-topologia.png)

**Real (ligado e configurado):** FGT-PRIMARIO, SW-PRINCIPAL, SRV-AD1 e Win.
**Simulado (só desenho, desligado e sem configuração):** FGT-SECUNDARIO, SW-CORE-PRIMARIO/SECUNDARIO, SW-DIST1/2, ISP-ONITEL, ISP-VELPRO e as nuvens INTERNET.

| Ligação | Tipo | Observação |
|---|---|---|
| FGT-PRIMARIO `port1` → nuvem **Net** (NAT do VMware) | Real | Saída real para a internet |
| FGT-PRIMARIO `port2` → SW-PRINCIPAL `1/1/1` | Real | Trunk das VLANs 20 e 30 |
| SW-PRINCIPAL `1/1/2` → SRV-AD1 | Real | VLAN 20 |
| SW-PRINCIPAL `1/1/3` → Win (`e0`) | Real | VLAN 30 |
| FGT-PRIMARIO `port4` → SW-PRINCIPAL `1/1/8` | Simulado | Segundo link, sem LAG configurado |
| FGT-PRIMARIO `port6` ↔ FGT-SECUNDARIO `port6` | Simulado | Heartbeat do HA |
| FGT-SECUNDARIO `port3/port4` → SW-PRINCIPAL `1/1/4` e `1/1/7` | Simulado | Redundância |
| FGT-PRIMARIO `port5` e FGT-SECUNDARIO `port1/port2` ↔ SW-CORE | Simulado | Camada de core |
| SW-CORE ↔ ISP-ONITEL / ISP-VELPRO ↔ INTERNET | Simulado | Faixas de documentação (RFC 5737) |
| SW-PRINCIPAL `1/1/5` e `1/1/6` → SW-DIST2 / SW-DIST1; Win `e1` → SW-DIST1 | Simulado | A Win usa só a `e0` |

### Arquitetura simulada (alvo)

![Topologia simulada](docs/img/01-topologiasimulado.png)

Mesma arquitetura com todos os equipamentos ligados: saída pelos dois ISPs através do core, firewall em HA e camada de distribuição. **Não é o ambiente executado**, e serve para mostrar como o lab seria sem as limitações de hardware.

### Adaptações por falta de hardware

- **Firewall único:** sem HA. O FGT-SECUNDARIO e o heartbeat estão só desenhados.
- **Saída direta pela nuvem de rede:** o FortiGate foi ligado direto a uma nuvem NAT (`port1`), no lugar do caminho ISPs → core → firewall.
- **Um switch no lugar de core e distribuição:** o AD e a Win ficam ligados direto ao SW-PRINCIPAL.
- **CA única no servidor do AD:** em produção seria uma hierarquia de duas camadas.
- **Licença de avaliação do FortiGate:** limita o número de policies (usadas 3) e não oferece FortiGuard. O Web Filter usa regras locais de URL, e a inspeção SSL usa o certificado padrão `Fortinet_CA_SSL`, distribuído por GPO.

### Endereçamento

| Rede | Faixa | Gateway | Uso |
|---|---|---|---|
| VLAN 20 (servidores) | `10.26.20.0/24` | `10.26.20.1` | SRV-AD1 em `10.26.20.10` |
| VLAN 30 (clientes) | `10.26.30.0/24` | `10.26.30.1` | DHCP do FortiGate (`.100` a `.200`) |

## 2. O que foi feito

| Item | Detalhe | Status |
|---|---|---|
| FortiGate | VLANs 20/30 por subinterface no `port2`, DHCP na VLAN 30, NAT e 3 policies (SRV-to-WAN, CLI-to-WAN, CLI-to-SRV) | Implementado |
| Switch Aruba CX | VLANs 20/30, trunk em `1/1/1`, portas de acesso `1/1/2` e `1/1/3` | Implementado |
| AD DS + DNS | Domínio `ds.laboratorio.local`, OU `OPERACAO`, usuário de teste | Implementado |
| Estação Windows 10 | No domínio, IP por DHCP do FortiGate, login com usuário do AD | Implementado e validado |
| AD CS | Enterprise Root CA | Implementado |
| GPO | `PKI-CERTIFICATE-FORTIGATE` distribui o `Fortinet_CA_SSL` como raiz confiável | Implementado |
| Web Filter | `WF-LAB` bloqueia `*facebook.com` na policy CLI-to-WAN | Implementado e validado |
| Inspeção SSL | `deep-inspection` na policy CLI-to-WAN | **Em validação** |

## 3. Evidências

**Policy CLI-to-WAN com Web Filter e inspeção SSL:**
![Policy com perfis](docs/img/02-policy-perfis.png)

**Estação `WIN-LAB` no domínio (AD Users and Computers):**
![AD Computers](docs/img/03-ad-computers.png)

**Estação com IP por DHCP e DNS do AD:**
![ipconfig](docs/img/04-ipconfig.png)

**Bloqueio do Web Filter:**
![Bloqueio web](docs/img/05-bloqueio-web.png)

**Navegação HTTPS pela policy CLI-to-WAN (Google):**
![Google](docs/img/06-google.jpeg)

**Log do FortiGate com o bloqueio do facebook:**
![Log](docs/img/07-log.jpeg)

> **PRINT PENDENTE** `docs/img/08-certificado-fortinet.png`: certificado de um site HTTPS emitido pelo Fortinet (campo *Issued by*), que comprova a inspeção SSL.

> **PRINT PENDENTE** `docs/img/09-ca.png`: console da CA (Enterprise Root CA).

> **PRINT PENDENTE** `docs/img/10-gpo.png`: aba *Settings* da GPO com o certificado importado.

> **PRINT PENDENTE** `docs/img/11-rede.png`: interfaces e DHCP do FortiGate, e `show vlan` do switch.

## 4. Evolução futura

- **Controle por grupo do AD (LDAP/FSSO), não aplicado por limitação de policies.** Permitiria perfis diferentes por grupo, mas cada perfil distinto exige uma policy própria, e a licença de avaliação não comporta isso. A opção é conhecida e foi deixada de fora por escolha.
- LDAPS com certificado da CA interna.
- Application Control e antivírus na policy de navegação.
- Implantar os componentes simulados (HA, AD secundário, distribuição e core) em um ambiente com mais recursos.
