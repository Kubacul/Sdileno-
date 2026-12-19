# Mediální centrum pro tablet

Z tabletu s Windows 8.1 / 10 udělá mediální centrum s velkými dlaždicemi.

- **Nejnovější verze:** [Tatka-tablet.zip](Tatka-tablet.zip) – přímý odkaz: https://github.com/Kubacul/Sdileno-/raw/main/medialni-centrum/Tatka-tablet.zip
- **Všechny verze:** složka [verze](verze/)
- **Co je nového:** [CHANGELOG.md](CHANGELOG.md)
- **Diagnostika tabletu (samostatně):** [Diagnostika-tabletu.zip](diagnostika/Diagnostika-tabletu.zip) – přímý odkaz: https://github.com/Kubacul/Sdileno-/raw/main/medialni-centrum/diagnostika/Diagnostika-tabletu.zip

Instalace: rozbalit, přečíst `NAVOD.txt`, spustit `1-NASTAVIT-TABLET.cmd`.
Ovládání: nápověda přímo v mediálním centru (tlačítko ?), text je v `launcher/napoveda.txt`.
Aktualizace: v mediálním centru Nastavení → Vyhledat aktualizace (čte `verze.json`).

## Jak vydat novou verzi

1. Zvýšit číslo v `launcher/verze.txt` v balíčku a přidat změny do `CHANGELOG.txt`.
2. Nahrát ZIP jako `verze/Tatka-tablet-X.Y.Z.zip` a zkopírovat ho i jako `Tatka-tablet.zip`.
3. Upravit `verze.json` – `verze`, `datum`, `soubor` a nový záznam na začátek `historie`.
