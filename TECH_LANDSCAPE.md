# Tech Landscape — mobile-server-os

Inventário de tecnologias, ferramentas e arquitetura do repositório `mobile-server-os` (sistema operacional servidor **Debian 13 ARM64 nativo sem Android** para reaproveitamento de smartphones como nós de infraestrutura 24×7 do ecossistema Amazing Food).

**Levantado em:** 2026-12-08 · **Branch:** `main` · **Licença:** MIT

---

## 1. Hardware alvo e kernel

| Dispositivo | SoC / Arquitetura | Kernel | Estado |
|---|---|---|---|
| **Samsung Galaxy A51 (`SM-A515F`)** | Exynos 9611 (`arm64`) | Stock Samsung `4.14` (mantido intacto) | Documentado e em produção (bootloader U8 `A515FXXU8HWK1`, ~3,2 GB RAM livres) |
| **Motorola One Vision (`XT1970-1` / `kane`)** | Exynos 9609 (`arm64`) | Stock `4.14.357` | Documentado (`docs/MOTOROLA-ONE-VISION-KANE.md`, `kane-work/`); usado na LAN como `kane-server` (`192.168.3.107`, rodando **Uptime Kuma** `:3002` e serviços locais) |

---

## 2. Arquitetura de boot e sistema operacional

| Camada | Tecnologia | Observação |
|---|---|---|
| **Sistema operacional** | **Debian 13 (Trixie) `arm64`** | instalado em `/data/debian-server/rootfs` na partição `userdata` (`f2fs`), fora da criptografia por arquivo do Android |
| **Initramfs customizado** | `initramfs/init` + `busybox-static` | monta `userdata`, abre console root serial USB, executa `switch_root`; imagem de teste tem watchdog de 5 min com rollback automático para Android |
| **Init / supervisor (PID 1)** | **`runit`** (`rootfs-overlay/etc/sv/*`) | substitui `systemd` (kernel stock sem `CONFIG_FHANDLE`); serviços supervisionados: `wpa`, `dhcp`, `ssh`, `chrony`, `usbcon`, `usbdhcp`, `bootlog`, `dash`, `dash-sensores`, `glances` |
| **Rede & Wi-Fi** | `wpasupplicant`, `dhcpcd-base`, driver Samsung `scsc_wlbt` | firmware extraído do próprio aparelho (nenhum blob proprietário versionado); grupos `3003`/`3004` obrigatórios por `CONFIG_ANDROID_PARANOID_NETWORK` |
| **Energia / segurança térmica** | limite de carga **85%** + tela desligada | mitigação de degradação/estufamento de bateria em operação 24×7 |
| **Acesso remoto** | OpenSSH (`sshd`, login só por chave) + console serial USB | |

---

## 3. Painel de monitoramento (`dashboard/`)

| Componente | Tecnologia | Recurso / Porta |
|---|---|---|
| **UI Web** (`dashboard/index.html`) | HTML / CSS / JS puro (zero dependências externas, 100% offline na LAN) | leitura de gauges, CPU por núcleo, temperaturas reais (`BIG`, `LITTLE`, `G3D`, `ISP`), bateria, Wi-Fi e status dos serviços `runit` |
| **Servidor HTTP** (`/etc/sv/dash`) | `busybox httpd` | porta **80** (~0,5 MB RAM), usuário `server` |
| **Coletor de sensores** (`/etc/sv/dash-sensores`) | shell script (ciclo 5s) | lê `/sys` e `sv status`, gera `sensores.json` |
| **Métricas de sistema** (`/etc/sv/glances`) | **Glances** (`glances[web]` em `/opt/glances` venv Python 3) | porta **61208** (~55 MB RAM, ~1% CPU, lista de processos desativada) |

---

## 4. Ferramentas de build e flashing (`tools/` & `scripts/`)

| Ferramenta | Linguagem / Dependência | Uso |
|---|---|---|
| `tools/bootimg.py` | Python 3 + `lz4` | desmonta/remonta `boot.img` e `recovery.img` Android v2 byte-a-byte preservando DTB, footer AVB e assinatura Samsung |
| `tools/mk-odin-boot-tar.py` | Python 3 | monta pacote `.tar` para Odin combinando boot corrigido (Magisk) + `vbmeta` original |
| `tools/flash-partition.sh` / `flash-recovery-from-android.sh` | POSIX `sh` | gravação segura em `boot`/`recovery` com verificação de tamanho, SHA-256 e leitura de confirmação |
| `scripts/android/` | `sh` + `adb` | fase chroot inicial, setup SSH e extração de firmware Wi-Fi |
| `scripts/debian/build-initramfs.sh` | `sh` + `cpio` + `gzip` | gera `/tmp/initramfs-a51-{test,prod}.cpio.gz` |
| **Ferramentas externas de host** | `adb`, **Odin** / **Heimdall**, **Magisk**, **Bifrost** / `samloader` | desbloqueio, root inicial e backup de partições (`efs`/`sec_efs`) |

---

## 5. Serviços do ecossistema hospedados / documentados

- **Uptime Kuma** (`192.168.3.107:3002` no `kane-server`): monitoramento 24×7 das VPSs Contabo (`CONTABO_TYPESENSE_01`, `CONTABO_AMZ_01`) e nós locais.
- **n8n self-hosted:** guia documentado em `docs/N8N.pt-BR.md`.
- **Deploy integrado:** `amz-restaurant-web-scraping-dashboard/deploy-kane.sh` e `amz-restaurant-web-scraping/kane_sentinel.py`.

---

## 6. Limitações estruturais e riscos

1. **Kernel Android stock 4.14 sem `CONFIG_SYSVIPC`, `CONFIG_FHANDLE` nem namespaces de usuário/IPC/veth:** impede **PostgreSQL**, **Docker/Podman** e **systemd** (apps rodam direto como serviços `runit` e usando SQLite ou bancos externos).
2. **Threads TrustZone em estado `D` permanente:** mantêm o *load average* artificialmente alto (~16) mesmo com CPU ociosa.
3. **Sem autenticação no dashboard e no Glances (portas 80 e 61208):** devem permanecer estritamente restritos à rede local (nunca expostos via tunnel ou port-forward).
4. **Risco de hardware:** operação 24×7 na tomada exige manutenção do limite de carga em 85% e ventilação adequada; escrita em partição incorreta (`efs`/`sec_efs`) causa perda irreversível de IMEI.
