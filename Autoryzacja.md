> W tej sekcji dowiesz się, w jaki sposób możesz autoryzować użytkowników.

### Wstęp
Autoryzacja użytkownika odbywa się za pośrednictwem klasy `Simpler\Components\Auth`. Autoryzacja użytkownika po API odbywa się za pomocą klasy `Simpler\Components\Security\AuthToken`.

***

### Logowanie
Logowanie użytkownika odbywa się za pomocą metody `login` klasy `Simpler\Components\Auth`:
```php
Auth::login(object $user): bool;

// Przykład
$user = User::query()->where('id', 1)->first();
Auth::login($user);
```
> Metoda przyjmuje obiekt pojedynczego użytkownika i zwraca `true` w przypadku pomyślnego utworzenia sesji logowania. Czas trwania sesji logowania jest uzależniony od zmiennej `SESSION_LIFETIME` w pliku `.env`.

***

### Odświeżenie sesji logowania
Czas sesji logowania jest automatycznie odświeżany przy wykonaniu dowolnej akcji na stronie (o ile sesja nie wygasła). Odświeżenie czasu odbywa się za pomocą metody `refresh` klasy `Simpler\Components\Auth`:
```php
Auth::refresh(): bool;
```
> Metoda zwraca `true` w przypadku pomyślnego odświeżenia sesji logowania.

***

### Dane zalogowanego użytkownika
Do pobrania danych aktualnie zalogowanego użytkownika służy metoda `user` klasy `Simpler\Components\Auth`:

```php
Auth::user(null|string|array $relations = null): ?Model;
```
> Metoda opcjonalnie przyjmuje nazwę relacji lub tablicę relacji i zwraca klasę `Model` w przypadku utrzymanej sesji logowania oraz, gdy użytkownik istnieje w bazie danych.

***

### ID zalogowanego użytkownika
Do pobrania ID zalogowanego użytkownika służy metoda `id` klasy `Simpler\Components\Auth`:

```php
Auth::id(): ?string;
```
> Metoda zwraca `string` w przypadku, gdy sesja logowania istnieje.

***

### Użytkownik zalogowany
Do sprawdzenia, czy użytkownik jest zalogowany służy metoda `check` klasy `Simpler\Components\Auth`:

```php
Auth::check(): bool;
```
> Metoda zwraca `true` w przypadku, gdy użytkownik jest zalogowany.

### Użytkownik niezalogowany
Do sprawdzenia, czy użytkownik jest niezalogowany służy metoda `guest` klasy `Simpler\Components\Auth`:

```php
Auth::guest(): bool;
```
> Metoda zwraca `true` w przypadku, gdy użytkownik nie jest zalogowany.

### Wylogowanie
Do wylogowania aktualnie zalogowanego użytkownika służy metoda `logout` klasy `Simpler\Components\Auth`:

```php
Auth::logout(): bool;
```
> Metoda zwraca `true` w przypadku, gdy użytkownik został pomyślnie wylogowany.

### Autoryzacja po API
Do autoryzacji użytkownika po API wykorzystywane jest `JWT`, do całej obsługi autoryzacji wykorzystywana jest klasa `Simpler\Components\Security\AuthToken`.