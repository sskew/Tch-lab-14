# Zadanie z laboratorium 14
## Technologie chmurowe
## Wykonał Wojciech Cioczek

Aplikacja:
- Uruchamia kolejne wymagane kontenery
- Montuje certyfikaty self-signed do kontenera nginx
- Montuje index.php oraz plik konfiguracyjny nginx.conf do kontenera nginx
- Definiuje dwie sieci `backend` oraz `frontend`
- Otwiera wymagane w zadaniu porty

## Serwer phpMydmin
Dołączony został jedynie do sieci `backend`.
## Dlaczego?
phpMyAdmin nie musi być podłączone do sieci frontend. Dostęp do jego GUI jest realizowany za pomocą definicji wystawionego portu w `docker-compose.yml` (`ports: - "6001:80"`). Docker automatycznie tworzy reguły przekierowujące ruch z portu hosta do kontenera. phpMyAdmin musi mieć jedynie dostęp tylko do tej sieci, w której znajduje się baza danych MySQL z którą się komunikuje - sieci `backend`.

### Wykorzystane komendy
```bash
❯ docker compose up -d
WARN[0000] /home/kszywy/bin/cloud/lab_14/docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion 
[+] up 6/6
 ✔ Network lab_14_backend  Created                                                                    0.1s
 ✔ Network lab_14_frontend Created                                                                    0.1s
 ✔ Container php_cont      Started                                                                    0.9s
 ✔ Container mysql_cont    Started                                                                    0.9s
 ✔ Container pma_cont      Started                                                                    1.1s
 ✔ Container nginx_cont    Started                                                                    1.1s

What's next:
    Filter, search, and stream logs from all your Compose services
    in one place with Docker Desktop's Logs view. docker-desktop://dashboard/logs?appId=lab_14
❯ docker container ls
CONTAINER ID   IMAGE                           COMMAND                  CREATED          STATUS          PORTS                                       NAMES
9180b33202c2   nginx:1.25-alpine               "/docker-entrypoint.…"   13 minutes ago   Up 13 minutes   0.0.0.0:4001->443/tcp, [::]:4001->443/tcp   nginx_cont
6c4039f412b5   phpmyadmin/phpmyadmin:5.2       "/docker-entrypoint.…"   13 minutes ago   Up 13 minutes   0.0.0.0:6001->80/tcp, [::]:6001->80/tcp     pma_cont
071e66a2de5c   php:8.2-fpm                     "docker-php-entrypoi…"   13 minutes ago   Up 13 minutes   9000/tcp                                    php_cont
88a62cea5fd8   mysql:8.0                       "docker-entrypoint.s…"   13 minutes ago   Up 13 minutes   3306/tcp, 33060/tcp                         mysql_cont

```

Dwa screenshoty ukazujące poprawność działania aplikacji znajduję się w katalogu `screenshots`

![](./screenshots/Screenshot_20260603_144537.png)

![](./screenshots/Screenshot_20260603_144317.png)