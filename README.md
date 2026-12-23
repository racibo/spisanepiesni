# Śpiewnik

Publiczny frontend śpiewnika działa jako statyczna strona. Dane utworów są publikowane w `songs.json`.

## Akordownik

Wyszukiwarka i budowniczy akordów gitarowych znajduje się w `akordownik/index.html` i jest dostępny pod ścieżką `/akordownik/`. To niezależny moduł HTML/CSS/JavaScript — nie wymaga serwera Python ani dodatkowych zależności.

## Netlify

Repozytorium można podłączyć bezpośrednio do Netlify:
- Build command: pozostaw puste (brak kompilacji).
- Publish directory: `.` (katalog główny repozytorium).

Konfiguracja znajduje się w `netlify.toml`. Ten plik nie zmienia konfiguracji istniejącego GitHub Pages.
