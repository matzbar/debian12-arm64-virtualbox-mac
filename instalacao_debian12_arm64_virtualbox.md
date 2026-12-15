# Instalação do Debian 12 ARM64 no VirtualBox (Mac com Apple Silicon M4)

## 1. Objetivo

Criar uma máquina virtual chamada **Debian12 ARM64**, com Debian 12
(Bookworm) ARM64 e ambiente gráfico GNOME, no Oracle VirtualBox de um
MacBook Air M4.

Este roteiro foi revisado a partir de uma instalação real, que travou na etapa
de repositório. A causa foi o **DNS** que o NAT do VirtualBox entrega à VM.
Os passos já incluem a prevenção desse problema e, na seção 9, a forma de
diagnosticá-lo caso ele volte.

> **Nomes usados como exemplo:** VM `Debian12 ARM64`, hostname `debian-vm` e
> usuário `usuario`. Substitua pelos seus. Se mudar o nome da VM, use o mesmo
> nome nos comandos `VBoxManage`.

> **Resumo do problema encontrado:** a VM recebia IP normalmente pelo NAT
> (`10.0.2.15`), mas o DNS repassado do Mac era `244.x.x.x`. Esse
> endereço pertence à faixa reservada `240.0.0.0/4`, que não é roteável. O
> Mac consegue usá-lo (geralmente ele vem de VPN, proxy ou software de
> segurança), mas a VM não consegue. Resultado: nenhum nome era resolvido e o
> instalador não acessava `deb.debian.org`.

---

## 2. Pré-requisitos

- Mac com Apple Silicon (M1–M4).
- Oracle VirtualBox 7.1 ou mais recente, com suporte a ARM.
- Conexão do Mac à internet (neste caso, por Wi-Fi).
- ISO **netinst ARM64** do Debian 12, por exemplo:

```text
~/VirtualMachines/debian-12.10.0-arm64-netinst.iso
```

> **Atenção à arquitetura:** use a ISO `arm64`. A ISO `amd64` não funciona
> no VirtualBox de Macs com Apple Silicon.

> **Observação:** hoje o Debian 12 é `oldstable`, e a versão estável atual é
> o Debian 13 (trixie). O Debian 12 continua recebendo suporte. Se a VM não
> precisa ser especificamente Debian 12, considere instalar o 13. Os passos
> são praticamente os mesmos.

### 2.1. Disponibilizar o `VBoxManage` no Terminal

Vários passos usam o `VBoxManage` no **Terminal do macOS**. Para testar:

```bash
VBoxManage --version
```

Se aparecer "command not found", use o caminho completo:

```bash
/Applications/VirtualBox.app/Contents/MacOS/VBoxManage --version
```

---

## 3. Criar a máquina virtual

No VirtualBox, clique em **Nova** e preencha:

| Campo                            | Valor                               |
| -------------------------------- | ----------------------------------- |
| Nome                             | `Debian12 ARM64`             |
| Pasta                            | `~/VirtualMachines/Debian12-ARM64` |
| Imagem ISO                       | `debian-12.10.0-arm64-netinst.iso`  |
| Sistema                          | Linux                               |
| Distribuição                     | Debian                              |
| Versão                           | Debian (ARM 64-bit)                 |
| Instalação autônoma (Unattended) | **Desmarcada**                      |

> A pasta padrão `~/VirtualBox VMs` tinha sido excluída. Confirme que a pasta
> de destino existe ou deixe o VirtualBox criá-la.

### 3.1. Hardware virtual

| Recurso    | Usado na 1ª tentativa | Recomendado com GNOME |
| ---------- | --------------------- | --------------------- |
| Memória    | 2048 MB               | **4096 MB**           |
| CPUs       | 2                     | 2 a 4                 |
| EFI        | Habilitado            | Habilitado            |

> O GNOME funciona com 2 GB, mas fica lento. Com 4 GB o uso é bem mais
> confortável.

### 3.2. Disco virtual

| Campo                    | Valor                                                       |
| ------------------------ | ----------------------------------------------------------- |
| Opção                    | Criar um novo disco rígido virtual                          |
| Caminho                  | `~/VirtualMachines/Debian12-ARM64/Debian12 ARM64.vdi` |
| Tamanho                  | 20 GB (mínimo; **25–30 GB** recomendado com GNOME)          |
| Formato                  | VDI                                                         |
| Pré-alocar tamanho total | Desmarcado                                                  |

Clique em **Finalizar**. **Ainda não inicie a VM.**

---

## 4. Ajustar a rede ANTES de instalar (prevenção do erro de DNS)

### 4.1. Conferir o adaptador

Abra **Configurações → Rede → Adaptador 1**:

| Campo                     | Valor                                     |
| ------------------------- | ----------------------------------------- |
| Habilitar Placa de Rede   | Marcado                                   |
| Ligado a                  | NAT                                       |
| Tipo de Placa             | Intel PRO/1000 MT Desktop ou **virtio-net** |
| Virtual Cable Connected   | Marcado                                   |

> Na instalação real, a **Intel PRO/1000 MT** funcionou: a interface apareceu
> como `enp0s8` e recebeu IP. Se a placa não receber IP, troque para
> **Paravirtualized Network (virtio-net)**, que é a opção nativa para
> convidados ARM.

### 4.2. Fazer o Mac resolver o DNS da VM

Com a **VM desligada** e o VirtualBox **fechado**, rode no **Terminal do
macOS** (não dentro do Debian):

```bash
VBoxManage modifyvm "Debian12 ARM64" --natdnshostresolver1 on
```

> No VirtualBox 7, a forma nova da mesma opção é
> `--nat-dns-host-resolver1 on`. A forma antiga continua aceita.

Com essa opção, o DHCP do NAT entrega à VM o DNS `10.0.2.3`. Esse endereço
encaminha as consultas para o resolvedor do próprio Mac, que funciona mesmo
com VPN ou proxy ativos. Assim a VM não recebe mais aquele endereço `244.x`
inválido.

> Se aparecer `NS_ERROR_ABORT` ou "VM bloqueada", a VM ainda está ligada,
> pausada ou com estado salvo. Desligue-a (**Máquina → Fechar → Desligar a
> máquina**), descarte o estado salvo, se houver, e feche o VirtualBox com
> **⌘Q**. Se não resolver, encerre os processos que ficaram presos:
>
> ```bash
> killall VBoxSVC VBoxHeadless VirtualBoxVM 2>/dev/null
> ```

---

## 5. Instalação do Debian

Inicie a VM e escolha **Graphical install**.

### 5.1. Idioma, região e teclado

Escolha conforme sua preferência. Neste caso: Português (Brasil).

### 5.2. Rede

| Campo                | Valor             |
| -------------------- | ----------------- |
| Nome da máquina      | `debian-vm` |
| Nome de domínio      | (em branco)       |

### 5.3. Usuários e senhas

| Campo          | Valor             |
| -------------- | ----------------- |
| Senha de root  | definida          |
| Usuário comum  | `usuario`        |

> **Importante:** quando você define uma senha de root, o instalador **não
> instala o `sudo`** e não coloca o usuário no grupo `sudo`. Isso aconteceu
> nesta instalação (`sudo: comando não encontrado`), e a correção está na
> seção 7.2. Se preferir já ter o `sudo` funcionando, **deixe a senha de root
> em branco**. Nesse caso o primeiro usuário recebe `sudo` automaticamente.

### 5.4. Particionamento

- Método: **Assistido – usar o disco inteiro**.
- Disco: `SCSI1 (0,0,0) (sda)`, que é o disco virtual da VM.
- Esquema: **Todos os arquivos em uma partição**.

O instalador propôs:

1. ESP (partição de sistema EFI)
2. `/` em ext4
3. swap

Confirme **Sim** para gravar as alterações no disco.

> Essa confirmação apaga o disco selecionado. Aqui ele é o disco virtual
> recém-criado.

### 5.5. Mídia adicional

"Ler outra mídia de instalação?" → **Não**.

### 5.6. Espelho do repositório

| Campo   | Valor                                           |
| ------- | ----------------------------------------------- |
| País    | Brasil                                          |
| Espelho | `deb.debian.org` (ou `ftp.br.debian.org`)       |
| Proxy   | Em branco, a menos que a sua rede exija proxy   |

> **Neste ponto ocorreu o erro "Problemas no repositório do espelho de
> rede".** Se o passo 4.2 foi feito antes, o erro não deve aparecer. Se
> aparecer, siga a seção 9.1 sem sair do instalador.

### 5.7. Configurando o apt (lento, mas não travado)

A tela **"Configurando o apt — Obtendo arquivo 1 de 1"** pode parecer
travada. A barra avança aos saltos: o instalador consulta os repositórios
`bookworm`, `bookworm-updates` e `bookworm-security` um por vez, e cada
repositório inacessível espera o tempo limite antes de passar para o próximo.

- Espere **10 a 15 minutos**.
- Se aparecer um aviso dizendo que algum servidor não foi acessado, clique em
  **Continuar**.
- Se a barra ficar parada no mesmo ponto por mais de 15 minutos, clique em
  **Cancelar** e siga para a próxima etapa. Os repositórios podem ser
  corrigidos depois (seção 7).

### 5.8. Popularity-contest

"Participar do concurso de utilização de pacotes?" → **Não**. É opcional e
não interfere na instalação.

### 5.9. Seleção de software

Para ter o GNOME, marque:

- [x] Ambiente de área de trabalho Debian
- [x] GNOME
- [ ] Servidor SSH (opcional)
- [x] Utilitários de sistema padrão

> Nesta instalação, o GNOME **não foi instalado** pelo instalador, por causa
> da falha de DNS. Se acontecer o mesmo, conclua a instalação sem ambiente
> gráfico e instale o GNOME depois (seção 7.3).

### 5.10. Carregador de inicialização (EFI)

Se aparecer **"Forçar instalação extra para o caminho removível EFI?"** →
**Sim**.

> No VirtualBox ARM, a VM nem sempre guarda a entrada de boot na NVRAM. Com a
> cópia no caminho removível (`\EFI\BOOT\BOOTAA64.EFI`), a VM dá boot mesmo
> assim. Se ela não der boot e cair no **Shell UEFI**, esta foi a causa.

### 5.11. Fim da instalação

Em **"Instalação completada"**, clique em **Continuar**. A ISO costuma ser
ejetada automaticamente. Se a VM voltar ao instalador, desligue-a e remova a
ISO em **Configurações → Armazenamento**.

---

## 6. Primeira inicialização

Entre no console com o usuário `usuario`:

```text
Debian GNU/Linux 12 debian-vm tty1
debian-vm login: usuario
```

Kernel verificado nesta instalação: `6.1.0-32-arm64` (`aarch64`).

---

## 7. Pós-instalação

### 7.1. Conferir o DNS e os repositórios

Entre como root:

```bash
su -
```

Confira o DNS:

```bash
cat /etc/resolv.conf
```

| Resultado               | Significado                                              |
| ----------------------- | -------------------------------------------------------- |
| `nameserver 10.0.2.3`   | OK. O passo 4.2 está ativo.                              |
| `nameserver 244.x.x.x`  | Problema. Aplique o passo 4.2 (VM desligada) ou a seção 9.2. |

Atualize a lista de pacotes:

```bash
apt update
```

O resultado deve ser `Atingido`/`Obter` nas três fontes, **sem** `Falha
temporária resolvendo`.

> **Ocorrido nesta instalação:** o `apt update` falhou com `Falha temporária
> resolvendo 'deb.debian.org'` e `'security.debian.org'`. O DNS inválido
> tinha voltado, porque o DHCP o entregou de novo no boot.

O arquivo `/etc/apt/sources.list` deve conter:

```text
deb http://deb.debian.org/debian bookworm main non-free-firmware
deb http://deb.debian.org/debian bookworm-updates main non-free-firmware
deb http://security.debian.org/debian-security bookworm-security main non-free-firmware
```

Se ainda houver uma linha `deb cdrom:...`, comente-a com `#`.

### 7.2. Instalar o `sudo` e liberar o usuário

Como root:

```bash
apt install -y sudo
```

```bash
usermod -aG sudo usuario
```

A permissão vale a partir do próximo login do `usuario`.

### 7.3. Instalar o GNOME

A instalação baixa de 1 a 2 GB e pode levar algum tempo.

```bash
apt install -y task-gnome-desktop
```

Reinicie:

```bash
reboot
```

A tela de login do GNOME deve aparecer.

### 7.4. Atualizar o sistema

No terminal do GNOME:

```bash
sudo apt update && sudo apt full-upgrade -y
```

---

## 8. Acessar um shell durante a instalação

> **O que deu errado na instalação real:** o shell abriu com
> **⌘ esquerdo + fn + F2**, mas não houve como voltar à tela gráfica.
> **⌘ + F5** é o atalho do macOS que liga e desliga o **VoiceOver**, e o
> `chvt 5` não restaurou o instalador. Foi preciso **reiniciar a VM** e
> perder o progresso da instalação. Por isso, não troque de console com
> atalhos do teclado físico. Use o teclado virtual (8.1).

### 8.1. Método recomendado (testado): teclado virtual do VirtualBox

Na janela da VM, abra **Entrada → Teclado → Teclado na Tela** (Soft Keyboard)
e clique nas teclas da combinação:

| Ação                                    | Teclas no teclado virtual |
| --------------------------------------- | ------------------------- |
| Abrir o shell (console 2)               | **Ctrl + Alt + F2**, depois **Enter** |
| Ver o log do instalador (console 4)     | **Ctrl + Alt + F4**       |
| Voltar à tela gráfica do instalador     | **Ctrl + Alt + F5** (confirmado) |

> **Este foi o método que funcionou na instalação real.** O teclado virtual
> envia as teclas direto para a VM, sem passar pelos atalhos do macOS. Por
> isso não há conflito com o VoiceOver.

### 8.2. Alternativa: "Executar um shell" pelo menu do instalador

Esse método não usa atalhos nem troca de console:

1. Na tela de erro, clique em **Voltar** até chegar ao **menu principal** do
   instalador (a lista de etapas).
2. Escolha **Executar um shell** e confirme com **Continuar**.
3. Rode os comandos de diagnóstico e correção (seção 9.1).
4. Digite `exit` para voltar ao menu principal.
5. No menu, escolha **Configurar o gerenciador de pacotes** (ou a etapa
   seguinte) para continuar de onde parou.

> Esse método não foi testado na instalação real.

### 8.3. Se quiser usar atalhos mesmo assim

O conflito acontece porque a tecla Host padrão (⌘ esquerdo) somada às teclas
F coincide com atalhos do macOS. Há duas formas de resolver:

- **Desligar o atalho do VoiceOver:** em **Ajustes do Sistema → Teclado →
  Atalhos de Teclado → Acessibilidade**, desmarque **Ativar/desativar
  VoiceOver**.
- **Trocar a tecla Host:** no VirtualBox, em **Configurações/Preferências →
  Entrada → Máquina Virtual → Combinação da Tecla Host**, escolha outra tecla,
  por exemplo **⌘ direito** ou **⌥ direito**.

Com o VoiceOver desligado, o atalho do console *n* fica: **tecla Host +
fn + F*n***.

---

## 9. Diagnóstico e correção de rede/DNS

### 9.1. Durante a instalação

> Se o passo 4.2 (`--natdnshostresolver1 on`) foi feito **antes** de
> instalar, provavelmente esta seção não será necessária.

Quando aparecer o erro de espelho, abra o shell pelo teclado virtual
(**Ctrl + Alt + F2**, seção 8.1) e rode:

```bash
ip addr
```

```bash
ip route
```

```bash
cat /etc/resolv.conf
```

```bash
nslookup deb.debian.org
```

```bash
wget -O- http://deb.debian.org/debian/dists/bookworm/Release | head -5
```

> No `wget`, a opção é **`-O` (letra O maiúscula)**, não `-0` (zero). Com
> zero aparece `wget: invalid option -- '0'`. Esse erro de digitação
> aconteceu durante o diagnóstico.

Como interpretar:

| Sintoma                                           | Causa provável           | Ação                                         |
| ------------------------------------------------- | ------------------------ | -------------------------------------------- |
| Sem `inet 10.0.2.x` em `ip addr`                  | Placa de rede            | Trocar para virtio-net (4.1)                 |
| Tem IP, mas `Temporary failure in name resolution` | **DNS (este caso)**      | Corrigir o DNS (abaixo)                      |
| DNS resolve, mas o `wget` não conecta              | Proxy/firewall da rede   | Configurar proxy ou testar outra rede        |
| O `wget` funciona                                  | Espelho escolhido        | Voltar e escolher `deb.debian.org`           |

Correção do DNS dentro do instalador:

```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

Teste de novo com o `wget`. Na instalação real, o resultado foi `200 OK` e
apareceu `Codename: bookworm`. Depois volte à tela gráfica pelo teclado
virtual (**Ctrl + Alt + F5**), clique em **Voltar** e escolha o espelho
novamente.

> Não use `chvt` nem os atalhos do teclado físico para voltar: na instalação
> real isso não funcionou e obrigou a reiniciar a VM (seção 8).

> A mensagem `Cannot write to '-' (No such file or directory)` no fim do
> `wget ... | head -5` **não é erro**. Ela aparece porque o `head` fecha a
> saída depois de mostrar as 5 linhas.

> **Não volte até a etapa "Configurar a rede"** no instalador: ela grava de
> novo o DNS recebido por DHCP.

### 9.2. No sistema instalado

**Solução definitiva (recomendada):** o passo 4.2 (`--natdnshostresolver1
on`), com a VM desligada. Depois de religar, confira se
`/etc/resolv.conf` mostra `10.0.2.3`.

**Solução imediata (temporária):** como root:

```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

> Essa alteração é perdida quando o DHCP renova a configuração ou quando a VM
> reinicia.

**Alternativa dentro da VM, se não for possível alterar o VirtualBox.**

Antes do GNOME (rede gerenciada pelo ifupdown/dhclient), acrescente esta
linha a `/etc/dhcp/dhclient.conf`:

```text
supersede domain-name-servers 8.8.8.8, 1.1.1.1;
```

Com o GNOME (rede gerenciada pelo NetworkManager):

```bash
nmcli connection show
```

```bash
sudo nmcli connection modify "NOME_DA_CONEXAO" ipv4.ignore-auto-dns yes ipv4.dns "8.8.8.8 1.1.1.1"
```

```bash
sudo nmcli connection up "NOME_DA_CONEXAO"
```

> `8.8.8.8` (Google) e `1.1.1.1` (Cloudflare) são DNS públicos. Em redes
> corporativas que bloqueiam DNS externo, use o DNS indicado pelo
> administrador da rede, ou prefira o `--natdnshostresolver1`.

### 9.3. IPv6

A VM recebe um endereço IPv6 do NAT (`fd17:...`). Se o DNS funcionar, mas os
downloads ficarem parados, desative o IPv6 temporariamente para testar:

```bash
echo 1 > /proc/sys/net/ipv6/conf/all/disable_ipv6
```

---

## 10. Resumo das configurações

| Item                     | Configuração/resultado                                |
| ------------------------ | ----------------------------------------------------- |
| Host                     | MacBook Air M4, conectado por Wi-Fi                   |
| Máquina virtual          | `Debian12 ARM64`                               |
| Sistema                  | Debian 12 (Bookworm) ARM64, kernel `6.1.0-32-arm64`   |
| ISO                      | `debian-12.10.0-arm64-netinst.iso`                    |
| RAM / CPUs               | 2048 MB / 2 (recomendado: 4096 MB com GNOME)          |
| Firmware                 | EFI                                                   |
| Disco                    | VDI, 20 GB, alocação dinâmica                         |
| Hostname / domínio       | `debian-vm` / em branco                         |
| Usuário                  | `usuario` (adicionar ao grupo `sudo`)                |
| Rede                     | NAT, Intel PRO/1000 MT (`enp0s8`), IP `10.0.2.15`     |
| DNS recebido (problema)  | `244.x.x.x` (faixa 240.0.0.0/4), inacessível pela VM |
| Correção definitiva      | `VBoxManage modifyvm ... --natdnshostresolver1 on`    |
| Correção temporária      | `nameserver 8.8.8.8` em `/etc/resolv.conf`            |
| Ambiente gráfico         | GNOME (`task-gnome-desktop`), instalado após o boot   |
| Situação                 | **Instalação concluída e validada**                   |

---

## 11. Validação final

Itens confirmados após a instalação:

- [x] DNS definitivo funcionando com `--natdnshostresolver1 on` (sem precisar editar `/etc/resolv.conf` a cada boot).
- [x] `apt update` sem erros de resolução de nomes.
- [x] `sudo` instalado e `usuario` no grupo `sudo`.
- [x] GNOME instalado e tela de login funcionando.
- [x] VM inicializando sem a ISO (boot EFI correto).

Próximos passos opcionais:

- [ ] Guest Additions (ajuste automático de resolução, área de transferência compartilhada, arrastar e soltar).
- [ ] Pastas compartilhadas entre o Mac e a VM.
- [ ] Criar um **snapshot** da VM neste estado limpo (**Máquina → Tirar Snapshot**), para restaurar se algo der errado depois.

> **Status:** instalação concluída e validada. A VM está pronta para uso.
