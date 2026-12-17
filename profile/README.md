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

## Installation rapide (RPM)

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
