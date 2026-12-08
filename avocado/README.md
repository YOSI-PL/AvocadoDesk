# AvocadoDesk

Klient zdalnej pomocy oparty na RustDesk. Serwer: pomoczdalna.yosi.pl.

- `custom.json` - konfiguracja klienta (nazwa, serwer, klucz, ustawienia)
- `custom.txt` - podpisany custom.json, trafia obok AvocadoDesk.exe
- `logo.png`, `logo_dark.png` - logo w oknie programu
- `License.rtf` - licencja pokazywana w instalatorze MSI

## Zmiana konfiguracji

Klucz prywatny nie jest przechowywany. Przy zmianie custom.json generujemy nowa pare:

    openssl genpkey -algorithm ed25519 -out key.pem
    openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64
    openssl pkeyutl -sign -rawin -inkey key.pem -in custom.json -out custom.sig
    cat custom.sig custom.json | base64 -w0 > custom.txt
    rm key.pem custom.sig

Wynik drugiej komendy wpisujemy jako `KEY` w `src/common.rs` (`read_custom_client`).

## Wydanie

    git tag avocado-1.5.4
    git push origin avocado-1.5.4

Workflow `AvocadoDesk` buduje exe i msi i publikuje je w Releases.
Kazdy push na `avocado` tez buduje, wtedy pliki sa tylko w artefaktach.

## Nowa wersja RustDesk

    git fetch upstream tag 1.5.5
    git rebase --onto 1.5.5 1.5.4 avocado
