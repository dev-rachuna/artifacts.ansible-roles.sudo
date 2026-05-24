# CLAUDE.md

Plik z wytycznymi dla Claude Code przy pracy z tym repozytorium.

## Opis roli

Ansible role `sudo` — instaluje pakiet `sudo` oraz konfiguruje reguły `NOPASSWD:ALL` dla grup administracyjnych (domyślnej systemowej oraz dodatkowych). Działa na rodzinach: Debian, RedHat, Alpine.

## Struktura katalogów

- [tasks/main.yml](tasks/main.yml) — punkt wejścia, importuje `install.yml` i `config.yml`.
- [tasks/install.yml](tasks/install.yml) — odświeża cache APT (Debian) i instaluje pakiety z `var_sudo_packages`.
- [tasks/config.yml](tasks/config.yml) — buduje listę grup, włącza `@includedir /etc/sudoers.d`, renderuje szablon sudoers.
- [defaults/main.yml](defaults/main.yml) — `in_custom_groups: []`.
- [vars/main.yml](vars/main.yml) — mapy zależne od OS: `var_sudo_maintenance_group`, `var_sudo_packages`, ścieżka `var_sudo_config_path`.
- [handlers/main.yml](handlers/main.yml) — handler `Validate sudoers` (`visudo -cf`).
- [templates/sudoers_groups.j2](templates/sudoers_groups.j2) — generuje wpisy `%group ALL=(ALL:ALL) NOPASSWD:ALL`.
- [molecule/](molecule/) — testy na kontenerach Docker.

## Konwencje

- Nazwy zmiennych publicznych: prefix `in_` (input od użytkownika) oraz `var_` (wewnętrzne/ustalane w `vars/`).
- Wewnętrzne mapy zależne od OS mają prefix `_var_` i są używane do obliczania `var_*`.
- Każdy zapis do plików sudoers MUSI być walidowany przez `visudo -cf %s` (parametr `validate:` w module lub handler).
- Komunikaty i komentarze w zadaniach są po polsku (bez polskich znaków diakrytycznych w kodzie — spójność z istniejącym stylem).
- Nazwy tasków w języku polskim lub angielskim zgodnie z istniejącym stylem pliku.

## Zmienne wejściowe

- `in_custom_groups` (list, default `[]`) — dodatkowe grupy otrzymujące NOPASSWD.
- `var_sudo_config_path` (default `/etc/sudoers.d/ansible-sudo`).
- `var_sudo_maintenance_group` — mapowane: Debian→`sudo`, RedHat→`wheel`, Alpine→`wheel`.
- `var_sudo_packages` — lista pakietów do instalacji (domyślnie `[sudo]`).

## Testowanie

```bash
molecule test
```

Testy wymagają Dockera. Przed commitem uruchom `ansible-lint`.

## Wskazówki dla Claude

- Nie modyfikuj bezpośrednio `/etc/sudoers` — dodawaj pliki do `/etc/sudoers.d/`.
- Zawsze używaj `validate: "visudo -cf %s"` przy zapisach do plików sudoers.
- Przy dodawaniu wsparcia nowego OS — rozszerz mapy `_var_sudo_*_map` w [vars/main.yml](vars/main.yml), nie dodawaj logiki `when:` w taskach.
- Nie wprowadzaj zmiennych łamiących prefiksy `in_` / `var_`.
