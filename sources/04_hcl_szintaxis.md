# 4. HCL szintaxis és nyelvi elemek

## A fejezet célja

A Terraform konfigurációs nyelve a HashiCorp Configuration Language (HCL) szintaxisára épül. Ebben a fejezetben azokat az alapvető szerkezeti és nyelvi elemeket vesszük át, amelyekre a későbbi fejezetek épülnek.

A fejezet végére képes leszel:
- megkülönböztetni a blokkokat, címkéket és argumentumokat;
- felismerni az azonosítók és konfigurációs fájlok szabályait;
- helyesen használni a kommenteket és a formázást;
- megkülönböztetni a literálokat és a kifejezéseket;
- egyszerű és többsoros stringeket írni;
- értelmezni az interpolációt és a template directive-eket;
- felismerni és kijavítani a gyakori szintaktikai hibákat.

**Előfeltétel:** az 1–3. fejezet Terraform-alapfogalmai, a CLI alapvető használata és egy egyszerű Terraform-projekt felépítése. A példákhoz nem kell felhőfiók vagy cloud credential.

## 4.1. Mi a HCL?

A **HCL** a HashiCorp Configuration Language rövidítése. A HashiCorp több terméke használja konfigurációk leírására. A Terraform konfigurációs nyelve a HCL szintaxisára épül, de a Terraform saját fogalmakat és jelentést is hozzáad.

Két réteget érdemes elkülöníteni:

- **HCL-szintaxis:** meghatározza, hogyan írunk le blokkokat, argumentumokat, címkéket, literálokat és kifejezéseket.
- **Terraform-specifikus jelentés:** meghatározza, hogy egy adott blokk vagy hivatkozás mit jelent a Terraformban. Ilyen például a resource, provider, variable, locals és output.

A HCL önmagában nem tudja, hogy egy resource blokk milyen felhőerőforrást hozzon létre. A Terraform értelmezi a blokkot, a provider pedig meghatározza az adott resource típushoz tartozó argumentumokat és műveleteket.

A Terraform nyelve deklaratív: a kívánt állapotot és a konfigurációs kapcsolatokat írod le, nem pedig az infrastruktúra létrehozásának minden egyes lépését. A konfigurációs fájlok vagy blokkok szöveges sorrendje általában nem határozza meg a végrehajtás sorrendjét.

## 4.2. Konfigurációs fájlok és modulok

A Terraform natív konfigurációs fájljainak kiterjesztése **.tf**. A JSON-alapú alternatív szintaxis kiterjesztése **.tf.json**.

| Kiterjesztés | Szerep |
|---|---|
| .tf | Terraform-konfiguráció natív HCL-szintaxissal |
| .tf.json | Terraform-konfiguráció JSON-szintaxissal |
| .tfvars | Bemeneti változók értékei |
| .tfvars.json | Bemeneti változók értékei JSON formában |
| .tftest.hcl | Terraform tesztkonfiguráció |

A fájlkiterjesztés jelzi, hogy a Terraform milyen célra olvassa be a fájlt. Egy .tfvars fájlban például változóértékeket adsz meg, nem új resource blokkokat deklarálsz.

A Terraform egy könyvtárat tekint modulnak. A modulhoz csak az adott könyvtárban közvetlenül található .tf fájlok tartoznak. Az alkönyvtárak tartalmát a Terraform nem olvassa be a szülőmodul részeként; egy alkönyvtárban lévő konfiguráció külön modult alkot. A modul közvetlen .tf fájljait a Terraform együtt, egyetlen konfigurációként dolgozza fel, ezért a fájlok neve és sorrendje nem határozza meg a végrehajtás sorrendjét.

A konfigurációs fájlokat UTF-8 kódolással készítsd. Az LF sortörés az ajánlott, de a Terraform a Windows-féle CRLF sortörést is elfogadja.

## 4.3. A két alapvető építőelem: argumentum és blokk

### 4.3.1. Argumentum

Az argumentum egy nevet rendel egy értékhez. Általános alakja:

~~~hcl
argumentum_neve = kifejezés
~~~

Példa:

~~~hcl
content  = "Hello, Terraform!"
filename = "greeting.txt"
~~~

Az egyenlőségjel bal oldalán az argumentum neve, jobb oldalán egy kifejezés áll. Az, hogy egy adott blokkban milyen argumentumok használhatók, a blokk típusától függ. A provider resource sémája meghatározza, hogy az adott resource milyen argumentumokat fogad el, milyen típusban és melyek kötelezők.

Az **argumentum** a resource konfigurációjának bemenete: ezt te adod meg, például a fájl nevét vagy tartalmát. Az **attribútum** ezzel szemben a resource-hoz tartozó érték, amelyet a Terraform vagy a provider tesz elérhetővé. Ilyen attribútumra más konfigurációs kifejezésekben hivatkozhatsz.

~~~hcl
resource "local_file" "note" {
  filename = "note.txt"
  content  = "Első sor."
}

output "file_id" {
  value = local_file.note.id
}
~~~

A `filename` és a `content` a `local_file` resource konfigurációjában megadott argumentumok: ezekkel adod meg, milyen fájl jöjjön létre és mi legyen a tartalma. A `local_file.note.id` ezzel szemben a resource által szolgáltatott `id` attribútumra hivatkozik.

### 4.3.2. Blokk

A blokk egy összetartozó konfigurációs egység. A blokk típusa után nulla vagy több címke következhet, majd kapcsos zárójelek között található a blokk törzse.

~~~hcl
blokk_típusa "első címke" "második címke" {
  argumentum = kifejezés

  beágyazott_blokk {
    másik_argumentum = kifejezés
  }
}
~~~

Ez szemléltető sablon, nem önmagában futtatható konfiguráció. A tényleges blokktípus határozza meg, hány címke szükséges, és milyen argumentumok vagy beágyazott blokkok engedélyezettek.

Gyakori Terraform-blokktípusok:
- **terraform:** a Terraform működésére vonatkozó követelményeket és beállításokat tartalmazza;
- **provider:** egy provider konfigurációját írja le;
- **resource:** kezelt erőforrást deklarál;
- **data:** külső objektum vagy adat lekérdezését deklarálja;
- **variable:** bemeneti változót definiál;
- **locals:** a modulon belül újrahasznosítható értékeket nevez el;
- **output:** a modul kimeneti értékeit teszi elérhetővé;
- **module:** másik modul használatát deklarálja.

Ezek Terraform-specifikus blokknevek. A HCL adja a blokk szintaxisát, a Terraform pedig a jelentését.

### 4.3.3. Címkék

A címke a blokk típusa után, idézőjelek között álló szöveg. A címkék száma és jelentése blokktípusonként eltérő.

~~~hcl
resource "local_file" "welcome" {
  filename = "welcome.txt"
  content  = "Üdv a Terraformban!"
}
~~~

Ebben a példában:
- a resource a blokk típusa;
- a local_file az első címke, amely a resource típusát azonosítja;
- a welcome a második címke, amely a resource konfiguráción belüli helyi neve.

A resource címe: **local_file.welcome**.

A locals blokk nem használ címkét, míg a variable és az output blokk egy-egy címkét használ.

### 4.3.4. Beágyazott blokkok

Egy blokk törzsében további blokkok is állhatnak. Ezeket beágyazott blokkoknak nevezzük.

~~~hcl
# Szemléltető példa: a pontos blokk- és argumentumnevek
# az adott resource típusától függenek.
resource "example_service" "app" {
  name = "demo"

  settings {
    enabled = true
    mode    = "standard"
  }
}
~~~

A settings itt beágyazott blokk. Nem ugyanaz, mint egy settings = {...} alakú argumentum: a blokk és az objektumértéket kapó argumentum két különböző HCL-szerkezet. Hogy az adott resource melyiket várja, azt a provider dokumentációja határozza meg.

## 4.4. Azonosítók és elnevezési szabályok

Azonosító (identifier) az a név, amellyel argumentumot, blokkot vagy Terraform-objektumot jelölünk.

A HCL azonosítók betűket, számjegyeket, aláhúzásjelet (_) és kötőjelet (-) tartalmazhatnak. Az első karakter nem lehet számjegy.

| Azonosító | Érvényes? | Magyarázat |
|---|---|---|
| environment | Igen | Betűvel kezdődik |
| app_name | Igen | Aláhúzásjelet tartalmaz |
| app-name | Igen | Kötőjelet tartalmaz |
| region2 | Igen | Számjegy nem az első karakter |
| 2region | Nem | Számjeggyel kezdődik |
| app name | Nem | Szóköz nem használható |
| app.name | Nem | A pont nem része az azonosítónak |

Az érvényes szintaxis nem feltétlenül jelent jó elnevezést. Terraform-konfigurációban általában az aláhúzásjelet használjuk több szóból álló helyi nevekben, például app_name vagy instance_type. A pont a hivatkozásokban szerepel, nem az azonosító része: a var.region kifejezésben a var névtérre, a region pedig az azon belüli névre utal.

A blokkok címkéi idézőjelek közé tett szövegek. A címke ezért tartalmazhat olyan karaktereket is, amelyek azonosítóként nem lennének megengedettek, de a Terraform adott blokktípusának saját szabályai ettől még érvényesek.

## 4.5. Kommentek

A komment olyan szöveg, amelyet a Terraform nem konfigurációs utasításként értelmez. A kommentekkel a kód célját, egy döntés okát vagy egy nem nyilvánvaló megoldást magyarázhatod el.

A HCL három kommentformát támogat:

~~~hcl
# Egysoros komment – ez az ajánlott, idiomatikus forma.

// Szintén egysoros komment, de a # forma előnyösebb.

/*
  Többsoros komment.
  Több soron át is folytatódhat.
*/
~~~

A HashiCorp stílusajánlása szerint a # formát használd egységesen. A // és a /* ... */ szintaxis támogatott, de nem ez az ajánlott alapértelmezett stílus.

Jó komment:

~~~hcl
# A tesztkörnyezetben kisebb példányszámot használunk a költségek csökkentésére.
locals {
  instance_count = 1
}
~~~

Kevésbé hasznos komment:

~~~hcl
# Beállítja az instance_count értékét 1-re.
locals {
  instance_count = 1
}
~~~

A második komment csak megismétli azt, amit a kód már egyértelműen mutat. A komment elsősorban a **miértet** magyarázza, nem a kód minden sorát fordítja le szövegre.

## 4.6. Literálok és kifejezések

A jobb oldali értékadásban egy **kifejezés** (expression) szerepel. A legegyszerűbb kifejezések a literálok: olyan értékek, amelyeket közvetlenül leírsz a konfigurációban.

~~~hcl
name        = "web-server"
instance_no = 3
enabled     = true
description = null
~~~

- A "web-server" string literál.
- A 3 number literál.
- A true bool literál.
- A null az érték hiányát vagy elhagyását jelölő speciális érték.

A részletes adattípusokat, listákat, mapeket, tuple-öket, objecteket és a típuskonverziót az 5. fejezet tárgyalja. Itt most az a fontos, hogy a kifejezés nem feltétlenül egyszerű, idézőjelek közé tett szöveg.

Összetettebb kifejezések például:

~~~hcl
# Hivatkozás egy bemeneti változóra
region = var.region

# Függvényhívás
normalized_name = lower("Demo-App")

# Számítás
total_size = 2 + 3

# Feltételes kifejezés
enabled_count = var.enabled ? 1 : 0
~~~

A kifejezések részletes elemeit – hivatkozások, operátorok, függvények, feltételek és ciklusok – a későbbi fejezetek külön-külön tárgyalják. Ebben a fejezetben elég felismerned, hogy az argumentum jobb oldalán lehet literál vagy értéket előállító kifejezés is.

### 4.6.1. Kifejezés vagy szó szerinti szöveg?

Gyakori hiba, hogy a kifejezést idézőjelek közé teszik, és ezzel szöveggé alakítják.

~~~hcl
# Kifejezésként értelmeződik:
count = 1 + 2

# Szó szerinti string:
count = "1 + 2"
~~~

A két sor nem ugyanazt jelenti. Az első egy számot állít elő. A második egy szöveget ad meg. Egy adott argumentum elvárt típusa határozza meg, hogy a szöveges érték elfogadható-e; ne támaszkodj automatikus típuskonverzióra, ha valójában kifejezést akarsz megadni.

## 4.7. Stringek és idézőjeles szövegek

A string szöveges érték. A Terraformban az egyszerű string literált dupla idézőjelek közé írjuk.

~~~hcl
application_name = "web"
message          = "Terraform konfiguráció"
optional_note    = ""
~~~

A stringek speciális karaktereket és escape-szekvenciákat is tartalmazhatnak:

| Szekvencia | Jelentés |
|---|---|
| `\n` | Új sor |
| `\r` | Kocsi vissza |
| `\t` | Tabulátor |
| `\"` | Dupla idézőjel a stringen belül |
| `\\` | Egyetlen literális backslash |
| `\uNNNN` | Unicode-karakter négy hexadecimális számjeggyel |
| `\UNNNNNNNN` | Unicode-karakter nyolc hexadecimális számjeggyel |

Példa:

~~~hcl
message = "Első sor\nMásodik sor"
quote   = "Azt mondta: \"rendben.\""
path    = "C:\\terraform\\project"
~~~

A message értéke két soros szöveget tartalmaz, a quote stringben idézőjelek jelennek meg, a path pedig literális backslash karaktereket tartalmaz.

**Fontos:** a backslash (\) és a perjel (/) nem ugyanaz. A HCL string escape-szekvenciái a backslash karakterrel kezdődnek. Ne escape-eld automatikusan az összes írásjelet; csak a dokumentált szekvenciákat használd.

## 4.8. Többsoros stringek: heredoc

Ha hosszabb, több sorból álló szöveget szeretnél megadni, használhatsz heredoc szintaxist. A heredoc egy nyitó jelölőből, egy tetszőlegesen választott lezáró azonosítóból, a szövegtörzsből és a lezáró sorból áll.

~~~hcl
message = <<EOT
Ez az első sor.
Ez a második sor.
EOT
~~~

A << után megadott EOT a lezáró azonosító. A szöveg addig tart, amíg a lezáró azonosító önálló sorban meg nem jelenik. A lezáró szó tetszőlegesen választható, de bevett konvenció az EOT, az EOF vagy más, nagybetűs, jól felismerhető név.

### 4.8.1. Behúzott heredoc: <<-

A <<- forma lehetővé teszi, hogy a heredoc tartalmát a környező HCL-kódhoz igazítva, behúzással írd meg.

~~~hcl
message = <<-EOT
  Első sor.
    Behúzott második sor.
  Harmadik sor.
  EOT
~~~

A Terraform megkeresi a heredoc tartalmának sorai közül a legkisebb kezdő behúzást, majd ezt a közös behúzást eltávolítja a sorok elejéről. A belső, többletbehúzás megmarad.

### 4.8.2. Heredoc és escape-szekvenciák

A heredoc szövegtörzsében a backslash karaktert a Terraform szó szerint kezeli; a dupla idézőjeles stringek escape-szekvenciái nem ugyanúgy működnek benne. A heredoc ugyanakkor támogatja az interpolációt és a template directive-eket.

JSON vagy YAML szöveg kézi összefűzésére ne használj heredocot, ha az adatot Terraform-értékekből kell előállítani. Ilyen célra a későbbi fejezetekben tárgyalt jsonencode vagy yamlencode függvény a biztonságosabb megoldás, mert a Terraform állítja elő a megfelelő formátumot.

## 4.9. Stringinterpoláció és template directive-ek

A stringeken belül a Terraform kifejezéseket is ki tud értékelni. Ezt **interpolációnak** nevezzük. A jelölés a dollárjelből, egy nyitó kapcsos zárójelből, a kifejezésből és a záró kapcsos zárójelből áll.

~~~hcl
locals {
  environment = "test"
  message     = "A célkörnyezet: ${local.environment}"
}
~~~

A ${...} közötti rész kifejezésként értékelődik ki, az eredmény pedig szövegként kerül a stringbe. A példában a message értéke: A célkörnyezet: test.

Ha az argumentum teljes értéke egy kifejezés, általában nincs szükség idézőjelekre és interpolációra:

~~~hcl
# Egyszerű hivatkozás – ez az ajánlott forma:
name = local.environment

# Stringbe ágyazott interpoláció:
message = "Környezet: ${local.environment}"
~~~

### 4.9.1. Literális interpolációs jelölés

Előfordulhat, hogy a stringben szó szerint szeretnéd megjeleníteni az interpolációs jelölést. Ehhez a dollárjelet meg kell duplázni: a speciális kezdőszekvencia literális interpolációs jelölést eredményez. A template directive kezdőjelének literális megjelenítéséhez a %%{ alak használható.

~~~hcl
locals {
  template_hint = "A változó jelölése: $${name}"
}
~~~

Az eredmény szövege a változójelölést tartalmazza, de a Terraform nem próbálja kiértékelni a name nevet.

### 4.9.2. Feltételes template directive

A %{ kezdetű template directive-ekkel egy string tartalmát feltétel alapján alakíthatod.

~~~hcl
locals {
  environment = "prod"

  label = <<-EOT
  Környezet: %{ if local.environment == "prod" }éles%{ else }nem éles%{ endif }
  EOT
}
~~~

A directive szerkezete:
- %{ if feltétel }: elindítja a feltételes részt;
- %{ else }: megadja az alternatív ágat;
- %{ endif }: lezárja a feltételt.

A feltételes logikát és az operátorokat a 9. fejezet tárgyalja részletesen. Itt azt jegyezd meg, hogy a template directive egy string tartalmát alakítja.

### 4.9.3. Iterációs template directive

A string template egy gyűjtemény elemein is végig tud haladni.

~~~hcl
locals {
  servers = ["app-01", "app-02"]

  inventory = <<-EOT
  %{ for server in local.servers }
  ${server}
  %{ endfor }
  EOT
}
~~~

A %{ for ... } és a %{ endfor } közötti tartalom minden elemre kiértékelődik. A template directive nem ugyanaz, mint a HCL for kifejezése: az előbbi stringet állít elő, az utóbbi gyűjteményt hoz létre. A ciklusok részletes tárgyalása a 10. fejezetben következik.

### 4.9.4. Whitespace kezelése template-ekben

A template directive-ek körül lévő sortörések és szóközök néha nem kívánt üres sorokat eredményezhetnek. A ~ jelölővel szabályozható, hogy a directive előtti vagy utáni whitespace-ből mennyit kell elhagyni.

~~~hcl
locals {
  servers = ["app-01", "app-02"]

  inventory = <<-EOT
  %{ for server in local.servers ~}
  ${server}
  %{ endfor ~}
  EOT
}
~~~

A ~ jelölő a directive nyitó vagy záró részéhez kapcsolódik. Használatakor figyelj arra, hogy a szomszédos sortörések is eltűnhetnek, ezért a kimenetet ellenőrizd. A template-eknél a heredoc általában áttekinthetőbb, mint a hosszú, egyetlen sorba írt string.

## 4.10. A HCL formázása

A HCL többféle szóköz- és sortördelési elrendezést elfogad, de a konzisztens stílus megkönnyíti a konfiguráció olvasását és karbantartását.

~~~bash
terraform fmt
terraform fmt -check
~~~

A terraform fmt egységesíti a behúzásokat, rendezi az argumentumok körüli szóközöket és a HCL-nek megfelelően formázza a blokkokat. A -check kapcsoló ellenőriz, de nem írja át a fájlokat.

Példa formázás előtt:

~~~hcl
locals{
app_name="demo"
instance_count=1
}
~~~

Formázás után:

~~~hcl
locals {
  app_name       = "demo"
  instance_count = 1
}
~~~

A formatter nem javítja ki a hibás logikát, nem dönti el, hogy egy provider argumentum helyes-e, és nem helyettesíti a validációt. A fmt a formátumot ellenőrzi és alakítja, a validate a konfiguráció belső helyességének vizsgálatára szolgál.

## 4.11. JSON-alapú konfiguráció röviden

A Terraform a natív HCL mellett JSON-alapú konfigurációs formátumot is támogat. A .tf.json kiterjesztésű fájlokat JSON-szintaxisként értelmezi.

Natív HCL:

~~~hcl
output "region_name" {
  value = "eu-west-1"
}
~~~

JSON formában:

~~~json
{
  "output": {
    "region_name": {
      "value": "eu-west-1"
    }
  }
}
~~~

A JSON-formátum akkor lehet hasznos, ha egy másik program vagy generátor állítja elő a Terraform-konfigurációt. Kézzel írt konfigurációhoz általában a natív HCL olvashatóbb.

A JSON-változatnak saját szabályai vannak. Az olyan argumentumoknál, amelyek kifejezést fogadnak, a JSON-stringet a Terraform string template-ként értelmezi; más, speciális szabályú argumentumoknál – például a variable blokk default vagy description argumentumánál – a string literális érték marad. Ezért a JSON-konfigurációban mindig az adott blokk és argumentum dokumentált leképezését kell követni.

## 4.12. Gyakori szintaktikai hibák

| Hiba | Miért probléma? | Javítás |
|---|---|---|
| Hiányzó egyenlőségjel | Az argumentum nem kap értéket | Használd az argumentum = kifejezés alakot |
| Hiányzó kapcsos zárójel | A blokk törzse nem zárul megfelelően | Ellenőrizd a nyitó és záró kapcsos zárójeleket |
| Hibás idézőjelek | A string nem zárul le vagy rossz karaktert tartalmaz | Használj dupla idézőjelet, belső idézőjelhez escape-szekvenciát |
| Rossz blokkcímke-szám | A blokk típusa más számú címkét vár | Ellenőrizd a Terraform vagy provider dokumentációját |
| Kifejezés idézőjelek között | A kifejezés szöveggé válik | Távolítsd el a felesleges idézőjeleket |
| Hibás interpoláció | Hiányzik a záró kapcsos zárójel vagy hibás a kifejezés | Ellenőrizd az interpolációs jelölést |
| Hibás heredoc lezárás | A lezáró azonosító nem önálló sorban szerepel vagy eltér a nyitótól | Egyeztesd a nyitó és záró jelölőt |
| Ismeretlen argumentum | A blokk sémája nem tartalmaz ilyen argumentumot | Ellenőrizd a blokk típusát és a provider dokumentációját |

Hibakereséskor haladj fokozatosan:
1. Ellenőrizd a fájl nevét és kiterjesztését.
2. Nézd meg a kapcsos zárójelek és idézőjelek párjait.
3. Ellenőrizd a blokk típusát, címkéit és az argumentumneveket.
4. Futtasd a terraform fmt parancsot.
5. Futtasd a terraform init parancsot, ha a munkakönyvtár még nincs inicializálva.
6. Futtasd a terraform validate parancsot.

A validate hibája nem mindig pusztán szintaktikai hiba: provider séma, típus vagy hivatkozás is okozhatja. A hibaüzenetben jelzett fájlt és sort vizsgáld meg először.

## 4.13. Gyakorlófeladatok és teljes megoldások

A következő feladatok egy egyszerű, provider nélküli Terraform-konfigurációból indulnak ki. Így a HCL alapvető elemeit felhőfiók, cloud credential és külső erőforrás létrehozása nélkül gyakorolhatod.

A feladatokhoz szükséges fogalmak – blokkok, argumentumok, címkék, azonosítók, kommentek, stringek, heredoc, interpoláció és formázás – mind szerepelnek a korábbi alfejezetekben. Minden feladat teljes megoldása közvetlenül utána található.

### 1. feladat – Blokk és argumentum felismerése

**Cél:** felismerni a blokk típusát, címkéjét, törzsét és argumentumait.

**Előfeltétel:** a 4.3. alfejezet.

**Feladat:** vizsgáld meg az alábbi konfigurációt, majd válaszolj a kérdésekre.

~~~hcl
output "application_name" {
  description = "Az alkalmazás neve."
  value       = "demo-app"
}
~~~

1. Mi a blokk típusa?
2. Mi a blokk címkéje?
3. Hány argumentum szerepel a blokkban?
4. Melyik argumentum tartalmazza a kimeneti értéket?

**Megoldás és indoklás:**
1. A blokk típusa output.
2. A címke application_name.
3. Két argumentum van: description és value.
4. A value argumentum tartalmazza a kimeneti értéket.

Az output egy címkét vár. A blokk törzsében az argumentumok név-érték párok, és a value jelen esetben egy string literál.

### 2. feladat – Azonosítók javítása

**Cél:** érvényes HCL-azonosítók választása.

**Előfeltétel:** a 4.4. alfejezet.

**Feladat:** az alábbi nevek közül jelöld meg, melyek érvényes azonosítók. A hibásakat írd át érvényes alakra.
- app_name
- 2nd_region
- instance-type
- region name
- environment2
- project.name

**Megoldás és indoklás:**

| Eredeti név | Érvényes? | Javasolt alak |
|---|---|---|
| app_name | Igen | app_name |
| 2nd_region | Nem | second_region |
| instance-type | Igen | instance-type |
| region name | Nem | region_name |
| environment2 | Igen | environment2 |
| project.name | Nem | project_name |

Az azonosító nem kezdődhet számjeggyel, és nem tartalmazhat szóközt vagy pontot. Az aláhúzásjel és a kötőjel használható. A pont hivatkozásokban jelenhet meg, nem az azonosító részeként.

### 3. feladat – String és kifejezés megkülönböztetése

**Cél:** felismerni, hogy az argumentum értéke szöveg vagy kiértékelendő kifejezés.

**Előfeltétel:** a 4.6–4.7. alfejezetek.

**Feladat:** az alábbi sorok közül válaszd ki, melyik ad meg számítási kifejezést, és melyik szó szerinti szöveget.

~~~hcl
locals {
  first  = 2 + 3
  second = "2 + 3"
  third  = "Környezet: ${var.environment}"
}
~~~

Magyarázd el mindhárom érték szerepét.

**Megoldás és indoklás:**
- **first:** a 2 + 3 kifejezés kiértékelődik, eredménye az 5 szám.
- **second:** a string literál pontos szövege 2 + 3; nem számítás.
- **third:** a string szöveget és interpolációt tartalmaz. A var.environment hivatkozás értéke a Környezet: szöveg után kerül.

A döntő különbség az idézőjel: a second esetében a teljes érték string, a first esetében a jobb oldal kifejezés.

### 4. feladat – Többsoros szöveg heredoc formában

**Cél:** több sorból álló string megadása behúzott heredoc használatával.

**Előfeltétel:** a 4.8. alfejezet.

**Feladat:** hozz létre egy locals blokkot notice néven, amely az alábbi három sort tartalmazza:
- Terraform gyakorlat
- HCL szintaxis
- Első többsoros üzenet

Használd a <<-EOT alakot.

**Megoldás és indoklás:**

~~~hcl
locals {
  notice = <<-EOT
    Terraform gyakorlat
    HCL szintaxis
    Első többsoros üzenet
  EOT
}
~~~

A <<-EOT indented heredocot kezd. A lezáró azonosító EOT, és önálló sorban szerepel. A Terraform eltávolítja a sorok közös kezdő behúzását, így a létrejövő szöveg nem tartalmazza a HCL-blokk behúzását.

### 5. feladat – Interpoláció és literális jelölés

**Cél:** stringbe ágyazott érték és literális interpolációs jelölés előállítása.

**Előfeltétel:** a 4.9.1. alfejezet.

**Feladat:** készíts egy locals blokkot az alábbi két értékkel:
1. environment: test
2. description: a szöveg tartalmazza a környezet nevét, majd szó szerint a dollárjelből és kapcsos zárójelből álló nyitó jelölést, utána a resource_name szót és a záró kapcsos zárójelet.

**Megoldás és indoklás:**

~~~hcl
locals {
  environment = "test"

  description = "Környezet: ${local.environment}; példa jelölés: $${resource_name}"
}
~~~

A ${local.environment} interpoláció, ezért a Terraform behelyettesíti a test értéket. A literális kezdőszekvencia viszont szövegként jeleníti meg az interpolációs jelölést, így a resource_name szót a Terraform nem próbálja kiértékelni.

### 6. feladat – Formázás és validáció

**Cél:** egy egyszerű HCL-konfiguráció formázása és ellenőrzése.

**Előfeltétel:** a 4.10. alfejezet, telepített Terraform CLI és terminálhasználat.

**Feladat:**
1. Hozz létre egy új könyvtárat hcl-syntax-practice néven.
2. Készíts benne egy main.tf fájlt az alábbi tartalommal.
3. Futtasd a terraform fmt parancsot.
4. Inicializáld a projektet backend nélkül.
5. Futtasd a terraform validate parancsot.

Kiinduló konfiguráció:

~~~hcl
terraform {
required_version=">= 1.10.0, < 2.0.0"
}

locals{
app_name="hcl-demo"
message="A projekt neve: ${local.app_name}"
}

output "message"{
value=local.message
}
~~~

**Megoldás és indoklás:**

A main.tf formázott tartalma:

~~~hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"
}

locals {
  app_name = "hcl-demo"
  message  = "A projekt neve: ${local.app_name}"
}

output "message" {
  value = local.message
}
~~~

A parancsok:

~~~bash
terraform fmt
terraform init -backend=false
terraform validate
~~~

A fmt egységesíti a formázást. Az init -backend=false előkészíti a munkakönyvtárat backend inicializálása nélkül; ebben a konfigurációban nincs szükség provider letöltésére. A validate ellenőrzi a konfiguráció szintaktikai és belső konzisztenciáját.

A konfiguráció nem deklarál erőforrást, ezért a feladat nem hoz létre külső infrastruktúrát.

## 4.14. Összefoglalás

Ebben a fejezetben a Terraform konfigurációk HCL-alapú szintaxisát ismerted meg.

A legfontosabb tudnivalók:
- A HCL biztosítja a Terraform-konfiguráció alapvető szintaxisát, a Terraform pedig saját jelentést rendel a blokkokhoz és hivatkozásokhoz.
- A konfiguráció két alapvető szerkezeti eleme az argumentum és a blokk.
- A blokk típusból, opcionális vagy kötelező címkékből és blokktörzsből áll.
- Az argumentum egy nevet rendel egy kifejezésből származó értékhez.
- Az azonosítók nem kezdődhetnek számjeggyel, és betűket, számokat, aláhúzásjelet vagy kötőjelet tartalmazhatnak.
- A # kommentforma az ajánlott stílus.
- Az argumentum értéke lehet literál vagy összetettebb kifejezés.
- A dupla idézőjeles stringek támogatják az escape-szekvenciákat és az interpolációt.
- A heredoc többsoros szövegek megadására alkalmas; a <<- forma kezeli a közös behúzást.
- Az interpoláció kifejezést ágyaz szövegbe, a template directive pedig feltételes vagy ismétlődő szövegrészeket állíthat elő.
- A terraform fmt egységesíti a formázást, de nem helyettesíti a terraform validate ellenőrzést.

### Tanulási ellenőrzőpont

A következő fejezet előtt ellenőrizd, hogy saját szavaiddal meg tudod-e válaszolni:

1. Mi a különbség a HCL szintaxisa és a Terraform-specifikus jelentés között?
2. Miben különbözik az argumentum és a blokk?
3. Mire valók a blokkcímkék?
4. Milyen karakterekből állhat egy azonosító, és mivel nem kezdődhet?
5. Milyen kommentformákat támogat a HCL, és melyik az ajánlott?
6. Mi a különbség a string literál és a kifejezés között?
7. Mikor érdemes heredocot használni?
8. Mire való a stringinterpoláció, és miben különbözik a template directive-től?
9. Mire való a terraform fmt, és mit nem ellenőriz?

Ha ezekre válaszolni tudsz, és a feladatok konfigurációit önállóan el tudod készíteni, készen állsz az 5. fejezetre, amely a Terraform adattípusait és adatszerkezeteit mutatja be részletesen.

## Hivatalos források és további olvasnivaló

A Terraform nyelvi elemei a Terraform CLI és a HCL verzióival együtt fejlődhetnek. A példák alkalmazásakor a használt Terraform-verzió dokumentációját ellenőrizd.

1. **Terraform konfigurációs szintaxis – blokkok, argumentumok, címkék, azonosítók és kommentek:** https://developer.hashicorp.com/terraform/language/syntax/configuration
2. **Terraform stringek és template-ek – idézőjeles stringek, escape-szekvenciák, heredoc, interpoláció:** https://developer.hashicorp.com/terraform/language/expressions/strings
3. **Terraform konfigurációs fájlok és modulok:** https://developer.hashicorp.com/terraform/language/files
4. **Terraform kifejezések áttekintése:** https://developer.hashicorp.com/terraform/language/expressions
5. **Terraform formázási stílusajánlás:** https://developer.hashicorp.com/terraform/language/style
6. **Terraform JSON konfigurációs szintaxis:** https://developer.hashicorp.com/terraform/language/syntax/json
7. **Terraform adattípusok és értékek:** https://developer.hashicorp.com/terraform/language/expressions/types
