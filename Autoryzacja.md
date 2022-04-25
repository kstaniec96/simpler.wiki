> W tej sekcji dowiesz się, w jaki sposób możesz autoryzować użytkowników.

### Wstęp
Autoryzacja użytkownika odbywa się za pośrednictwem klasy `Simpler\Components\Auth\Auth`. Autoryzacja użytkownika po API odbywa się za pomocą klasy `Simpler\Components\Auth\AuthToken`.

***

### Logowanie
Logowanie użytkownika odbywa się za pomocą metody `login` klasy `Simpler\Components\Auth\Auth`:
```php
Auth::login(object $user): bool;

// Przykład
$user = User::query()->where('id', 1)->first();
Auth::login($user);
```
> Metoda przyjmuje obiekt pojedynczego użytkownika i zwraca `true` w przypadku pomyślnego utworzenia sesji logowania. Czas trwania sesji logowania jest uzależniony od zmiennej `SESSION_LIFETIME` w pliku `.env`.

***

### Odświeżenie sesji logowania
Czas sesji logowania jest automatycznie odświeżany przy wykonaniu dowolnej akcji na stronie (o ile sesja nie wygasła). Odświeżenie czasu odbywa się za pomocą metody `refresh` klasy `Simpler\Components\Auth\Auth`:
```php
Auth::refresh(): bool;
```
> Metoda zwraca `true` w przypadku pomyślnego odświeżenia sesji logowania.

***

### Dane użytkownika
Do pobrania danych aktualnie zalogowanego użytkownika służy metoda `user` klasy `Simpler\Components\Auth\Auth`:

```php
Auth::user(null|string|array $relations = null): ?Model;
```
> Metoda opcjonalnie przyjmuje nazwę relacji lub tablicę relacji i zwraca klasę `Model` w przypadku utrzymanej sesji logowania oraz, gdy użytkownik istnieje w bazie danych.

***

### ID użytkownika
Do pobrania ID zalogowanego użytkownika służy metoda `id` klasy `Simpler\Components\Auth\Auth`:

```php
Auth::id(): ?string;
```
> Metoda zwraca `string` w przypadku, gdy sesja logowania istnieje.

***

### Zalogowany
Do sprawdzenia, czy użytkownik jest zalogowany służy metoda `check` klasy `Simpler\Components\Auth\Auth`:

```php
Auth::check(): bool;
```
> Metoda zwraca `true` w przypadku, gdy użytkownik jest zalogowany.

### Niezalogowany
Do sprawdzenia, czy użytkownik jest niezalogowany służy metoda `guest` klasy `Simpler\Components\Auth\Auth`:

```php
Auth::guest(): bool;
```
> Metoda zwraca `true` w przypadku, gdy użytkownik nie jest zalogowany.

### Wylogowanie
Do wylogowania aktualnie zalogowanego użytkownika służy metoda `logout` klasy `Simpler\Components\Auth\Auth`:

```php
Auth::logout(): bool;
```
> Metoda zwraca `true` w przypadku, gdy użytkownik został pomyślnie wylogowany.

## Autoryzacja po API
Do autoryzacji użytkownika po API wykorzystywane jest `JWT` oraz `Bearer Token`, do całej obsługi autoryzacji wykorzystywana jest klasa `Simpler\Components\Auth\AuthToken`. Wykorzystywany jest algorytm `HS512`, do popranego działania autoryzacji należy wygenerować sekretny klucz za pomocą polecenia:
```php
php console jwt:secret
```
> Wygenerowany token jest ważny tyle samo co sesja logowania.

### Generowanie tokenu
Do wygenerowania tokenu autoryzacji użytkownika służy metoda `generate` klasy `Simpler\Components\Auth\AuthToken`:

```php
AuthToken::generate(?object $user = null): AuthToken;

// Przykład
$user = User::query()->where('id', 1)->first();
$authToken = AuthToken::generate($user);

$token = $authToken->token(); // Wygenerowany token
$expire = $authToken->expire(); // Czas trwania
```

> Metoda przyjmuje obiekt pojedynczego użytkownika i zwraca obiekt klasy `AuthToken`.

***

### Odświeżenie tokenu
Do odświeżenia wygenerowanego tokenu służy metoda `refresh` klasy `Simpler\Components\Auth\AuthToken`:

```php
AuthToken::refresh(): AuthToken;

// Przykład
$authToken = AuthToken::refresh();

$token = $authToken->token(); // Wygenerowany token
$expire = $authToken->expire(); // Czas trwania
```

> Metoda zwraca obiekt klasy `AuthToken`.

***

### Weryfikacja tokenu
Do weryfikacji przesyłanego `Bearer Token` służy metoda `check` klasy `Simpler\Components\Auth\AuthToken`:

```php
AuthToken::check(): bool;
```
> Metoda zwraca `true` w przypadku, gdy `Bearer Token` został pomyślnie zweryfikowany, w innym przypadku zostanie zwrócony wyjątek.

***

### ID użytkownika - API
Do pobrania ID zalogowanego użytkownika służy metoda `id` klasy `Simpler\Components\Auth\AuthToken`:

```php
AuthToken::id(): ?string;
```
> Metoda zwraca `string` w przypadku, gdy `Bearer Token` został pomyślnie zweryfikowany.

***

### Pobranie tokenu
Do pobrania wygenerowanego `Bearer Token` służy metoda `token` klasy `Simpler\Components\Auth\AuthToken`:

```php
AuthToken::token(): string;
```

***

### Pobranie czasu trwania
Do pobrania czasu trwania wygenerowanego `Bearer Token` służy metoda `expire` klasy `Simpler\Components\Auth\AuthToken`:

```php
AuthToken::expire(): int;
```

> Metoda zwraca czas trwania w postaci `timestamp`.