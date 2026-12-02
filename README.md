# SaMASZ parts import

Strona informacyjna aplikacji Allegro REST API **SaMASZ parts import**.
Information page of the Allegro REST API application **SaMASZ parts import**.

User-Agent: `SaMASZ-parts-import/<wersja> (+https://github.com/nazaro00/samasz-parts-import)`

## PL

**Czym jest.** Aplikacja konsolowa sprzedawcy **SaMASZ-Part-Shop** na Allegro. Wystawia i aktualizuje oferty części zamiennych do maszyn rolniczych SaMASZ na własnym koncie tego sprzedawcy. Jest zarejestrowana jako aplikacja „na cele mojego konta” i nie obsługuje żadnych innych kont.

**Co robi przez API:**
- tworzy oferty części w kategorii „Części do maszyn rolniczych”: tytuł, opis, zdjęcia, parametry, cena, liczba sztuk, dane GPSR;
- aktualizuje ceny i stany magazynowe wystawionych ofert po zmianie katalogu części;
- odczytuje ustawienia sprzedaży konta (cennik dostawy, warunki zwrotów, reklamacji i gwarancji), żeby przypisać je do ofert;
- odczytuje podstawowe dane konta, żeby potwierdzić, na którym koncie działa.

**Czego nie robi:** nie obsługuje zamówień, płatności, wiadomości ani ocen; nie pobiera danych kupujących ani ofert innych sprzedawców.

**Uprawnienia:** `allegro:api:sale:offers:read`, `allegro:api:sale:offers:write`, `allegro:api:sale:settings:read`, `allegro:api:profile:read`.

**Autoryzacja:** OAuth, Device flow (`device_code`).

**Kiedy działa:** uruchamiana ręcznie przez sprzedawcę po aktualizacji katalogu części. Nie działa w tle.

**Kontakt:** zgłoszenie (Issue) w tym repozytorium: <https://github.com/nazaro00/samasz-parts-import/issues>.

Kod źródłowy znajduje się w prywatnym repozytorium sprzedawcy.

## EN

**What it is.** A console application of the Allegro seller **SaMASZ-Part-Shop**. It lists and updates offers for SaMASZ agricultural-machinery spare parts on that seller's own account. It is registered for the account's own use and serves no other account.

**What it does through the API:**
- creates part offers in the category "Części do maszyn rolniczych": title, description, images, parameters, price, quantity, GPSR data;
- updates prices and stock of listed offers after the parts catalogue changes;
- reads the account's sale settings (delivery price list; return, complaint and warranty terms) to attach them to offers;
- reads basic account data to confirm which account it is acting on.

**What it does not do:** it does not handle orders, payments, messages or ratings, and it does not read buyers' data or other sellers' offers.

**Permissions:** `allegro:api:sale:offers:read`, `allegro:api:sale:offers:write`, `allegro:api:sale:settings:read`, `allegro:api:profile:read`.

**Authorisation:** OAuth, Device flow (`device_code`).

**When it runs:** started by hand by the seller after the parts catalogue is updated. It does not run in the background.

**Contact:** open an issue in this repository: <https://github.com/nazaro00/samasz-parts-import/issues>.

The source code is kept in the seller's private repository.
