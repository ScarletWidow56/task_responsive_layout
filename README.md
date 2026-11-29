# task_responsive_layout
Recruitment task: responsive page in pure HTML and CSS

## Technologie
- HTML5
- CSS3

## Założenia
- Trzy warianty układu strony:
  - Mobile: poniżej 583px
  - Tablet: 583px–900px
  - Desktop: powyżej 900px
- Brak wykorzystania frameworków CSS.
- Brak zewnętrznych plików graficznych i wektorowych.
- Wszystkie elementy graficzne tworzone za pomocą CSS.
- Dopasowanie widoku do dostępnej przestrzeni ekranu.
- Brak przewijania strony.

## Rozwiązanie
- Układ oparty na CSS Grid. Zmiana widoku polega głównie na podmianie `grid-template-areas` w media queries.
- Romby, kreski, koło i panel mają stałe rozmiary w pikselach, zmienia się tylko ich położenie.
- Przy bardzo niskich oknach cała zawartość jest zmniejszana (`zoom`), żeby widok mieścił się na ekranie.
- Animacje CSS: pulsowanie koła oraz migające kreski (niebieski i żółty). Są wyłączane dla użytkowników z ustawieniem `prefers-reduced-motion`.

## Jak otworzyć
1. Sklonuj repozytorium lub pobierz je jako ZIP.
2. Otwórz plik `index.html` w przeglądarce albo uruchom projekt przez rozszerzenie Live Server w Visual Studio Code (prawy przycisk na `index.html` → Open with Live Server).

## Struktura
- `index.html` – struktura strony
- `style.css` – style, układ i animacje
- `plan.txt` – plan remontu pokoju (część II zadania)
