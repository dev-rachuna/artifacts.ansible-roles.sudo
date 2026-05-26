# <img src=".gitlab/ansible.png" alt="linux" height="30"/> sudo

Rola Ansible do instalacji sudo i nadania uprawnien NOPASSWD dla grup administracyjnych na popularnych dystrybucjach Linuksa.

---

## Wsparcie systemow

- Debian/Ubuntu (apt)
- RHEL/CentOS (yum)
- Alpine (apk)

---

## Wymagania

- Ansible (tested na 2.12+)
- Uprawnienia `become: true`
- Docker (do uruchamiania testow Molecule)

---

## Jak dziala rola

1. `tasks/install.yml`:
   - Aktualizuje cache APT (Debian/Ubuntu) i instaluje `sudo` generycznym modulem `package`.
1. `tasks/config.yml`:
   - Buduje liste grup (domyslna `var_sudo_maintenance_group` + `in_custom_groups`).
   - Upewnia sie ze `/etc/sudoers.d` jest wlaczone w `/etc/sudoers`.
   - Tworzy plik `/etc/sudoers.d/ansible-sudo` z regulami `NOPASSWD:ALL` dla wszystkich skonfigurowanych grup.
   - Waliduje plik przez `visudo -cf %s` przed zapisem.

---

## Architektura (flow)

```mermaid
flowchart TD
    Start([Start roli sudo]) --> Main[tasks/main.yml]
    Main --> Install[tasks/install.yml]
    Main --> Config[tasks/config.yml]

    subgraph INSTALL[Instalacja]
        Install --> OsCheck{ansible_facts.os_family}
        OsCheck -->|Debian| AptCache[apt update_cache<br/>cache_valid_time=3600]
        OsCheck -->|RedHat/Alpine| SkipCache[pomin cache]
        AptCache --> Pkg[package: var_sudo_packages<br/>state=present]
        SkipCache --> Pkg
    end

    subgraph VARS[vars/main.yml]
        V1[_var_sudo_maintenance_group_map]
        V2[_var_sudo_packages_map]
        V3[var_sudo_config_path<br/>/etc/sudoers.d/ansible-sudo]
    end

    V1 -.-> Groups
    V2 -.-> Pkg
    V3 -.-> Template

    subgraph CONFIG[Konfiguracja]
        Pkg --> Groups[set_fact: configure_sudo_groups<br/>= maintenance_group + in_custom_groups]
        Groups --> Check{grupy puste?}
        Check -->|tak| Fail[/fail: brak grup/]
        Check -->|nie| Includedir[lineinfile /etc/sudoers<br/>@includedir /etc/sudoers.d<br/>validate: visudo -cf]
        Includedir --> Template[template sudoers_groups.j2<br/>-> var_sudo_config_path<br/>mode=0440, validate: visudo -cf]
        Template -->|notify| Handler[[handler: Validate sudoers<br/>visudo -cf /etc/sudoers]]
    end

    Handler --> End([Koniec])
    Fail --> Stop([Stop: blad])

    classDef task fill:#e1f5ff,stroke:#0288d1,color:#000
    classDef var fill:#fff9c4,stroke:#f9a825,color:#000
    classDef handler fill:#f8bbd0,stroke:#c2185b,color:#000
    classDef decision fill:#dcedc8,stroke:#558b2f,color:#000
    class Main,Install,Config,AptCache,Pkg,Groups,Includedir,Template task
    class V1,V2,V3 var
    class Handler handler
    class OsCheck,Check decision
```

---

## Zmienne

- `in_custom_groups` (lista, domyslnie `[]`) — dodatkowe grupy, ktore maja otrzymac `NOPASSWD:ALL`.
- `var_sudo_config_path` (domyslnie `/etc/sudoers.d/ansible-sudo`) — plik sudoers, do ktorego zapisywane sa reguly.
- `var_sudo_maintenance_group` (ustalane w `vars/main.yml`) — grupa administracyjna zalezna od systemu:
  - Debian/Ubuntu: `sudo`
  - RHEL/CentOS: `wheel`
  - Alpine: `wheel`
  - fallback: `sudo`
- `var_sudo_packages` — lista pakietow sudo dla danej rodziny systemu (ustawiana w `vars/main.yml`).

---

## Przyklad uzycia

```yaml
- hosts: all
  become: true
  roles:
    - role: sudo
      vars:
        in_custom_groups:
          - devops
          - support
```

---

## Contributions

Jeśli masz pomysły na ulepszenia, zgłoś problemy, rozwidl repozytorium lub utwórz Merge Request. Wszystkie wkłady są mile widziane!
[Contributions](CONTRIBUTING.md)

---

## License

[Licencja](LICENSE) oparta na zasadach Creative Commons BY-NC-SA 4.0, dostosowana do potrzeb projektu.

---

## Author Information

| ![Maciej Rachuna](https://gitlab.com/uploads/-/system/user/avatar/8161705/avatar.png?width=120px) |
|---------------------------------------------------------------------------------------------------|
| [Maciej Rachuna](https://gitlab.commrachuna)                                                      |
