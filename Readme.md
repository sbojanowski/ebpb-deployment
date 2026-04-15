# Instrukcja instalacji aplikacji EBPB (European Bison Pedigree Book)

## Wymagania dla hostingu aplikacji EBPB

### Opis środowiska aplikacji EBPB

Środowisko hostingowe musi zapewniać uruchomienie poszczególnych komponentów aplikacji EBPB w postaci kontenerów z wykorzysaniem środowiska Docker, na podstawie wcześniej przygotowanych obrazów kontenerów.

Lista kontenerów niezbędnych do uruchomienia aplikacji EBPB obejmuje:
- `ebpb-backend` - kontener backendowy: **Python + Flask + SQLAlchemy**,

- `ebpb-frontend` - kontener frontendowy: aplikacja stworzona przy użyciu środowiska **Flutter**, wygenerowana jako statyczna aplikacja webowa,
- `ebpb-frontend-assets` - kontener **nginx** do serwowania obrazów na potrzebu aplikacji frontendowej EBPB,
- `ebpb-proxy` - kontener **nginx** jako reverse proxy.
- `ebpb-database` - kontener bazy danych: **PostgreSQL** lub instancja bazy danych PostgreSQL uruchomiona poza środowiskiem konteneryzacji Docker.

Wszystkie niezbędne usługi będa uruchamiane na podstawie mechanizmu Docker Compose, dla którego przygotowany jest dedykowany plik konfiguracyjny `docker-compose.yml` dla całej aplikacji.


### Minimalna konfiguracja hostingu dla aplikacji EBPB

Minimalna konfiguracja hostingu dla środowiska produkcyjnego powinna obejmować:
- 4 vCPU,
- 8 GB RAM,
- 60 GB SSD,
- 1 publiczny adres IP,
- możliwość zwiększenia zasobów bez pełnej reinstalacji środowiska.

Hosting musi umożliwiać uruchamianie aplikacji w postaci kontenerów Docker.
Musi umożliwiać konfigurację prywatnej sieci wewnętrznej pomiędzy kontenerami oraz zapewniać trwałość danych niezależnie od cyklu życia kontenerów.

## Konfuguracja bazy danych PostgreSQL dla aplikacji backendowej EBPB

Aplikacja backendowa EBPB współpracuje z bazą danych PostgreSQL, która jest niezbędna do przechowywania danych aplikacji. Baza danych PostgreSQL może być uruchomiona w postaci kontenera Docker lub jako instancja bazy danych uruchomiona poza środowiskiem konteneryzacji Docker.

Schemat i poszczególne dane bazy danych aplikacji EBPB zapisane są w pliku kopii zapasowej wykonanej za pomocą narzędzia `pg_dump` i znajdują się w katalogu `ebpb-database`. 

Odtwarzanie kopii zapasowej bazy danych PostgreSQL przeprowadza się za pomocą narzędzia `pg_restore`, które jest częścią pakietu PostgreSQL. Aby odtworzyć bazę danych PostgreSQL z pliku kopii zapasowej, należy uruchomić polecenie:

```bash
pg_restore -h {host} -p {port} -U {username} -d {db} {backup_file}
```

Parametry, które wymagają modyfikacji (w sekcji postgresql):
- **host**: adres hosta, na którym znajduje się baza danych PostgreSQL (np. localhost)
- **port**: port, na którym nasłuchuje baza danych PostgreSQL (np. 5432)
- **db**: nazwa bazy danych PostgreSQL, która będzie używana przez aplikację backendową EBPB (np. ebpb)
- **username**: nazwa użytkownika bazy danych PostgreSQL, który będzie używany przez aplikację backendową EBPB (np. postgres),
- **backup_file**: ścieżka do pliku kopii zapasowej bazy danych PostgreSQL (np. ebpb-database/ebpb_backup.dump).


## Instalacja wszystkich komponentów aplikacji EBPB za pomocą Docker Compose

Uruchomienie wszystkich komponentów aplikacji EBPB  przeprowadza się za pomocą mechanizmu Docker Compose, który umożliwia zarządzanie wieloma kontenerami Docker jako jedną aplikacją. Plik konfiguracyjny `docker-compose.yml` dla aplikacji EBPB oraz wszystkie niezbędne pliki pomocnicze znajdują się w osobnym repozytorium GitHub `ebpb-deployment`.

Pierwszym krokiem jest sklonowanie repozytorium `ebpb-deployment` na lokalną maszynę, na której będzie uruchamiana aplikacja EBPB. Aby to zrobić, należy uruchomić polecenie:

```bash
git clone   https://github.com/sbojanowski/ebpb-deployment.git
```

W repozytorium `ebpb-deployment` znajduje się następujące elementy:
- `docker-compose.yaml` - plik konfiguracyjny Docker Compose, który definiuje wszystkie usługi (kontenery) niezbędne do uruchomienia aplikacji EBPB,
- `ebpb-proxy/assets/nginx.conf` - plik konfiguracyjny serwera nginx, który jest używany jako reverse proxy dla aplikacji EBPB, 
- `ebpb-proxy/certs/` - katalog zawierający certyfikat SSL oraz klucz prywatny dla serwera nginx, który jest używany do obsługi ruchu HTTPS dla aplikacji EBPB.
- `ebpb-proxy/certs/ebpb.cert` - certyfikat SSL dla serwera nginx (wygenerowany dla środowiska testowego, należy zastąpić certyfikatem wygenerowanym dla środowiska produkcyjnego),
- `ebpb-proxy/certs/ebpb.key` - klucz prywatny dla serwera nginx (wygenerowany dla środowiska testowego, należy zastąpić kluczem wygenerowanym dla środowiska produkcyjnego).
- `ebpb-proxy/Dockerfile` - plik Dockerfile dla kontenera `ebpb-proxy`, który definiuje obraz Docker dla serwera nginx, który jest używany jako reverse proxy dla aplikacji EBPB.
- `Readme.md` - niniejszy plik instrukcji instalacji aplikacji EBPB.

Przed uruchomieniem wszystkich kontenerów aplikacji EBPB należy zmodyfikować plik `docker-compose.yaml`, aby dostosować go do środowiska, w którym będzie uruchamiana aplikacja EBPB. 

Parametry, które należy ustawić dla usługi `ebpb-backend`:
```yaml
[...]
  environment:
    # KONFIGURACJA: Ustawienia adresu hosta dla połączenia z bazą danych PostgreSQL (host.docker.internal umożliwia dostęp do hosta z kontenera)
    - POSTGRES_HOST=host.docker.internal
    # KONFIGURACJA: Port, na którym nasłuchuje PostgreSQL (domyślnie 5432)
    - POSTGRES_PORT=5432
    # KONFIGURACJA: Nazwa bazy danych dla PostgreSQL
    - POSTGRES_DB=ebpb
    # KONFIGURACJA: Nazwa użytkownika dla PostgreSQL
    - POSTGRES_USER=ebpb
    # KONFIGURACJA: Hasło dla użytkownika PostgreSQL
    - POSTGRES_PASSWORD=3bpb(Postgres!)
[...]
``` 

Parametry, które należy ustawić dla usługi `ebpb-proxy`:
```yaml
[...]
  volumes:
    # KONFIGURACJA: Certyfikaty SSL dla Nginx
    - ./ebpb-proxy/certs/ebpb.cert:/etc/ssl/certs/ebpb.cert
    # KONFIGURACJA: Klucz prywatny dla certyfikatu SSL
    - ./ebpb-proxy/certs/ebpb.key:/etc/ssl/certs/ebpb.key
[...]
``` 

Kolejnym krokiem jest utworzenie prywatnej sieci Docker, która umożliwi komunikację między kontenerami aplikacji EBPB. Aby to zrobić, należy uruchomić polecenie:

```bash
docker network create ebpb-network
```

Aby uruchomić wszystkie kontenery aplikacji EBPB, należy przejść do katalogu, w którym znajduje się plik `docker-compose.yaml` i uruchomić polecenie:

```bash
docker-compose up -d
```

Po prawidłowym uruchomieniu wszystkich kontenerów aplikacji EBPB, aplikacja będzie dostępna pod adresem `https://{host}`, gdzie `{host}` to adres hosta, na którym jest uruchomiona aplikacja EBPB (np. localhost).

## Przygotowanie kontenera Docker aplikacji frontendowej EBPB (ebpb-frontend)

Kod źródłowy aplikacji frontendowej EBPB znajduje się w katalogu `ebpb-frontend`. Aplikacja została stworzona przy użyciu platformy Flutter i jest przeznaczona do uruchomienia w przegladarce internetowej. Warstwa prezentacyjna aplikacji przygotowana jest w taki sposób, aby była kompatybilna z różnymi rozdzielczościami ekranów, w tym z urządzeniami mobilnymi.

Aby poprawnie przygotować aplikację frontendową EBPB należy zainstalować środowisko Fluter SDK w wersji 3.3.10. Instrukcję instalacji można znaleźć na oficjalnej stronie Fluttera: https://flutter.dev/docs/get-started/install.

Weryfikacja poprawności instalacji Fluttera SDK może zostać przeprowadzona za pomocą polecenia:

```bash
flutter --version
```

Polecenie powinno zwrócić zainstalowaną wersję Fluttera SDK, która powinna być zgodna z wymaganą wersją 3.3.10.

```bash
Flutter 3.3.10 • channel stable • https://github.com/flutter/flutter.git
Framework • revision 135454af32 (3 years, 3 months ago) • 2022-12-15 07:36:55 -0800
Engine • revision 3316dd8728
Tools • Dart 2.18.6 • DevTools 2.15.0
```

Następnie należy skompilować aplikację Flutter do postaci statycznych plików HTML, CSS i JavaScript. Aby to zrobić, należy przejść do katalogu `ebpb-frontend` i uruchomić polecenie:

```bash
flutter build web 
    --release 
    --dart-define=API_BASE_URL={API_BASE_URL}
    --dart-define=ASSETS_BASE_URL={ASSETS_BASE_URL}
    --dart-define=DEFAULT_LANGUAGE={DEFAULT_LANGUAGE}
```

W wywołaniu należy zastąpić wartości `{API_BASE_URL}`, `{ASSETS_BASE_URL}` oraz `{DEFAULT_LANGUAGE}` odpowiednimi wartościami konfiguracyjnymi dla aplikacji frontendowej EBPB.

- API_BASE_URL - adres URL, pod którym będzie dostępna aplikacja backendowa EBPB (np. http://localhost:8081)
- ASSETS_BASE_URL - adres URL, pod którym będą dostępne zasoby statyczne aplikacji frontendowej EBPB (np. http://localhost:8082)
- DEFAULT_LANGUAGE - domyślny język aplikacji frontendowej EBPB (np. en)

W kolejnym kroku nalezy przygotować kontener Docker, który będzie serwował skompilowane pliki aplikacji frontendowej EBPB. W tym celu należy uruchomić polecenie:

```bash
docker build . -t sbojanowski/ebpb-frontend
```

Po prawidłowo przeprowadzonym procesie budowania obrazu Docker będzie on dostępny lokalnie pod nazwą `sbojanowski/ebpb-frontend` i zostanie uruchomiony przez mechanizm Docker Compose, który jest opisany w dalszej części instrukcji.


## Przygotowanie kontenera Docker serwera zdjęć dla aplikacji frontendowej EBPB (ebpb-frontend-assets)

Aby przygotować kontener Docker serwera zdjęć dla aplikacji frontendowej EBPB, należy przejść do katalogu `ebpb-frontend-assets` i uruchomić polecenie:

```bash
docker build . -t sbojanowski/ebpb-frontend-assets
```

Po prawidłowo przeprowadzonym procesie budowania obrazu Docker będzie on dostępny lokalnie pod nazwą `sbojanowski/ebpb-frontend-assets` i zostanie uruchomiony przez mechanizm Docker Compose, który jest opisany w dalszej części instrukcji.

## Przygotowanie kontenera Docker aplikacji backendowej EBPB (ebpb-backend)

Kod źródłowy aplikacji backendowej EBPB znajduje się w katalogu `ebpb-backend`. Aplikacja została stworzona przy użyciu języka Python i środowiska programistycznego Flask oraz systemy mapaowania obiektowo-relacyjnego SQLAlchemy. Aplikacja backendowa EBPB jest odpowiedzialna za obsługę logiki biznesowej, zarządzanie danymi oraz udostępnianie interfejsu API dla aplikacji frontendowej EBPB. Aplikacja backendowa EBPB wpółpracuje z bazą danych PostgreSQL.

Pierwszym krokiem w przygotowaniu aplikacji backendowej EBPB jest zainstalowanie środowiska Python w wersji 3.10. Instrukcję instalacji można znaleźć na oficjalnej stronie Pythona: https://www.python.org/downloads/release/python-3100/.

Następnie należy zainstalować wymagane biblioteki Python, które są niezbędne do uruchomienia aplikacji backendowej EBPB. W tym celu należy przejść do katalogu `ebpb-backend` i uruchomić polecenie:

```bash
pip install -r requirements.txt
```

Kolejnym krokiem jest edycja pliku konfuguracyjnego `config.yaml`, który znajduje się w katalogu `ebpb-backend`. Plik ten zawiera ustawienia konfiguracyjne dla aplikacji backendowej EBPB, takie jak dane dostępowe do bazy danych PostgreSQL, ustawienia serwera oraz inne parametry konfiguracyjne.

```yaml
postgresql:
  host: apps.tukan.online
  port: 5432
  db: ebpb_preprod
  username: tukan
  password: Tukan(Postgres!)
reports:
  xls_bison_at_location:
    name: EBPB_report
    template: assets/EBPB_location_report.xlsx
    row_offset: 2
    columns:
      index: 1
      sex: 2
      identifier: 3
      name: 4
      father_identifier: 5
      father_name: 6
      mother_identifier: 7
      mother_name: 8
      birth_day: 9
      birth_month: 10
      birth_year: 11
      death_day: 12
      death_month: 13
      death_year: 14
      in_transfer_location: 15
      in_transfer_date_day: 16
      in_transfer_date_month: 17
      in_transfer_date_year: 18
      out_transfer_location: 19
      out_transfer_date_day: 20
      out_transfer_date_month: 21
      out_transfer_date_year: 22
  xls_bison_query:
    name: EBPB_bison_report
    template: assets/EBPB_bison_report.xlsx
    row_offset: 2
    columns:
      sex: 1
      identifier: 2
      name: 3
      alt_name: 4
      pedigree_line: 5
      birth_year: 6
      status: 7
      father_identifier: 8
      father_name: 9
      father_pedigree_line: 10
      mother_identifier: 11
      mother_name: 12
      mother_pedigree_line: 13
      birth_date: 14
      death_date: 15
      birth_location_country_code: 16
      birth_location_name: 17
  xls_bison_surplus_query:
    name: EBPB_bison_surplus_report
    template: assets/EBPB_bison_surplus_report.xlsx
    row_offset: 2
    columns:
      sex: 1
      identifier: 2
      name: 3
      pedigree_line: 4
      birth_date: 5
      birth_place: 6
      currently_at: 7
      father_identifier: 8
      father_name: 9
      mother_identifier: 10
      mother_name: 11
  xls_bison_ancestors_query:
    name: Ancestors_of
    template: assets/EBPB_bison_ancestors_report.xlsx
    row_offset: 2
    columns:
      sex: 1
      identifier: 2
      name: 3
      pedigree_line: 4
      birth_year: 5
      status: 6
      breeders: 7
      birth_date: 8
      birth_country_code: 9
      birth_location: 10
      generation: 11
      parent_of: 12
```

Parametry, które wymagają modyfikacji (w sekcji postgresql):
- **host**: adres hosta, na którym znajduje się baza danych PostgreSQL (np. localhost)
- **port**: port, na którym nasłuchuje baza danych PostgreSQL (np. 5432)
- **db**: nazwa bazy danych PostgreSQL, która będzie używana przez aplikację backendową EBPB (np. ebpb)
- **username**: nazwa użytkownika bazy danych PostgreSQL, który będzie używany przez aplikację backendową EBPB (np. postgres)
- **password**: hasło użytkownika bazy danych PostgreSQL, który będzie używany przez aplikację backendową EBPB (np. postgres)

Pozostałe parametry pliku konsulguracyjnego nie wymagają modyfikacji, o ile nie zachodzi potrzeba zmiany ustawień raportów generowanych przez aplikację backendową EBPB.

Ostatnim krokiem w przygotowaniu aplikacji backendowej EBPB jest zbudowanie obrazu Docker, który będzie zawierał aplikację backendową EBPB oraz wszystkie jej zależności. Aby to zrobić, należy przejść do katalogu `ebpb-backend` i uruchomić polecenie:

```bash
docker build . -t sbojanowski/ebpb-backend
```