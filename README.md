# Projekt 1 – Task manager a testovací případy

Projekt z kurzu **Testing Akademie ENGETO**. V Pythonu jsem naprogramovala jednoduchou konzolovou aplikaci pro správu úkolů a navrhla k ní manuální testovací případy.

## Co aplikace umí

Program běží v terminálu a nabízí hlavní menu:

1. Přidat nový úkol (název a popis; prázdné hodnoty program nepřijme)
2. Zobrazit všechny úkoly
3. Odstranit úkol podle čísla
4. Ukončit program

## Testovací případy

V souboru [`test_cases.md`](test_cases.md) je **16 testovacích případů**. Každý obsahuje popis, vstupní podmínky, kroky testu, očekávaný a skutečný výsledek a stav.

| Oblast | Testovací případy | Co ověřují |
| --- | --- | --- |
| Hlavní menu | TC01–TC05 | volby 1–4 a reakci na neplatnou volbu |
| Přidání úkolu | TC06–TC09 | první a další úkol, prázdný název, prázdný popis |
| Zobrazení úkolů | TC10–TC12 | prázdný seznam, jeden úkol, více úkolů |
| Odstranění úkolu | TC13–TC16 | odstranění jednoho a posledního úkolu, neexistující číslo, prázdný seznam |

**Výsledek: všech 16 testů prošlo.**

Testy pokrývají pozitivní i negativní scénáře, tedy i situace, se kterými běžný uživatel nepočítá.

## Spuštění

```
python task_manager.py
```

Na Windows případně: `py task_manager.py`

## Soubory

- `task_manager.py` – zdrojový kód aplikace
- `test_cases.md` – testovací případy

Autor: Bc. Kateřina Jančářová
