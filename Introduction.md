Zanim zaczniesz korzystać z Simpler'a.

# Struktura katalogu
Struktura katalogu wraz z krótkim wyjaśnieniem.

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