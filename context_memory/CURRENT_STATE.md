# Aktuális projektállapot

**Frissítve:** 2026-12-05

## Repository és kiadás
- Repository: https://github.com/trifo75/terraform_applied_studybook
- Alapág: `main`
- A `VERSION` fájl szerinti legutóbb kiadott könyvverzió: `1.2.1`.
- A borító és a v1.2.1 verziójelölés javítását tartalmazó PR #3 merged.
- A projektmemória alapját létrehozó PR #4 merged.
- A main ág reading-proof PDF-je: `terraform_applied_v1.2.2_reading-proof.pdf`, 2,627,501 bájt. Ez ellenőrző/olvasási példány, nem teljes körűen validált végleges kiadás; a fájlnév/metaadat v1.2.2-t jelöl, miközben a `VERSION` fájl 1.2.1.

## Kézirat és fejezetek állapota
- A kézirat újradolgozása a `rework.v2` branchen történik; a régi `main` fájlokat a munkafolyamat során nem módosítjuk közvetlenül.
- Elkészült és a felhasználó által jóváhagyott: előszó (`sources/00_eloszo.md`) és az 1–6. fejezet.
- Jóváhagyott fejezetfájlok:
  - `sources/01_bevezetes_iac.md`
  - `sources/02_telepites_kornyezet.md`
  - `sources/03_cli_elso_projekt.md`
  - `sources/04_hcl_szintaxis.md`
  - `sources/05_adattipusok.md`
  - `sources/06_input_variables.md`
- A 6. fejezet címe: Input Variables – bemeneti változók. A végleges, felhasználó által jóváhagyott változat a `rework.v2` branchen található.
- A 6. fejezet legutóbbi javító commitja: `bb900efb6ca10af6da9c1f62e48895720a699ff6`.
- A 6. fejezet 9 gyakorlófeladatot és 9 teljes megoldást tartalmaz. A Terraform CLI-parancsok tényleges futtatása nem történt meg; ezt a fejezetben is jeleztük.
- Következő fejezet: 7. Locals és Outputs. Egyszerre csak egy fejezetet dolgozzunk ki; a következő fejezetet csak a felhasználó kérésére kezdjük el.

## A 6. fejezet átolvasásából rögzített szerkesztési tanulságok
- A magyar szöveg legyen természetes, magyaros mondatszerkezetű; kerüljük a szó szerinti, idegenszerű fordulatokat.
- Ne használjunk erőltetett vagy nem létező magyar szakkifejezéseket. Ha nincs természetes magyar megfelelő, maradjon az angol terminus rövid magyar magyarázattal.
- Egyértelmű technikai működést határozott kijelentő módban írjunk le. Ne használjunk indokolatlan feltételes fordulatokat, például „hibát adhat”, ha a viselkedés egyértelmű: ilyenkor írjuk azt, hogy „hibát ad”.
- Verziófüggő viselkedésnél adjuk meg a pontos minimális verziót, és írjuk le, mi volt a korábbi korlátozás.
- A szakmai pontosság mellett a magyar mondatok gördülékenysége is kötelező szerkesztési szempont.

## Aktuális munkafolyamat
- A felhasználó fejezetenként olvassa át a kéziratot, és az észrevételeit külön üzenetekben küldi.
- Amíg nem jelzi, hogy befejezte az átolvasást, csak rögzítsük az észrevételeket; ne módosítsuk a fájlt.
- A lezárás után a kért javításokat egy menetben végezzük el, majd kérjünk újabb átolvasást.
- A fejezet csak a felhasználó kifejezett jóváhagyásával tekinthető elfogadottnak.
- Egyszerre csak egy új fejezetet készítsünk el, ellenőrizzünk és töltsünk fel.
- A felhasználó ellenőrzi és merge-öli a PR-eket; ne merge-öljünk helyette.

## Következő lépések
1. A 7. fejezetet (`Locals és Outputs`) csak a felhasználó kérésére kezdjük el.
2. A fejezet kidolgozásakor minden feladathoz szükséges elmélet és példa előzze meg a feladatot.
3. Ellenőrizzük a szakmai állításokat a hivatalos HashiCorp dokumentáció alapján, és pontosan jelöljük a verziófüggő működést.
4. A fejezetet a `rework.v2` branchen, egyetlen fájlként készítsük el; utána várjuk meg a felhasználó átolvasását és jóváhagyását.

Ez pillanatfelvétel. Minden új munkamenet elején ellenőrizzük a main ág projektmemóriáját, a nyitott PR-eket és a releváns kéziratfájlokat.
