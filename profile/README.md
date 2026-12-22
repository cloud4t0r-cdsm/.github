# CDSM — Cloud4t0r Distributed Shared Memory

**CDSM** regroupe les projets de mémoire partagée distribuée de Cloud4t0r :
une bibliothèque C de synchronisation de variables de cluster et un shell
GNU bash patché qui l'utilise pour partager automatiquement des variables
entre sessions et machines.

## Projets

### [libcdsm](https://github.com/cloud4t0r-cdsm/libcdsm)

Bibliothèque C de mémoire partagée distribuée :

- synchronisation de variables de cluster avec merge **LWW** déterministe ;
- transport réseau entre agents, chiffrement **AES-256-GCM** et dérivation
  **Argon2id** (OpenSSL ≥ 3.2) ;
- format filaire **v3** avec tombstones et GC automatique ;
- tests unitaires, ASan/UBSan/TSan et tests réseau (netns).

### [cbash](https://github.com/cloud4t0r-cdsm/cbash)

Shell basé sur **GNU bash 5.3.15 patché** :

- variables déclarées avec `declare -C` partagées automatiquement ;
- agent `cdsm-agent` (socket Unix, systemd socket activation) et builtin
  `sharedvars.so` chargé automatiquement ;
- synchronisation persistante `SUBSCRIBE`/`NOTIFY`, `shared_export`,
  `shared_unset`, `shared_list`, `shared_status`, `shared_reset --yes` ;
- RPM portables signés GPG, basés **Debian 11 / glibc 2.31** avec OpenSSL,
  zlib et terminfo liés statiquement.

## Installation automatique

Le script `install.sh` de `cbash` installe ou met à jour `libcdsm` + `cbash`
et configure un cluster CDSM de façon interactive (bannière animée, couleurs,
valeurs par défaut proposées) :

```sh
curl -fsSL https://raw.githubusercontent.com/cloud4t0r-cdsm/cbash/main/install.sh | bash
```

Ou après téléchargement et relecture :

```sh
curl -fsSLO https://raw.githubusercontent.com/cloud4t0r-cdsm/cbash/main/install.sh
less install.sh
bash install.sh
```

Ce que fait `install.sh` :

- **choisit automatiquement** les RPM portables signés depuis les Releases
  GitHub si la machine est x86_64 avec glibc ≥ 2.31 et `dnf`/`yum`
  (Fedora, RHEL/Rocky 9+...) ; sinon compile et installe depuis les sources
  (OpenSSL 3.5.4 statique construit si nécessaire) ;
- **met à jour** l'installation si `cbash` est déjà présent ;
- demande les paramètres du cluster avec valeurs par défaut : nom
  (`moncluster`), token (réutilisé ou généré), CIDR (réseau local détecté),
  port (`9000`), budget (`1048576`), options GC/timeouts optionnelles ;
- écrit `/etc/cbash/<cluster>.env` (`0600 root:root`), crée groupe `cdsm` /
  compte `cdsm-agent`, ajoute l'utilisateur au groupe `cdsm` ;
- installe et **démarre le service avec activation au boot** : systemd
  (`cbash-agent@<cluster>.socket` + `.service`), OpenRC, SysV init ou lanceur
  manuel selon le système.

Options utiles : `--version vX.Y.Z`, `--from-rpm`, `--from-source`,
`--cluster NAME`, `--cidr CIDR`, `--port PORT`, `--budget OCTETS`,
`--no-config`, `--non-interactive`, `--plain`, `--help`.

```sh
bash install.sh --help
```

À la fin :

```sh
export CBASH_SOCKET=/run/cbash/<cluster>.sock
exec cbash
```

Si `CBASH_SOCKET` n'est pas définie et qu'un seul cluster est configuré dans
`/etc/cbash`, `cbash` sélectionne et exporte automatiquement son socket
(`/run/cbash/<cluster>.sock`). Si plusieurs clusters existent, `declare -C`
affiche la liste des clusters disponibles dans `/etc/cbash` et la valeur de
`CBASH_SOCKET` à définir.

## Désinstallation

Le script gère aussi la désinstallation :

```sh
# Désinstallation complète (confirmation interactive)
sudo bash install.sh --uninstall

# Sans confirmation (scripts / automatisation)
sudo bash install.sh --uninstall --yes

# Retirer uniquement un cluster (les autres et les binaires restent)
sudo bash install.sh --uninstall --cluster moncluster --yes

# Directement depuis GitHub
curl -fsSL https://raw.githubusercontent.com/cloud4t0r-cdsm/cbash/main/install.sh \
  | sudo bash -s -- --uninstall
```

`--uninstall` arrête et supprime le service et la configuration du/des
cluster(s) ciblé(s) (systemd, OpenRC, SysV init ou lanceur manuel), les
fichiers `/etc/cbash/<cluster>.env` et `/run/cbash/<cluster>.sock`. Si c'est
le dernier cluster, il retire aussi les paquets RPM (ou les binaires et
bibliothèques installés depuis les sources), `/etc/tmpfiles.d/cbash.conf`, le
compte `cdsm-agent` et le groupe `cdsm` ; le préfixe OpenSSL statique
`/opt/openssl-3.5.4` est conservé avec un avertissement.

## Installation manuelle (RPM)

Les RPM signés sont publiés dans les **Releases** des deux dépôts :
[libcdsm releases](https://github.com/cloud4t0r-cdsm/libcdsm/releases) ·
[cbash releases](https://github.com/cloud4t0r-cdsm/cbash/releases)

```sh
rpm --import packaging/RPM-GPG-KEY-cloud4t0r.asc
rpm --checksig libcdsm-1.0.0-1.x86_64.rpm cbash-1.0.0-1.x86_64.rpm
sudo dnf install ./libcdsm-1.0.0-1.x86_64.rpm ./cbash-1.0.0-1.x86_64.rpm
```

Les RPM portables nécessitent une **glibc ≥ 2.31** (Debian 11+, Ubuntu 22.04+,
RHEL/Rocky 9+, Fedora récent). Pour une glibc antérieure ou une libc
non-glibc (Alpine/musl…), installer depuis les sources : voir
`docs/INSTALL.md` dans chaque dépôt.

Clé de signature des releases : empreinte
`96212C2ED364CDF09CDD09CAFF491709126ABD7C`
(`packaging/RPM-GPG-KEY-cloud4t0r.asc` dans les deux dépôts).

## Licence

- `libcdsm` : MIT — voir [LICENSE](https://github.com/cloud4t0r-cdsm/libcdsm/blob/main/LICENSE).
- `cbash` : GPL-3.0-only — voir [LICENSE](https://github.com/cloud4t0r-cdsm/cbash/blob/main/LICENSE).
