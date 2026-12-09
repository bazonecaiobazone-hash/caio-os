<p align="center">
  <img src="1000067880-removebg-preview.png" alt="CAIO-OS" width="220">
</p>

<h1 align="center">CAIO-OS</h1>

<p align="center">
  Um sistema operacional modular e leve, pensado para programação<br>
  e para a linha de comando.
</p>

<p align="center">
  <a href="https://github.com/bazonecaiobazone-hash/caio-os/releases/tag/v1.1"><strong>⬇️ Baixar a ISO — versão 1.1 (edição Debian)</strong></a>
</p>

---

## Sobre

O **CAIO-OS** é um sistema operacional modular criado para quem quer um ambiente simples, leve e fácil de manter, sem depender de interfaces gráficas pesadas. O foco principal é **programação** e uso pela **linha de comando**; a interface gráfica existe apenas para os aplicativos que precisam dela.

Ele é pensado para:

- programação e desenvolvimento;
- uso diário em máquinas modestas;
- servidores leves;
- estações de trabalho minimalistas;
- hardware antigo;
- setups dedicados e testes em máquina virtual.

A proposta é montar o sistema por **módulos independentes** — você adiciona, remove ou atualiza apenas o que realmente usa.

## Duas edições

O CAIO-OS está evoluindo em duas frentes:

| Edição | Base | Interface | Status |
|---|---|---|---|
| **Debian** | Debian 13 "Trixie" livre (deblobbed slim, 64 bits) | LXDE leve | Versão **1.1** pública, com ISO para download |
| **Alpine** | Alpine Linux (rootfs próprio, OpenRC) | LXQt | Nova base em desenvolvimento — primeira ISO de teste pronta |

A edição **Debian** continua existindo e pode receber novas versões. A edição **Alpine** é a nova base do projeto: construída a partir de um rootfs montado peça por peça, com kernel `linux-lts`, OpenRC, rede cabeada via DHCP, LightDM e desktop LXQt — tudo em uma ISO de apenas **387 MB**, contra 1,14 GB da edição Debian. Ela boota em **BIOS e UEFI** e roda inteira da RAM (liveboot).

> A edição Alpine ainda é um protótipo: sem instalador, sem Wi-Fi e com autologin para testes. A publicação oficial virá quando estiver pronta.

## Download

A primeira versão pública (edição Debian) já está disponível:

| Versão | Data | Arquivo | Tamanho |
|---|---|---|---|
| **1.1** | 29/10/2026 | [`caio-os1.1-2026.10.29.iso`](https://github.com/bazonecaiobazone-hash/caio-os/releases/download/v1.1/caio-os1.1-2026.10.29.iso) | 1,14 GB |

Todas as versões ficam na página de [Releases](https://github.com/bazonecaiobazone-hash/caio-os/releases).

### Verifique o download (SHA-256)

Antes de instalar, confira se o arquivo baixado está íntegro:

```
c8a289113ba86a28cdb85dde7ec2e256c1105bf03d51b486b072c172d17b48e4  caio-os1.1-2026.10.29.iso
```

No Linux:

```bash
sha256sum caio-os1.1-2026.10.29.iso
```

No Windows (PowerShell):

```powershell
Get-FileHash .\caio-os1.1-2026.10.29.iso -Algorithm SHA256
```

O resultado precisa ser igual ao código acima.

## Como testar

> ⚠️ **Recomendação:** teste primeiro em uma máquina virtual. Faça backup dos seus arquivos antes de instalar em hardware real.

### Opção 1 — Máquina virtual (recomendado para conhecer)

1. Baixe a ISO na página de [Releases](https://github.com/bazonecaiobazone-hash/caio-os/releases).
2. Crie uma máquina virtual no VirtualBox, VMware ou QEMU (tipo: Linux 64-bit).
3. Anexe a ISO como unidade óptica virtual.
4. Inicie a VM e siga o processo de boot/instalação.

Com QEMU, por exemplo:

```bash
qemu-system-x86_64 -m 2048 -cdrom caio-os1.1-2026.10.29.iso -boot d
```

### Opção 2 — Pendrive bootável

1. Baixe a ISO.
2. Grave a imagem em um pendrive com uma ferramenta como [Ventoy](https://www.ventoy.net/), [Rufus](https://rufus.ie/) ou [balenaEtcher](https://etcher.balena.io/).
3. Reinicie o computador e abra o menu de boot (geralmente `F12`, `F8`, `Esc` ou `Del`, dependendo da placa-mãe).
4. Selecione o pendrive e inicie pelo CAIO-OS.

> **Atenção:** gravar a ISO apaga o conteúdo do pendrive. Confira o dispositivo selecionado antes de confirmar.

## Requisitos

- Arquitetura **x86_64**;
- conhecimento básico de linha de comando;
- acesso root para instalação e configuração inicial;
- para testes, um ambiente de desenvolvimento ou máquina virtual (2 GB de RAM recomendados).

## Características

- **Foco em programação** — ambiente pensado para desenvolver, com a linha de comando como interface principal;
- **Duas bases** — edição Debian 13 "Trixie" livre (deblobbed slim, sem blobs proprietários) e a nova edição Alpine, montada a partir de rootfs próprio;
- **Interface gráfica leve** — LXDE na edição Debian e LXQt na edição Alpine, apenas para os aplicativos com interface gráfica;
- **Arquitetura modular** — componentes que podem ser adicionados, removidos ou atualizados de forma independente;
- **Sistema enxuto** — poucos recursos desnecessários rodando; a ISO Alpine tem só 387 MB;
- **Boot BIOS e UEFI** na edição Alpine;
- **Foco em segurança** — permissões mínimas, serviços configurados com cuidado, controle de usuários e grupos, atualizações regulares e monitoramento simples de logs e recursos.

## Módulos

Os módulos previstos para o CAIO-OS incluem:

- [ ] Sistema base
- [ ] Rede e DNS
- [ ] Armazenamento
- [ ] Segurança e firewall
- [ ] Serviços locais
- [ ] Gerenciamento de usuários
- [ ] Utilitários de manutenção
- [ ] Shell e helpers simples
- [ ] Ferramentas de programação

## Status do projeto

O CAIO-OS é um projeto pessoal, desenvolvido de forma simples e orientado por necessidades reais: identificar uma necessidade, implementar com foco em simplicidade, validar em ambiente de testes, documentar e publicar a melhoria.

- A **versão 1.1** (edição Debian) é o primeiro lançamento público, com ISO disponível para download e testes — e a edição Debian pode continuar recebendo atualizações.
- A **nova base Alpine** já tem a primeira ISO de teste funcionando (liveboot, desktop LXQt, boot BIOS/UEFI). Os próximos passos são personalizar o bootloader, adicionar suporte a Wi-Fi, criar um instalador e incluir as ferramentas próprias do projeto.

## Contribuindo

Encontrou um problema ou tem uma sugestão?

1. Abra uma [issue](https://github.com/bazonecaiobazone-hash/caio-os/issues) descrevendo o que aconteceu;
2. Se for um bug, inclua a versão da ISO, seu hardware (ou VM) e os passos para reproduzir;
3. Ideias de módulos e melhorias também são bem-vindas.

## Licença

Este projeto é distribuído sob a [GNU General Public License v3.0](LICENSE) (GPL-3.0). Você pode usar, copiar, modificar e redistribuir o CAIO-OS, desde que versões modificadas redistribuídas também sejam publicadas sob a GPL-3.0, com o código-fonte disponível.
