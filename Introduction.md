Zanim zaczniesz korzystać z Simpler'a.

# Directory structure
Struktura katalogów wraz z krótkim wyjaśnieniem.

    simpler
    ├── app                     # Główny katalog framework'a
    │   └── Components          # Główne komponenty
    │   └── src                 # Główne loadery
    │   └── Utils               # Klasy pomocnicze
    ├── config
    ├── db       
    │   └── factories           # Testowe dane
    │   └── fixtures            # Domyślne dane do tabel w db
    │   └── migrations          # Migracje tabel oraz modyfikacje
    │
    ├── project                 # Główny katalog projektu
    │   └── Console
    │   └── Exceptions
    │   └── Http
    │      └── Controllers
    │      └── Middlewares
    │      └── Validators
    │   └── Interfaces
    │   └── Models
    │   └── Services
    │   └── helpers.php         # Własne podręczne funkcje
    │
    ├── public    
    │   └── assets              # Zasoby projektu m.in. style CSS oraz skrypty JS
    │   └── uploads             # Zasoby do pobrania np. pliki pdf
    │       
    ├── resources               # Główne zasoby projektu
    │   └── errors              # Strony błędów
    │   └── lang                # Pliki z tłumaczeniami
    │   └── templates           # Szablony dla wiadomości e-mail oraz Slack
    │   └── views
    │      └── layouts          # Układy widoków
    │      └── pages            # Widoki projektu
    │      └── partials         # Składowe widoków
    │       
    ├── routes                  # Routingi projektu
    ├── storage
    │   └── framework
    │      └── cache
    │      └── stubs
    │   └── logs
    │   └── project
    │      └── users            # Przechowywanie plików użytkowników
    │  
    ├── tests
    │   └── Feature
    │   └── Unit
    │
    ├── vendor

# Installation
Instalacja Simpler'a odbywa się tylko za pomocą sklonowania repozytorium https://github.com/kstaniec96/simpler. Po sklonowaniu repozytorium należy:
1. Skopiować plik `.env.example` jako `.env` i umieścić go w głównym katalogu projektu za pomocą polecenia `cp .env.example .env`
2. Uzupełnić plik konfiguracyjny `.env` i uzupełnić dane do połączenia się z bazą danych.
3. Zainstalować wszystkie potrzebne biblioteki za pomocą polecenia `php composer.phar install` lub `composer install`.
4. Wygenerować klucz projektu za pomocą polecenia `php console project:key`.
5. Zainstalować program do uruchomienia lokalnie serwera Apache bądź Nginx np. [XAMPP](https://www.apachefriends.org/pl/index.html) lub [Valet](https://laravel.com/docs/9.x/valet).

Po poprawnej instalacji powinna pojawić się strona startowa:

![](https://i.imgur.com/uA4atyW.png)

# Getting Started
Katalogi Twojego projektu mogą prezentować się następująco:

    .
    ├── project
    │   └── Console
    │   └── Exceptions
    │   └── Http
    │      └── Controllers
    │      └── Middlewares
    │      └── Validators
    │   └── Interfaces
    │   └── Models
    │   └── Services
    │   └── helpers.php
    │
    ├── public    
    │   └── assets
    │   └── uploads
    │       
    ├── resources
    │   └── lang
    │   └── templates
    │   └── views
    │      └── layouts
    │      └── pages
    │      └── partials
    │
    ├── routes 
    ├── storage
    │   └── project
    │      └── users
    ├── tests
    │   └── Feature
    │   └── Unit