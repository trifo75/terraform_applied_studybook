# 5. Adattípusok és adatszerkezetek

## A fejezet célja

A Terraform-konfigurációkban az értékek különböző típusúak lehetnek. Egy érték típusa meghatározza, milyen adatot képvisel, hogyan lehet vele dolgozni, és milyen más értékekkel használható együtt. Az egyszerű értékek mellett gyakran kell több adatot egyetlen változóban átadni: például egy alkalmazás nevét, példányszámát, címkéit és portjait.

Ebben a fejezetben megismered a Terraform alapvető és összetett adattípusait, valamint azt, hogyan lehet ezeket bemeneti változókban pontosan megadni.

A fejezet végére képes leszel:
- megkülönböztetni a `string`, `number` és `bool` alapvető típusokat;
- értelmezni a `list`, `set` és `map` gyűjteménytípusokat;
- megkülönböztetni az `object` és `tuple` strukturális típusokat;
- típuskorlátozást írni egyszerű és összetett bemeneti változókhoz;
- felismerni és tudatosan kezelni a típuskonverziót;
- megérteni az `any`, a `null` és az opcionális objektumattribútumok szerepét;
- típushibákat felismerni és javítani.

**Előfeltétel:** az 1–4. fejezetekben bemutatott Terraform-alapfogalmak, a CLI alapvető használata, valamint a HCL blokkok, argumentumok, literálok és kifejezések ismerete. A fejezet példáihoz nem szükséges felhőfiók vagy cloud credential.

## 5.1. Miért fontosak az adattípusok?

Az adattípus megadja, hogy egy érték milyen jellegű adatot képvisel. Más műveleteket végzünk egy szöveggel, egy számmal vagy egy logikai értékkel. Ugyanez igaz az összetett adatokra: másként kezelünk egy rendezett listát, egy egyedi elemeket tartalmazó halmazt és egy névvel ellátott mezőkből álló objektumot.

A típusok különösen fontosak a modulok bemeneti változóinál. A modul szerzője meghatározhatja, hogy egy bemenet milyen típusú és szerkezetű értéket fogad el. Ezzel a modul használója egyértelmű elvárást kap, a Terraform pedig már a konfiguráció feldolgozásakor jelezheti a nem megfelelő adatot.

Például egy alkalmazás példányszáma szám legyen, ne tetszőleges szöveg:

```hcl
variable "replica_count" {
  type    = number
  default = 2
}
```

A `type` argumentum a változó típuskorlátozását adja meg. A `default` a változó alapértelmezett értéke. A fenti deklarációban a Terraform olyan értéket vár, amely megfelel a `number` típusnak.

A típuskorlátozás nem helyettesíti az értékre vonatkozó üzleti szabályokat. A `number` például megengedi a tört számokat és a negatív értékeket is. Ha egy példányszámnak legalább 1-nek kell lennie, azt külön validációval kell ellenőrizni; a változóvalidáció részletes tárgyalása a 6. fejezet témája.

## 5.2. Alapvető típusok

A Terraform három alapvető, úgynevezett primitív típust használ: `string`, `number` és `bool`.

### 5.2.1. string

A `string` szöveges értékek típusa. Unicode-karakterek sorozatát képviseli.

```hcl
variable "application_name" {
  type    = string
  default = "inventory"
}
```

A string értéket HCL-ben dupla idézőjelek közé írjuk. Tipikus felhasználása:
- alkalmazás- és erőforrásnevek;
- régiók és környezetek nevei;
- leírások és címkék értékei;
- fájlnevek, elérési utak és más szöveges beállítások.

A számnak látszó szöveg is string, ha idézőjelek között szerepel:

```hcl
variable "port_label" {
  type    = string
  default = "8080"
}
```

Ez nem szám, hanem a `8080` karaktereket tartalmazó szöveg. Ha egy későbbi művelethez valódi számra van szükség, megfelelő számtípust kell használni vagy tudatos konverziót kell végezni.

### 5.2.2. number

A `number` számértéket jelöl. Egész és tört számokat egyaránt képes reprezentálni.

```hcl
variable "instance_count" {
  type    = number
  default = 3
}

variable "cpu_limit" {
  type    = number
  default = 2.5
}
```

A `number` nem különíti el az egész és a tört számot két külön Terraform-típusként. Mindkét érték `number`.

A számokkal matematikai műveleteket végezhetsz. Az operátorokat és a feltételes kifejezéseket a 9. fejezet tárgyalja részletesen.

### 5.2.3. bool

A `bool` logikai érték, amelynek két lehetséges értéke van: `true` és `false`.

```hcl
variable "monitoring_enabled" {
  type    = bool
  default = true
}
```

A bool típusú változók gyakran be- és kikapcsolható funkciókat, engedélyezéseket vagy feltételeket képviselnek.

Ne írd idézőjelek közé a logikai literált, ha valódi bool értéket szeretnél:

```hcl
enabled = true
label   = "true"
```

Az első érték bool, a második string. A két érték szöveges megjelenése hasonló, de a típusuk és a használatuk eltér.

## 5.3. Összetett típusok áttekintése

Az összetett típusok több értéket fognak össze egyetlen értékben. Két nagy csoportjuk van:

- **Gyűjteménytípusok (collection types):** több, azonos típusú elemet tartalmaznak. Ide tartozik a `list`, a `set` és a `map`.
- **Strukturális típusok (structural types):** egyetlen értékben különböző típusú mezőket vagy elemeket is leírhatnak. Ide tartozik az `object` és a `tuple`.

| Típus | Szerkezet | Az elemek azonosítása |
|---|---|---|
| `list(T)` | Rendezett, azonos típusú elemek | Egész index |
| `set(T)` | Egyedi, azonos típusú elemek | Nincs index vagy garantált sorrend |
| `map(T)` | Azonos típusú értékek névvel | String kulcs |
| `object({...})` | Névvel ellátott, akár eltérő típusú mezők | Attribútumnév |
| `tuple([...])` | Pozíció szerint meghatározott, akár eltérő típusú elemek | Egész index |

A `T` jelölés egy tetszőleges elemtípust jelent. Például a `list(string)` stringek listája, a `map(number)` pedig olyan map, amelynek minden értéke number.

## 5.4. Gyűjteménytípusok

### 5.4.1. list(T)

A `list(T)` rendezett elemek sorozata. Minden elemének azonos típusúnak kell lennie. Az elemeket nullától kezdődő indexszel érheted el.

```hcl
variable "availability_zones" {
  type    = list(string)
  default = ["eu-central-1a", "eu-central-1b", "eu-central-1c"]
}
```

A lista első eleme a `var.availability_zones[0]`, a második a `var.availability_zones[1]`.

A listát akkor használd, ha:
- az elemek sorrendje jelentéssel bír;
- index alapján szeretnél elemekre hivatkozni;
- az elemek ismétlődése megengedett.

Példa az ismétlődésre:

```hcl
locals {
  requested_ports = [8080, 8443, 8080]
}
```

A lista mindhárom elemet megőrzi, beleértve a kétszer szereplő 8080 értéket is.

### 5.4.2. set(T)

A `set(T)` egyedi elemek halmaza. Az elemeknek azonos típusúnak kell lenniük, de a halmaznak nincs olyan stabil, felhasználó által meghatározott sorrendje, amelyre indexeléssel építhetnél.

```hcl
variable "allowed_ports" {
  type    = set(number)
  default = [443, 80, 443]
}
```

A típuskonverzió során a duplikált értékek kiesnek, ezért a fenti értékből két különböző elemű halmaz lesz: 443 és 80. A sorrend nem része az adat jelentésének.

Setet akkor válassz, ha:
- az egyediség fontos;
- az elemek sorrendje nem számít;
- nem szeretnél index alapján hivatkozni az elemekre.

**Fontos:** ne kezeld a setet listaként. A halmaz elemeinek nincs stabil sorszáma. Ha kifejezetten rendezett sorozatra van szükséged, használj listát. Ha egy setet listává alakítasz, a sorrend nem feltétlenül az eredeti bemenet sorrendje lesz.

### 5.4.3. map(T)

A `map(T)` kulcs–érték párok gyűjteménye. A kulcsok stringek, az értékek pedig azonos típusúak. A kulcs alapján éred el az értéket.

```hcl
variable "common_tags" {
  type = map(string)

  default = {
    application = "inventory"
    environment = "test"
    owner       = "platform"
  }
}
```

A fenti map értékei stringek. Egy érték elérése:

```hcl
locals {
  environment_tag = var.common_tags["environment"]
}
```

Az idézőjeles, szögletes zárójeles forma bármilyen string kulcs esetén használható. Ha a kulcs érvényes HCL-azonosító, pontozott attribútumhivatkozás is használható, például `var.common_tags.environment`.

Mapet akkor válassz, ha:
- az adatokat névvel ellátott kulcsok szerint szeretnéd elérni;
- minden érték azonos típusú;
- a kulcsok száma vagy neve a bemenettől függően változhat.

Például a régiónkénti példányszámok jól leírhatók mapként:

```hcl
variable "replicas_by_region" {
  type = map(number)

  default = {
    eu = 2
    us = 3
  }
}
```

### 5.4.4. A list, set és map összehasonlítása

| Szempont | list | set | map |
|---|---|---|---|
| Elemazonosítás | Index | Nincs index | String kulcs |
| Sorrend | Megőrzött | Nem garantált | Kulcsok alapján érhető el |
| Duplikáció | Megengedett | Kiszűrődik | Kulcs egyedi |
| Elem típusa | Azonos | Azonos | Azonos |
| Tipikus használat | Sorrendben kezelt elemek | Egyedi értékek | Névhez rendelt értékek |

Ne csak a bemeneti szintaxis alapján válassz típust. Azt vizsgáld, hogy az adatok jelentéséhez szükség van-e sorrendre, egyediségre vagy név szerinti elérésre.

## 5.5. Strukturális típusok

### 5.5.1. object({...})

Az `object` névvel ellátott attribútumokat tartalmaz. Minden attribútumhoz külön típus tartozhat, ezért az object különösen hasznos összetartozó, de eltérő jellegű beállítások csoportosítására.

```hcl
variable "application" {
  type = object({
    name        = string
    replicas    = number
    monitoring  = bool
    labels      = map(string)
    allowed_ips = list(string)
  })

  default = {
    name        = "inventory"
    replicas    = 2
    monitoring  = true
    labels      = {
      team = "platform"
      env  = "test"
    }
    allowed_ips = ["192.0.2.10", "192.0.2.11"]
  }
}
```

Az object típus sémája felsorolja az elvárt attribútumokat és azok típusát. A fenti példában:
- a `name` string;
- a `replicas` number;
- a `monitoring` bool;
- a `labels` string értékű map;
- az `allowed_ips` stringek listája.

Az attribútumokra ponttal vagy szögletes zárójellel hivatkozhatsz:

```hcl
locals {
  app_name       = var.application.name
  replica_count  = var.application.replicas
  team_label     = var.application.labels["team"]
  first_allowed  = var.application.allowed_ips[0]
}
```

Az objectet akkor használd, ha egy változóban összetartozó beállításokat szeretnél átadni, és az egyes mezőknek külön típusuk van.

A típuskorlátozásban felsorolt attribútumoknak szerepelniük kell az átadott értékben, kivéve, ha opcionálisként vannak deklarálva. Ha az átadott objektum további attribútumokat tartalmaz, azok a típuskonverzió során elhagyhatók. Ezért minden olyan mezőt deklarálj a típusban, amelyre a modul később hivatkozni fog.

### 5.5.2. tuple([...])

A `tuple` rendezett elemek sorozata, amelyben az egyes pozíciók típusa külön-külön meghatározható.

```hcl
variable "service_endpoint" {
  type = tuple([
    string,
    number,
    bool
  ])

  default = ["api.example.test", 8443, true]
}
```

A fenti tuple:
- első eleme string;
- második eleme number;
- harmadik eleme bool.

Az elemekre index alapján hivatkozhatsz:

```hcl
locals {
  endpoint_host = var.service_endpoint[0]
  endpoint_port = var.service_endpoint[1]
  tls_enabled   = var.service_endpoint[2]
}
```

A tuple sémája rögzíti az elemek számát és a pozíciónként elvárt típust. A megadott tuple-nek pontosan ennyi elemet kell tartalmaznia, a megfelelő sorrendben és típusban.

A tuple akkor lehet hasznos, ha egy rögzített pozíciójú sorozatban eltérő típusú értékeket kell tárolni. A mindennapi modulinterfészekben azonban sokszor olvashatóbb az object, mert a mezők nevei önmagukban is megmutatják az érték jelentését.

### 5.5.3. object és tuple összehasonlítása

| Szempont | object | tuple |
|---|---|---|
| Szerkezet | Névvel ellátott attribútumok | Sorrendbe rendezett elemek |
| Attribútumok/elemek típusa | Eltérő lehet | Eltérő lehet |
| Elérés | Név vagy kulcs | Index |
| Séma | Attribútumnév és típus | Pozíció és típus |
| Tipikus használat | Összetartozó beállítások | Rögzített sorrendű értékek |

A választásnál az olvashatóság legyen fontos szempont. Ha az értékeknek önálló nevük van – például név, port és TLS-beállítás –, az object általában egyértelműbb.

## 5.6. Típuskorlátozások bemeneti változókban

A típuskorlátozás (type constraint) a változó deklarációjának `type` argumentumában szerepel. Ezzel a modul szerzője rögzíti, hogy a modul használója milyen típusú értéket adhat át.

Egyszerű típuskorlátozás:

```hcl
variable "environment" {
  description = "A célkörnyezet neve."
  type        = string
  default     = "test"
}
```

Összetett típuskorlátozás:

```hcl
variable "tags" {
  description = "Az alkalmazáshoz tartozó címkék."
  type        = map(string)
  default = {
    application = "inventory"
    environment = "test"
  }
}
```

Beágyazott típuskorlátozás:

```hcl
variable "services" {
  type = list(object({
    name    = string
    port    = number
    enabled = bool
  }))

  default = [
    {
      name    = "api"
      port    = 8080
      enabled = true
    },
    {
      name    = "worker"
      port    = 9090
      enabled = false
    }
  ]
}
```

A `services` változó objektumok listája. Minden objektumnak ugyanazt a sémát kell követnie: string típusú név, number típusú port és bool típusú engedélyezés.

Az összetett típusok egymásba ágyazhatók. Például a `map(object({...}))` régiónként egy-egy konfigurációs objektumot tárolhat, a `list(object({...}))` pedig több, azonos szerkezetű elemet.

**Tanács:** a modul interfészében ne csak azért válassz általános típust, mert kevesebb gépelést igényel. A pontos típuskorlátozás dokumentálja az elvárt adatstruktúrát, és segít a hibás bemenetek korai felismerésében.

## 5.7. Típuskonverzió

A Terraform bizonyos esetekben automatikusan konvertálja az értékeket, hogy azok megfeleljenek az elvárt típusnak. Ezt típuskonverziónak nevezzük.

### 5.7.1. Primitív típusok konverziója

A Terraform képes a számot és a bool értéket stringgé alakítani, illetve a megfelelő alakú stringet számmá vagy bool értékké alakítani.

Példák:
- a `15` number értékből `"15"` string lehet;
- a `true` bool értékből `"true"` string lehet;
- a `"42"` string numberré alakítható;
- a `"false"` string bool értékké alakítható.

A konverzió csak akkor sikerül, ha a szöveg érvényes reprezentációja a cél típusnak. A `"negyvenkettő"` nem alakítható számmá.

Ne építs arra, hogy minden helyzetben automatikus konverzió történik. Különösen fontos, hogy az egyenlőségvizsgálat (`==`) nem végez automatikus típuskonverziót.

### 5.7.2. Összetett típusok konverziója

A Terraform hasonló összetett típusok között is végezhet konverziót:
- a list és tuple között, ha az elemek száma és típusai összeegyeztethetők;
- a map és object között, ha az objektum sémája teljesíthető;
- list vagy tuple érték set típusra alakításakor a duplikációk eltűnnek, a sorrend elvész.

Például egy stringekből álló tuple megfelelhet egy `list(string)` típuskorlátozásnak. Egy lista setté alakításakor az ismétlődő értékek csak egyszer maradnak meg.

**Veszteséges konverzió:** ha egy nagyobb objektumot egy szűkebb object típusra alakítasz, a típuskorlátozásban nem szereplő további attribútumok eldobódhatnak. A map–object–map átalakítás ezért nem feltétlenül őrzi meg az eredeti adat minden mezőjét.

### 5.7.3. Explicit konverziós függvények

Ha kifejezetten szeretnéd megadni a konverziót, használhatsz típuskonverziós függvényeket:

```hcl
locals {
  port_number = tonumber("8080")
  port_text   = tostring(8080)
  enabled     = tobool("true")
  unique_zones = toset(["eu", "us", "eu"])
}
```

A legfontosabb függvények:
- `tostring(value)`: stringgé alakít;
- `tonumber(value)`: számmá alakít;
- `tobool(value)`: bool értékké alakít;
- `tolist(value)`: listává alakít;
- `toset(value)`: setté alakít;
- `tomap(value)`: mappé alakít.

A konverzió sikertelen, ha a megadott érték nem alakítható a cél típusra. A függvények használatakor ezért gondolj arra is, milyen bemenet érkezhet.

## 5.8. Az any jelentése

Az `any` különleges típusjelölő a típuskorlátozásokban. Nem önálló, konkrét adattípus, és nem azt jelenti, hogy a Terraform mindenféle értéket korlátozás nélkül, azonos módon kezel.

Az `any` helyőrzőként működik: a Terraform megpróbálja a ténylegesen átadott érték alapján meghatározni azt a konkrét típust, amely megfelel a teljes típuskorlátozásnak.

Példa:

```hcl
variable "payload" {
  type = any
}
```

Ez a változó különféle típusú értékeket fogadhat, de az `any` használata önmagában nem jó tervezési indok. Ha a modul a bemenet mezőit olvassa, indexeli vagy konkrét műveletet végez rajta, célszerű pontos típust megadni.

Az `any` akkor lehet indokolt, ha a modul az értéket átlátszatlan adatként (opaque value) kezeli, és például változtatás nélkül JSON-ná alakítja:

```hcl
variable "payload" {
  type = any
}

output "payload_json" {
  value = jsonencode(var.payload)
}
```

Ebben a példában a modul nem próbálja meg előre meghatározni a payload belső mezőit; az egész értéket JSON-reprezentációvá alakítja.

Gyűjteménytípusban is megjelenhet az `any`, például `list(any)`. Ilyenkor a Terraform olyan egyetlen elemtípust próbál meghatározni, amelyre a gyűjtemény összes eleme konvertálható. Ez nem jelenti azt, hogy egy listában tetszőleges, egymástól független típusok maradnak meg.

**Irányelv:** ha ismered a bemenet szerkezetét, írd le pontosan `object`, `map`, `list` vagy más megfelelő típus segítségével. Az `any` ne a típusmegadás elkerülésére szolgáljon.

## 5.9. A null érték és az opcionális attribútumok

### 5.9.1. null

A `null` egy érték hiányát vagy elhagyását jelöli. Nem azonos az üres stringgel, a nullával vagy az üres gyűjteménnyel.

| Érték | Jelentés |
|---|---|
| `null` | Nincs megadott érték |
| `""` | Üres string |
| `0` | A szám nulla |
| `[]` | Üres tuple/lista jellegű érték |
| `{}` | Üres object/map jellegű érték |

A `null` használható például feltételes kifejezés egyik ágaként, ha egy argumentumot bizonyos esetben nem szeretnél megadni. Sok resource-argumentumnál a null úgy viselkedik, mintha az argumentum hiányozna, de a pontos eredmény az adott argumentum és provider sémájától függ.

Példa:

```hcl
variable "description" {
  type    = string
  default = null
}
```

Ebben az esetben a változó string típusú, de az alapértéke nincs megadva. A `nullable` beállítás alapértelmezés szerint engedélyezi, hogy maga a változó null értéket kapjon.

### 5.9.2. Opcionális object attribútumok

Az object típuskorlátozásban az `optional(...)` jelölővel egy attribútum elhagyhatóvá tehető.

```hcl
variable "service" {
  type = object({
    name        = string
    description = optional(string)
  })
}
```

A `name` kötelező attribútum, a `description` elhagyható. Ha a hívó nem ad meg description mezőt, a modulon belül az attribútum null értékű lesz.

Opcionális attribútumhoz alapérték is rendelhető:

```hcl
variable "service" {
  type = object({
    name        = string
    description = optional(string, "Managed by Terraform")
    enabled     = optional(bool, true)
  })
}
```

Ebben a példában:
- ha a description hiányzik, az alapértéke `"Managed by Terraform"`;
- ha az enabled hiányzik, az alapértéke `true`;
- a hívó által megadott érték felülírja az alapértéket.

A nem null alapértékkel rendelkező opcionális attribútum esetén a Terraform az alapértéket akkor is behelyettesíti, ha a hívó kifejezetten null értéket ad át. Így a modulon belül az attribútum garantáltan nem null.

### 5.9.3. Opcionális attribútum és nullable változó

A két beállítás különböző szintet szabályoz:
- az `optional(...)` az object egy adott attribútumának elhagyhatóságát szabályozza;
- a változó `nullable` argumentuma azt határozza meg, hogy a teljes változó értéke lehet-e null.

Példa:

```hcl
variable "service" {
  type = object({
    name        = string
    description = optional(string, "No description")
  })

  nullable = false
}
```

A `service` változó maga nem lehet null, de az object `description` attribútuma elhagyható. A hiányzó attribútum az alapértéket kapja.

## 5.10. Gyakori típushibák

| Hiba | Miért történik? | Javítás |
|---|---|---|
| Szám helyett stringet adsz meg | Az érték idézőjelek között van | Használj number értéket vagy tudatos konverziót |
| A listában eltérő típusú elemek vannak | A listának egyetlen elemtípusa van | Egységesítsd az elemek típusát, vagy válassz object/tuple szerkezetet |
| A set elemeit indexeled | A setnek nincs stabil indexsorrendje | Használj listát, ha sorrend és indexelés szükséges |
| A map értékei eltérő típusúak | A map minden értéke azonos típusú | Használj object típust, ha mezőnként eltérő típus kell |
| Hiányzik egy kötelező object attribútum | A bemenet nem felel meg a sémának | Add meg az attribútumot vagy deklaráld opcionálisnak |
| Nem létező object attribútumra hivatkozol | A mező nincs a típuskorlátozásban | Vedd fel a mezőt a sémába |
| Az `any`-t konkrét típusnak tekinted | Az any csak típushelyőrző | Adj meg pontos típust, ha a modul feldolgozza az értéket |
| Üres stringet használsz null helyett | Az üres string továbbra is stringérték | A hiányzó értéket null-lal jelöld, ha az argumentum ezt támogatja |

Hibakereséskor először a változó típuskorlátozását nézd meg, majd hasonlítsd össze vele a ténylegesen átadott érték szerkezetét. Összetett típusnál ellenőrizd a kulcsokat, az attribútumokat, az elemek számát és a pozíciókhoz tartozó típusokat is.

## 5.11. Gyakorlófeladatok és teljes megoldások

A feladatok provider nélküli konfigurációval dolgoznak. Nem hoznak létre felhőerőforrást, és nem igényelnek cloud credentialt. A változók és a locals értékek típusait a konfiguráció alapján lehet ellenőrizni.

### 1. feladat – Primitív típusok

**Cél:** string, number és bool típusú változók deklarálása.

**Feladat:** hozz létre három bemeneti változót:
- `application_name`: string, alapértéke `"catalog"`;
- `replica_count`: number, alapértéke `3`;
- `monitoring_enabled`: bool, alapértéke `true`.

Készíts mindháromhoz egy-egy outputot.

**Megoldás és indoklás:**

```hcl
variable "application_name" {
  type    = string
  default = "catalog"
}

variable "replica_count" {
  type    = number
  default = 3
}

variable "monitoring_enabled" {
  type    = bool
  default = true
}

output "application_name" {
  value = var.application_name
}

output "replica_count" {
  value = var.replica_count
}

output "monitoring_enabled" {
  value = var.monitoring_enabled
}
```

A változók típusát a `type` argumentum rögzíti. Az outputok a változók értékét teszik láthatóvá. A konfiguráció nem deklarál resource blokkot, ezért nem hoz létre külső erőforrást.

### 2. feladat – List, set és map

**Cél:** a gyűjteménytípusok helyes kiválasztása és használata.

**Feladat:** hozz létre:
1. `regions` nevű stringlistát két régióval;
2. `allowed_ports` nevű number setet a 443, 80 és 443 értékekkel;
3. `labels` nevű string mapet `team = "platform"` és `environment = "test"` értékekkel.

Készíts outputot a lista első eleméhez, a sethez és a map environment kulcsához.

**Megoldás és indoklás:**

```hcl
variable "regions" {
  type    = list(string)
  default = ["eu-central-1", "eu-west-1"]
}

variable "allowed_ports" {
  type    = set(number)
  default = [443, 80, 443]
}

variable "labels" {
  type = map(string)
  default = {
    team        = "platform"
    environment = "test"
  }
}

output "first_region" {
  value = var.regions[0]
}

output "unique_ports" {
  value = var.allowed_ports
}

output "environment_label" {
  value = var.labels["environment"]
}
```

A lista sorrendje megmarad, ezért az első elem indexe 0. A setből a duplikált 443 érték kiesik. A map értékét a kulcsával kérjük le. A példában a szögletes zárójeles map-hivatkozás egyértelmű, és tetszőleges string kulcs esetén is működik.

### 3. feladat – Object típus

**Cél:** különböző típusú attribútumokat tartalmazó object deklarálása.

**Feladat:** készíts `service` nevű változót az alábbi kötelező mezőkkel:
- `name`: string;
- `port`: number;
- `enabled`: bool;
- `tags`: map(string).

Adj meg alapértéket, majd készíts outputot a szolgáltatás nevére és portjára.

**Megoldás és indoklás:**

```hcl
variable "service" {
  type = object({
    name    = string
    port    = number
    enabled = bool
    tags    = map(string)
  })

  default = {
    name    = "api"
    port    = 8080
    enabled = true
    tags = {
      team = "platform"
      env  = "test"
    }
  }
}

output "service_name" {
  value = var.service.name
}

output "service_port" {
  value = var.service.port
}
```

Az object mezői különböző típusúak lehetnek. A típuskorlátozás minden mezőhöz megadja az elvárt típust. A `var.service.name` és `var.service.port` a megfelelő attribútumra hivatkozik.

### 4. feladat – Tuple típus

**Cél:** pozíció szerint meghatározott, eltérő típusú elemek kezelése.

**Feladat:** deklarálj `endpoint` nevű tuple változót, amelynek elemei sorrendben:
1. a host neve stringként;
2. a port numberként;
3. a TLS engedélyezése boolként.

Készíts külön outputot mindhárom elemhez.

**Megoldás és indoklás:**

```hcl
variable "endpoint" {
  type = tuple([
    string,
    number,
    bool
  ])

  default = ["api.example.test", 8443, true]
}

output "endpoint_host" {
  value = var.endpoint[0]
}

output "endpoint_port" {
  value = var.endpoint[1]
}

output "endpoint_tls" {
  value = var.endpoint[2]
}
```

A tuple típuskorlátozás a pozíciók sorrendjét és típusát is rögzíti. Az első elem string, a második number, a harmadik bool. A hivatkozás indexelésen alapul, ezért a pozíciók felcserélése más jelentést vagy típushibát eredményezhet.

### 5. feladat – Beágyazott összetett típus

**Cél:** list(object(...)) típusú változó létrehozása és feldolgozása.

**Feladat:** hozz létre `services` nevű változót, amely szolgáltatásokat tartalmazó lista. Minden elem mezői:
- `name`: string;
- `port`: number;
- `enabled`: bool.

Adj meg két szolgáltatást, majd készíts outputot a lista első elemének nevéből.

**Megoldás és indoklás:**

```hcl
variable "services" {
  type = list(object({
    name    = string
    port    = number
    enabled = bool
  }))

  default = [
    {
      name    = "api"
      port    = 8080
      enabled = true
    },
    {
      name    = "worker"
      port    = 9090
      enabled = false
    }
  ]
}

output "first_service_name" {
  value = var.services[0].name
}
```

A külső típus a lista, amelynek minden eleme object. Az object mindhárom mezőjének azonos neve és típusa van minden listaelemben. A hivatkozás először kiválasztja a lista első elemét, majd annak `name` attribútumát.

### 6. feladat – Opcionális attribútum alapértékkel

**Cél:** opcionális object attribútum és alapérték használata.

**Feladat:** deklarálj `application` nevű object típusú változót a következő sémával:
- kötelező `name` string;
- opcionális `description` string, amelynek alapértéke `"Managed by Terraform"`;
- opcionális `monitoring` bool, amelynek alapértéke `true`.

A default értékben csak a `name` attribútumot add meg. Készíts outputot a description és monitoring mezőkből.

**Megoldás és indoklás:**

```hcl
variable "application" {
  type = object({
    name        = string
    description = optional(string, "Managed by Terraform")
    monitoring  = optional(bool, true)
  })

  default = {
    name = "catalog"
  }
}

output "application_description" {
  value = var.application.description
}

output "monitoring_enabled" {
  value = var.application.monitoring
}
```

A `name` kötelező, ezért a default objektumban meg kell adni. A másik két attribútum opcionális, és nem null alapértéket kap. A Terraform ezeket az alapértékeket akkor is behelyettesíti, ha a hívó nem adja meg az attribútumot. A modulon belüli hivatkozások ezért a megadott alapértékeket látják.

### 7. feladat – Típuskonverziók

**Cél:** explicit típuskonverziós függvények alkalmazása.

**Feladat:** hozz létre locals blokkot az alábbi értékekkel:
- a `"8080"` stringet alakítsd számmá;
- a `8080` számot alakítsd stringgé;
- a `["dev", "test", "dev"]` listát alakítsd setté.

Készíts outputot mindhárom eredményhez.

**Megoldás és indoklás:**

```hcl
locals {
  port_number = tonumber("8080")
  port_text   = tostring(8080)
  environments = toset(["dev", "test", "dev"])
}

output "port_number" {
  value = local.port_number
}

output "port_text" {
  value = local.port_text
}

output "unique_environments" {
  value = local.environments
}
```

A `tonumber` a számként értelmezhető stringet number értékké alakítja. A `tostring` a number értékből stringet készít. A `toset` eltávolítja a duplikált elemeket, és nem őrzi meg a lista eredeti sorrendjét.

### 8. feladat – Null és üres értékek

**Cél:** a null, az üres string és a nulla érték megkülönböztetése.

**Feladat:** deklarálj egy `description` nevű string változót null alapértékkel. Készíts további locals értékeket üres stringgel és nulla számmal. Készíts outputot mindhárom értékhez.

**Megoldás és indoklás:**

```hcl
variable "description" {
  type    = string
  default = null
}

locals {
  empty_text = ""
  zero_value = 0
}

output "description_value" {
  value = var.description
}

output "empty_text_value" {
  value = local.empty_text
}

output "zero_value" {
  value = local.zero_value
}
```

A `description` értéke null, vagyis nincs megadva szöveges érték. Az `empty_text` létező string, csak nulla karakter hosszú. A `zero_value` number típusú érték, amelynek numerikus értéke nulla. Ezek nem felcserélhetők.

### 9. feladat – Típusok ellenőrzése egy teljes konfigurációban

**Cél:** több összetett típus együttes használata és a konfiguráció ellenőrzése.

**Feladat:** készíts egy provider nélküli Terraform-konfigurációt az alábbi elemekkel:
- string típusú alkalmazásnév;
- list(string) típusú környezetlista;
- map(number) típusú környezetenkénti példányszám;
- object típusú alkalmazásbeállítás, amely egy nevet és egy bool engedélyezést tartalmaz.

Készíts outputokat az alkalmazás nevéhez, a környezetlista első eleméhez és az object engedélyezés mezőjéhez. Ezután futtasd a `terraform fmt`, `terraform init -backend=false` és `terraform validate` parancsokat.

**Megoldás és indoklás:**

A teljes `main.tf`:

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"
}

variable "application_name" {
  type    = string
  default = "inventory"
}

variable "environments" {
  type    = list(string)
  default = ["test", "production"]
}

variable "replicas_by_environment" {
  type = map(number)

  default = {
    test       = 1
    production = 3
  }
}

variable "application_settings" {
  type = object({
    name    = string
    enabled = bool
  })

  default = {
    name    = "inventory-api"
    enabled = true
  }
}

output "application_name" {
  value = var.application_name
}

output "first_environment" {
  value = var.environments[0]
}

output "application_enabled" {
  value = var.application_settings.enabled
}
```

A parancsok:

```bash
terraform fmt
terraform init -backend=false
terraform validate
```

A `fmt` egységesíti a HCL formázását. Az `init -backend=false` előkészíti a munkakönyvtárat backend inicializálása nélkül. Ebben a konfigurációban nincs provider és nincs resource, ezért a feladat nem hoz létre külső infrastruktúrát. A `validate` a konfiguráció szintaktikai és belső konzisztenciáját ellenőrzi.

A parancsok tényleges futtatása ebben a munkamenetben nem történt meg; a fenti lépések a saját Terraform-környezetedben hajthatók végre.

## 5.12. Összefoglalás

Ebben a fejezetben a Terraform alapvető és összetett adattípusaival ismerkedtél meg.

A legfontosabb tudnivalók:
- A `string`, `number` és `bool` primitív típusok.
- A `list(T)` rendezett, azonos típusú elemek sorozata.
- A `set(T)` egyedi elemek halmaza, amelynek nincs garantált sorrendje.
- A `map(T)` string kulcsokhoz rendel azonos típusú értékeket.
- Az `object({...})` névvel ellátott, akár eltérő típusú attribútumokat tartalmaz.
- A `tuple([...])` pozíció szerint meghatározott, akár eltérő típusú elemekből áll.
- A típuskorlátozás a modul bemeneteinek szerkezetét és elvárt típusát írja le.
- A Terraform bizonyos esetekben automatikusan konvertálja az értékeket; explicit konverzióhoz típuskonverziós függvények használhatók.
- Az `any` típushelyőrző, nem konkrét univerzális adattípus.
- A `null` nem azonos az üres stringgel, a nullával vagy az üres gyűjteménnyel.
- Az `optional(...)` egy object attribútum elhagyását és szükség esetén alapérték behelyettesítését teszi lehetővé.

### Tanulási ellenőrzőpont

A következő fejezet előtt ellenőrizd, hogy saját szavaiddal meg tudod-e válaszolni:

1. Mi a különbség a string, number és bool között?
2. Mikor választanál listát, setet vagy mapet?
3. Miben különbözik az object a tuple típustól?
4. Mit jelent a típuskorlátozás egy bemeneti változónál?
5. Milyen esetben történhet automatikus típuskonverzió?
6. Mire valók a `tonumber`, `tostring` és `toset` függvények?
7. Miért nem konkrét adattípus az `any`?
8. Miben különbözik a null az üres stringtől és a nulla számtól?
9. Hogyan működik az opcionális object attribútum alapértékkel?
10. Miért előnyös a modul bemeneteinél a pontos típuskorlátozás?

Ha ezekre válaszolni tudsz, és a gyakorlófeladatok konfigurációit önállóan el tudod készíteni, készen állsz a 6. fejezetre, amely a bemeneti változók deklarálását, értékadását és validálását tárgyalja részletesen.

## Hivatalos források és további olvasnivaló

A Terraform nyelvi elemei a Terraform verzióival együtt fejlődhetnek. A példák alkalmazásakor ellenőrizd a használt Terraform-verzió dokumentációját.

1. **Terraform típusok és értékek:** https://developer.hashicorp.com/terraform/language/expressions/types
2. **Típuskorlátozások, collection és structural típusok, any és optional attribútumok:** https://developer.hashicorp.com/terraform/language/expressions/type-constraints
3. **Típuskonverziós függvények:** https://developer.hashicorp.com/terraform/language/functions/convert
4. **Értékekre és változókra történő hivatkozások:** https://developer.hashicorp.com/terraform/language/expressions/references
5. **Kifejezések és literálok:** https://developer.hashicorp.com/terraform/language/expressions
