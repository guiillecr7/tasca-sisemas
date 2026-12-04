# Activitat: Monitoratge, diagnòstic i automatització en Linux

**Alumne:** Guillermo Solernou
**Servidor:** Ubuntu Server 26.04.1 LTS (màquina virtual VirtualBox, hostname `nsl`)
**Gestor web (activitat anterior):** Cockpit

> ⚠️ **Els apartats marcats com `PENDENT` encara no tenen captura.** Fes la prova, afegeix la imatge a `captures/` i substitueix la línia `PENDENT` per `![descripció](captures/nom.png)`.

---

## Part 1. Característiques de les eines de monitoratge

### 1.1 Recol·lecció d'informació del sistema

#### `lscpu` — informació del processador
```bash
lscpu
```
![lscpu](captures/01-lscpu.png)

Resultats més rellevants:
- **Processador:** Intel(R) Core(TM) Ultra 5 235, arquitectura 64 bits (modes 32 i 64 bits), *little endian*.
- **CPU assignada a la VM:** 1 CPU, 1 nucli, 1 fil per nucli, 1 sòcol.
- **Virtualització:** el sistema detecta que s'executa en un entorn virtualitzat (`Hypervisor vendor: KVM`, `Virtualization type: full`).
- **Caches:** L1d 48 KiB, L1i 64 KiB, L2 3 MiB, L3 24 MiB.
- **Vulnerabilitats:** la majoria apareixen com *Not affected*; amb mitigacions per a Spectre v1/v2 i Retbleed, i `Spec store bypass: Vulnerable`.

![Final de lscpu](captures/02-lscpu-final-lshw.png)

#### `lshw -short` — resum del maquinari
```bash
sudo lshw -short
```
A la mateixa captura anterior es veu la sortida de `lshw`:
- **Sistema:** VirtualBox; **memòria:** 4 GiB de memòria de sistema i 128 KiB de BIOS.
- **Processador:** Intel(R) Core(TM) Ultra 5 235.
- **Xarxa:** dues targetes `82540EM Gigabit Ethernet` (`enp0s3` i `enp0s8`).
- **Emmagatzematge:** disc `/dev/sda` de 26 GiB (VBOX HARDDISK), amb una partició BIOS boot de 1023 KiB (`sda1`) i una de 24 GiB EXT4 (`sda2`); unitat de CD-ROM.
- **Altres:** targeta gràfica SVGA II, controlador d'àudio AC'97, controladors USB OHCI/EHCI.

#### `dmidecode -t system` — informació de la BIOS/sistema
```bash
sudo dmidecode -t system
```
![dmidecode](captures/03-dmidecode.png)

Mostra que el fabricant és **innotek GmbH**, el producte **VirtualBox**, versió 1.2, la família *Virtual Machine*, juntament amb el número de sèrie i l'UUID de la màquina virtual.

### 1.2 Comparativa d'eines de monitoratge en temps real

#### `top`
```bash
top
```
![top](captures/06-top.png)

`top` mostra en temps real: temps d'activitat i *load average* (0,39 / 0,25 / 0,09), 142 tasques (2 en execució, 140 dormint, 0 zombies), ús de CPU (pràcticament 100 % *idle*) i de memòria (3399 MiB totals, ~516 MiB usats, ~2014 MiB lliures, ~1084 MiB en buffer/cache), i la llista de processos amb PID, usuari, prioritat, `VIRT`/`RES`/`SHR`, `%CPU`, `%MEM` i comanda.

#### `htop`
```bash
sudo apt install htop
htop
```
PENDENT: captura de `htop`.

Diferències respecte a `top` (a completar amb la prova): `htop` ofereix colors, barres gràfiques per a cada CPU i per a memòria/swap, desplaçament horitzontal i vertical, cerca i filtre, vista en arbre de processos i possibilitat d'enviar senyals (kill) amb les tecles de funció.

#### `free -h` i `vmstat`
```bash
free -h
vmstat 1 5
```
Primera mesura:

![free -h (1)](captures/04-free-h-1.png)
![vmstat (1)](captures/05-vmstat-1.png)

Segona mesura (després d'executar `top`):

![free -h (2)](captures/07-free-h-2.png)
![vmstat (2)](captures/08-vmstat-2.png)

Resultats:
- `free -h`: la memòria total és de **3,3 GiB**. A la primera mesura hi ha 591 MiB usats, 1,8 GiB lliures i 2,7 GiB disponibles; a la segona, 516 MiB usats, 2,0 GiB lliures i 2,8 GiB disponibles. Els 1,1 GiB de `buff/cache` són memòria que el nucli pot alliberar si cal. **El swap és de 0 B**: el servidor no té espai d'intercanvi configurat.
- `vmstat 1 5`: mostra 5 mostres amb 1 segon d'interval. `swpd` = 0 i `si`/`so` = 0 confirmen que no hi ha swapping. La memòria lliure és ~1,9–2,0 GB, i la CPU està ~100 % inactiva (`id`). Les columnes `in` i `cs` indiquen interrupcions i canvis de context per segon.

Diferències entre les dues eines:

| | `free -h` | `vmstat` |
|---|---|---|
| Informació | Instantània de memòria i swap, amb unitats llegibles | Memòria, swap, processos, I/O, interrupcions i CPU |
| Refresc | Una sola vegada (s'ha de repetir) | Periòdic (`vmstat 1 5` = 5 mostres, 1 s) |
| Unitats | Llegibles (`-h`) | KB per defecte |
| Ús ideal | Veure ràpidament quanta RAM queda | Detectar tendències: swapping, cua d'execució, espera d'I/O |

#### `btop`
```bash
sudo apt install btop
btop
```
PENDENT: captura de `btop`.

Diferències (a completar amb la prova): `btop` és una eina amb interfície de text més moderna i completa que `top`/`htop`: gràfics d'historial de CPU, memòria, disc i xarxa a la mateixa pantalla, menú configurable, suport de ratolí i temes de colors.

#### Monitoratge des del gestor web (Cockpit)
La pàgina **Visió global** de Cockpit resumeix l'estat del servidor: ús de CPU (%) i memòria (0,51 / 3,3 GiB), estat de salut (actualitzacions disponibles, intents d'inici de sessió incorrectes), informació del sistema i configuració. L'enllaç **Veure mètriques i històric** dona accés a gràfics de CPU, memòria, disc i xarxa al llarg del temps.

![Visió global de Cockpit](captures/17-cockpit-visio-global.png)

PENDENT: captura de la pàgina de mètriques i històric de Cockpit.

Comparació amb les eines de línia d'ordres:
- **Avantatges de Cockpit:** interfície gràfica, històric de mètriques, accés remot des del navegador i sense memoritzar comandes.
- **Avantatges de la línia d'ordres:** són més ràpides i lleugeres, tenen més detall (per procés, per columna) i es poden fer servir per SSH i en scripts.

### 1.3 Anàlisi de la configuració de xarxa

#### `ip addr`
```bash
ip addr
```
![ip addr](captures/09-ip-addr.png)

| Interfície | Estat | Adreça IPv4 | Observacions |
|---|---|---|---|
| `lo` | UP | 127.0.0.1/8 | Loopback |
| `enp0s3` | UP | 192.168.2.23/24 | Adaptador amb adreça IPv6 global dinàmica (`fd17:...`) i enllaç local |
| `enp0s8` | UP | 192.168.10.1/24 | Segon adaptador (xarxa interna), amb IPv6 d'enllaç local |

#### `ss` — sockets i ports en escolta
```bash
ss -tulpn
```
![ss](captures/10-ss.png)

Ports en escolta identificats:

| Port | Protocol | Servei probable |
|---|---|---|
| 22 | TCP | SSH (`sshd`) |
| 53 | TCP/UDP | DNS (a `127.0.0.1`, `127.0.0.53/54`, `192.168.2.23` i `192.168.10.1`) |
| 111 | TCP/UDP | `rpcbind` |
| 631 | TCP | CUPS (impressió) |
| 953 | TCP (127.0.0.1 i ::1) | Canal de control `rndc` (BIND) |
| 2049 | TCP | NFS |
| 5353 | UDP | mDNS |
| 323 | UDP | Servei de temps (chrony) |
| **9090** | TCP | **Cockpit** (gestor web) |
| Altres alts (46025, 43051, 42805, 40387, 60635...) | TCP/UDP | Ports dinàmics, típicament serveis RPC/NFS |

Nota: els serveis són una identificació probable segons el port; es poden confirmar amb la columna del procés (`-p`).

---

## Part 2. Monitorització i diagnòstic d'emmagatzematge

### 2.1 Anàlisi de l'espai de disc

#### `df -h`
```bash
df -h
```
![df -h](captures/11-df-h.png)

El sistema de fitxers arrel és `/dev/sda2`: **25 GB** de mida, **4,7 GB usats** (21 %) i **19 GB disponibles**. La resta són sistemes de fitxers temporals en memòria (`tmpfs`) i d'arrencada (`/run/credentials/...`).

#### `du -sh /var/log`
```bash
sudo du -sh /var/log
```
![du i journalctl](captures/12-du-journalctl-ssh.png)

El directori `/var/log` ocupa **646 MB**, una mida notable per a un sistema tan nou; indica que els registres (en particular el *journal*) creixen ràpidament.

#### `ncdu`
```bash
sudo apt install ncdu
sudo ncdu /
```
PENDENT: captura de `ncdu`.

`ncdu` permet navegar amb les fletxes pels directoris ordenats per mida, veure barres proporcionals i entrar a cada carpeta per identificar què ocupa més espai (a diferència de `du`, que només imprimeix totals).

### 2.2 Diagnòstic de rendiment d'I/O

```bash
sudo apt install sysstat
iostat -xz 1
```
PENDENT: captura de `iostat -xz 1`.

Mètriques a observar i explicar:
- `r/s` i `w/s`: lectures i escriptures per segon.
- `rkB/s` i `wkB/s`: dades llegides i escrites per segon, en KB.
- `%util`: percentatge de temps que el dispositiu ha estat ocupat (prop del 100 % indica saturació).
- `await`: temps mitjà d'espera (ms) de les operacions d'I/O; valors alts indiquen un disc lent o saturat.

---

## Part 3. Logs del sistema

### 3.1 Consulta i filtre amb `journalctl`

```bash
journalctl                  # tots els registres del journal
journalctl -u ssh -n 20     # només el servei SSH (últimes 20 línies)
journalctl -f               # registres en temps real
journalctl -p err -n 20     # només errors
```

#### `journalctl -u ssh`
![journalctl -u ssh](captures/12-du-journalctl-ssh.png)

Només es mostren els missatges del servei SSH. Es veu que `sshd` s'arrenca a cada inici del sistema (17:47, 17:59, 18:03, 18:58 i 19:04 del 4 de desembre), amb el missatge *Server listening on 0.0.0.0 port 22*; les línies `-- Boot ... --` separen els diferents arrencs.

#### `journalctl -f`
PENDENT: captura de `journalctl -f`.

#### Intent de connexió SSH fallit
PENDENT: captura de l'intent fallit des d'un altre equip (per exemple `ssh usuari_inexistent@192.168.2.23`) i de la línia de registre generada (normalment `Failed password for ...` o `Invalid user ...` de `sshd`).

#### `journalctl -p err`
![journalctl -p err](captures/13-journalctl-ssh-err.png)

Només es mostren els missatges de prioritat *error* o superior. Els errors trobats són:
- `vmwgfx ... seems to be running on an unsupported hypervisor` / `This configuration is likely broken` / `Please switch to a supported graphics device`: el controlador gràfic `vmwgfx` (de VMware) no és compatible amb VirtualBox. Es repeteix a cada arrencada i és inofensiu en un servidor sense entorn gràfic; es pot evitar canviant el controlador gràfic de la VM a *VBoxSVGA* o *VBoxVGA*.
- `KHO: Failed to reserve lowmem scratch buffer`: avís del nucli durant l'arrencada, sense impacte funcional.

### 3.2 Consulta des del gestor web (Cockpit)

PENDENT: captura de la secció **Registres** de Cockpit.

Funcionalitats que cal documentar: filtre per període (avui, 24 h, 7 dies, etc.), per **prioritat** (errors, avisos...), per **servei** i cerca de text. A la **Visió global** de Cockpit també es veu un avís d'intents d'inici de sessió incorrectes, amb enllaç a l'historial d'inicis de sessió (captura 17 de més amunt).

PENDENT: captura dels registres d'autenticació amb els intents de connexió fallits identificats.

---

## Part 4. Automatització de tasques amb cron

Es programa una tasca al `crontab` de l'administrador perquè cada dia a les 20:00 s'actualitzi el sistema.

**Pas 1.** Obrir el crontab de root:
```bash
sudo crontab -e
```
La primera vegada indica *no crontab for root - using an empty one* i demana triar l'editor (opció 1: `nano`).

![sudo crontab -e](captures/14-crontab-e.png)

**Pas 2.** Afegir la línia al final del fitxer:
```
0 20 * * * apt update && apt upgrade -y
```
Significat dels camps: minut `0`, hora `20`, qualsevol dia del mes (`*`), qualsevol mes (`*`), qualsevol dia de la setmana (`*`) i, finalment, la comanda.

![Edició amb nano](captures/15-nano-crontab.png)

**Pas 3.** Desar (`Ctrl+O`, Intro) i sortir (`Ctrl+X`). El sistema respon *crontab: installing new crontab*.

**Pas 4.** Comprovar que la tasca s'ha afegit:
```bash
sudo crontab -l
```
![sudo crontab -l](captures/16-crontab-l.png)

La darrera línia confirma que la tasca `0 20 * * * apt update && apt upgrade -y` està programada correctament.
