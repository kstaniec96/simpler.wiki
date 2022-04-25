![](https://i.imgur.com/PwAmfWm.png)

Simpler jest bardzo prostym, elastycznym i lekkim framework'iem PHP wpieranym przez composer'a oraz kilka popularnych bibliotek m.in. PHPUnit oraz SwiftMailer. Framework został zaprojektowany na bazie wzorca projektowego MVC, do obsługi widoków wykorzystywany jest system szablonów Twig. Swoją budową przypomina bardzo popularny Framework Laravel. Simpler jest przystosowany do mało i średnio rozbudowanych projektów, jest przede wszystkim wsparciem dla programisty przy stosowaniu najpotrzebniejszych funkcjonalności, takich jak:
* Routingi,
* Obsługa plików oraz katalogów,
* Sesje oraz pliki Cookie,
* Dostęp do bazy danych,
* Obsługa żądań oraz odpowiedzi,
* Walidacja danych z formularza,
* Obsługa wiersza poleceń,
* i wiele innych

## Wstęp
> W tej sekcji dowiesz się, jak zainstalować, a później jak utworzyć i skonfigurować swój pierwszy projekt.

### Struktura katalogów
Struktura katalogów wraz z krótkim opisem.

    simpler
    ├── app
    │   └── Components
    │   └── src
    │   └── Utils
    ├── config
    ├── db       
    │   └── factories
    │   └── fixtures
    │   └── migrations
    │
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
    │   └── errors
    │   └── lang
    │   └── templates
    │   └── views
    │      └── layouts
    │      └── pages
    │      └── partials
    │       
    ├── routes
    ├── storage
    │   └── framework
    │      └── cache
    │      └── stubs
    │   └── logs
    │   └── project
    │      └── users
    │  
    ├── tests
    │   └── Feature
    │   └── Unit
    │
    ├── vendor

* `Katalog app` - główny katalog framework'a zawiera w sobie wszystkie komponenty oraz loadery do prawidłowego działania projektu. Ponadto zawiera w sobie również klasy pomocnicze.
* `Katalog config` - przechowywane są w nim najważniejsze pliki konfiguracyjne framework'a oraz samego projektu.
* `Katalog db` - przechowywane są w nim wszystkie klasy, które w jakiś sposób operują na bazie danych: `migracje` danych (m.in. tworzenie tabel, modyfikacja kolumn), `fixtury` do uzupełnienia tabel danymi oraz tzw. `faktorki` do tworzenia testowych danych.
* `Katalog project` - główny katalog projektu, w którym powinna zostać umieszczona cała logika aplikacji.
* `Katalog project\Console` - przechowywane są w nim klasy do obsługi poleceń konsolowych.
* `Katalog project\Exceptions` - przechowywane są w nim własne klasy wyjątków.
* `Katalog project\Http` - przechowywane są w nim wszystkie kontrolery, middlewary oraz walidatory danych z formularza.
* `Katalog project\Interfaces` - powinny być w nim przechowywane wszystkie interfejsy zaimplementowane w katalogu `project\Services`.
* `Katalog project\Services` - powinny być w nim przechowywane wszystkie klasy, które zawierają logikę projektu.
* `Plik project\helpers.php` - powinien zawierać wszystkie podręczne funkcje.
* `Katalog public` - przechowywane są w nim wszystkie zasoby projektu (`assets`) m.in. style CSS i skrypty JS oraz zasoby do pobrania (`uploads`) np. plików pdf.
* `Katalog resources` - przechowywane są w nim tłumaczenia treści (`lang`), szablony wiadomości e-mail oraz wyjątków zgłaszanych przez Slack'a (`templates`). Ponadto znajdują się w nim wszystkie widoki (`views`), układy (`layouts`) oraz składowe (`partials`) projektu.
* `Katalog routes` - przechowywane są w nim routingi projektu, `web.php` dla routingów webowych oraz `api.php` dla routingów wykorzystujących API.
* `Katalog storage` - przechowywane są w nim logi oraz cache widoków. Ponadto pliki typu `stub` zawierające szablony klas. Dodatkowo w podkatalogu `users` powinny znajdować się wszystkie pliki wgrane przez użytkowników projektu.
* `Katalog tests` - przechowywane są w nim wszystkie testy funkcjonalności projektu.

***

### Instalacja
Instalacja Simpler'a odbywa się tylko za pomocą sklonowania repozytorium https://github.com/kstaniec96/simpler. Po sklonowaniu repozytorium należy:
1. Skopiować plik `.env.example` jako `.env` i umieścić go w głównym katalogu projektu za pomocą polecenia `cp .env.example .env`
2. Uzupełnić plik konfiguracyjny `.env` i uzupełnić dane do połączenia się z bazą danych.
3. Zainstalować wszystkie potrzebne biblioteki za pomocą polecenia `php composer.phar install` lub `composer install`.
4. Wygenerować klucz projektu za pomocą polecenia `php console project:key`.
5. Zainstalować program do uruchomienia lokalnie serwera Apache bądź Nginx np. [XAMPP](https://www.apachefriends.org/pl/index.html) lub [Valet](https://laravel.com/docs/9.x/valet).
> W przypadku instalacji na serwerze lub XAMPP należy utworzyć bezpośrednie przekierowanie do katalogu `public`.

Po poprawnej instalacji powinna pojawić się strona startowa:

![](https://i.imgur.com/uA4atyW.png)

Gratulacje! Od tego momentu możesz zacząć pracować nad swoim projektem.

***

### Pierwsze kroki
Po poprawnej instalacji Simpler'a możesz teraz utworzyć swój pierwszy projekt, w tym celu musimy najpierw utworzyć kontroler:<br>
`php console controller:create HomeController`

```php
<?php

declare(strict_types=1);

namespace Project\Http\Controllers;

use Simpler\Components\Http\BaseController;
use Simpler\Components\Requests\Request;

class HomeController extends BaseController
{
    public function index(): string
    {
        return $this->render('index');
    }

    public function api(Request $request): string
    {
        return $this->json('Hello world!');
    }
}
```
> W tym przypadku kontroler HomeController zostanie utworzony w `./project/Http/Controllers`. W metodzie `render` nigdy nie podajemy rozszerzenia pliku.

Kolejnym krokiem powinno być utworzenie odpowiedniego widoku, w tym przypadku utworzymy widok o nazwie `index` w `./resorces/views/pages/index.html.twig`, może on wyglądać następująco:

```twig
{% extends 'base.html.twig' %}
{% block title %} Hello world {% endblock %}

{% block main_content %}
    <div class="global-container">
        <span class="material-icons-outlined">waving_hand</span>
        <h1>Hello world</h1>

        <img src="https://i.imgur.com/PwAmfWm.png" alt="Simpler">
    </div>
{% endblock %}
```

> W powyższym widoku został załączony layout o nazwie `base`, który znajduje się w `./resorces/views/layouts/base.html.twig`.

Następnie należy zaimplementować routing do naszego widoku, musimy przejść do katalogu `./routes`, otworzyć plik `web.php` i dodać do niego nowy wpis:

```php
use Project\Http\Controllers;

Route::web([
    'uri' => '/',
    'name' => 'home',
], [HomeController::class, 'index']);
```
> Później w projekcie do naszego routingu możemy się odwołać za pomocą metody `route`.

W przypadku jeżeli chcemy jeszcze utworzyć routing pod API, to musimy postępować, jak wyżej, tylko otworzyć plik `api.php` i dodać do niego nowy wpis:

```php
use Project\Http\Controllers;

Route::api([
    'uri' => '/',
    'name' => 'home',
], [HomeController::class, 'api']);
```

i tyle Twój bardzo prosty projekt jest gotowy, bardziej zaawansowane funkcjonalności znajdziesz w dalszej części dokumentacji.