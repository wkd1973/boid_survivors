# Boid Survivors

Topdownowy **survivor / bullet-heaven** w Unity 2D. Rój przeciwników sterowany **boidami** (flocking), rozgrywka oparta na niszczeniu spawnerów, mechanika **bez śmierci** (odwrót zamiast game over) i dwuwarstwowa progresja EXP. Kod jest neutralny tematycznie — skórka (grafika + teksty) jest wymienna.

---

## Kluczowe cechy

- **Rój na boidach** — ruch przeciwników oparty na regułach flockingu (separation / alignment / cohesion + seek gracza) zamiast NavMesh; sąsiedztwo liczone przez spatial grid.
- **Cel = spawnery, nie licznik zabójstw** — poziom kończysz, niszcząc wszystkie centra spawnu przeciwników. Koszenie roju to środek, nie cel.
- **Mechanika bez śmierci** — gdy HP spada do zera, włącza się tryb odpoczynku (aura + kompas do bazy) i odwrót, zamiast ekranu porażki.
- **Odwrót i ekonomia** — przymusowy odwrót przy „masie krytycznej" planszy oraz dobrowolny przycisk RESET; zdobycz z próby vs trwały EXP jako dwie warstwy progresji.
- **Progresja skokowa** — co 3 poziomy +1 spawner; w obrębie progu trudność rośnie jakościowo, nie liczbą.
- **Skórka wymienna** — logika nie zna motywu; grafika i stringi decydują o skinie, więc reskin to praca na assetach, nie refactor.

---

## Stos technologiczny

- **Silnik:** Unity 2D (URP 2D)
- **Język:** C#
- **Perspektywa:** top-down, kamera ortograficzna, wyłącznie sprite'y
- **Cel buildu:** WebGL (itch.io) + Windows Standalone

---

## Architektura (skrót)

Rdzeń mechaniczny jest oddzielony od warstwy prezentacji:

- `_Core/` — logika neutralna tematycznie (Player, Enemy, Spawner, Weapons, Progression, Retreat, BoidSystem)
- `_Presentation/` — skórki, UI, VFX (np. zestaw grafik jako osobny skin)
- `_Data/` — konfiguracja przez ScriptableObjects (WeaponData, EnemyData, SpawnerData, LevelData)
- `_Localization/` — teksty przez klucze (PL / EN)

Pełna specyfikacja projektu znajduje się w dokumencie designowym.

---

## Status

🚧 We wczesnej implementacji (MVP). Roadmapa prowadzona kamieniami milowymi M1–M9 (od szkieletu ruchu po build WebGL).

---

## Licencja

- **Kod:** MIT — patrz [`LICENSE`](LICENSE).
- **Grafika i assety:** wszelkie prawa zastrzeżone (nie objęte licencją kodu).

> Uwaga: część grafik motywu może pochodzić z materiałów zewnętrznych i podlega odrębnym prawom — nie są one udostępniane na licencji tego repozytorium.
