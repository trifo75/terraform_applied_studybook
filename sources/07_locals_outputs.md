# 7. Locals és Outputs – számított értékek és kimenetek

## A fejezet célja

A Terraform-konfigurációban gyakran ugyanazt az értéket több helyen is fel kell használni. Előfordul az is, hogy egy bemeneti változóból, más konfigurációs értékekből vagy erőforrás-attribútumokból új értéket kell képezni. A `locals` blokkban nevet adhatsz ezeknek a kifejezéseknek, az `output` blokkal pedig értékeket tehetsz elérhetővé a modulon kívül.

Ebben a fejezetben megismered a local value és az output szerepét, szintaxisát, hatókörét és egymáshoz való viszonyát. Megtanulod azt is, hogyan kérdezheted le a root module kimeneteit a Terraform CLI segítségével, és hogyan adhatod tovább egy child module eredményeit a hívó modulnak.

A fejezet végére képes leszel:
- felismerni, mikor érdemes local value-t használni;
- több kifejezést egy vagy több `locals` blokkban elnevezni;
- local value-ra a megfelelő `local.<név>` alakban hivatkozni;
- bemeneti változókból és más értékekből számított konfigurációt készíteni;
- outputokat deklarálni és azok értékét lekérdezni;
- megkülönböztetni a root module és a child module outputjainak szerepét;
- értelmezni az outputok típusát, érzékenységét és rövid életű jellegét;
- felismerni a locals és outputs használatának gyakori hibáit.

**Előfeltétel:** az 1–6. fejezetben megismert Terraform CLI-, HCL-, adattípus- és input variable-alapok. A gyakorlófeladatok többsége provider nélkül is kipróbálható, ezért felhőfiókra nincs szükség.

## 7.1. A local value szerepe

A local value (helyi érték) egy Terraform-kifejezés névvel ellátott eredménye. A `locals` blokkban definiálod, majd a modulon belül a `local.<név>` alakban hivatkozol rá.

A `locals` belső, konfiguráción belüli értékek definiálására és újrafelhasználására szolgál. A local value nem bemeneti paraméter: a modul használója nem ad neki közvetlenül értéket a `-var` kapcsolóval vagy tfvars fájlban. A Terraform a konfigurációban megadott kifejezésből számítja ki. A local value önmagában nem kerül külön bejegyzésként a state-be. Ha azonban egy resource attribútumának vagy egy root module outputnak az értékét határozza meg, az így felhasznált eredmény megjelenhet a state-ben az adott resource vagy output részeként.

Például:

```hcl
variable "project_name" {
  type    = string
  default = "inventory"
}

variable "environment" {
  type    = string
  default = "dev"
}

locals {
  name_prefix = "${var.project_name}-${var.environment}"
}

output "name_prefix" {
  value = local.name_prefix
}
```

A `local.name_prefix` értéke a két bemeneti változó alapján áll elő. A `local` hivatkozási előtag egyes számú, noha a definíciós blokk neve `locals`.

A local value akkor hasznos, ha:
- ugyanazt a kifejezést több helyen használod;
- egy összetett kifejezésnek beszédes nevet szeretnél adni;
- közös címkéket, névprefixeket vagy beállításokat állítasz össze;
- egy hosszabb kifejezést kisebb, könnyebben áttekinthető részekre bontasz.

Nem érdemes minden egyszerű értéket localba tenni. A túl sok, egymásra épülő local megnehezíti annak követését, hogy egy érték honnan származik. Csak akkor vezess be local value-t, ha az javítja az olvashatóságot vagy megszünteti az ismétlést.

## 7.2. A locals blokk szintaxisa

A `locals` blokkban nem deklarálsz külön típust a local value-khoz. A Terraform a hozzárendelt kifejezés kiértékelésekor meghatározza az eredmény típusát. Ez eltér az input variable-öktől, amelyeknél a `type` argumentummal megadhatod az elvárt típuskorlátozást. A local value típusa a későbbi felhasználáskor is számít: a Terraform ellenőrzi, hogy az érték megfelel-e az adott helyen elvárt típusnak.

A `locals` blokkban egy vagy több név–kifejezés hozzárendelést adhatsz meg:

```hcl
locals {
  application_name = "catalog"
  environment      = "test"
  instance_count   = 2
}
```

A bal oldalon a local value neve, a jobb oldalon az értékét meghatározó Terraform-kifejezés áll. A név érvényes HCL-azonosító legyen. Egy modulon belül ugyanazt a local nevet csak egyszer definiáld.

Egy modulban több `locals` blokk is lehet. A Terraform ezeket úgy kezeli, mintha a bennük szereplő hozzárendelések egyetlen közös blokkban lennének:

```hcl
locals {
  application_name = "catalog"
}

locals {
  environment = "test"
  name_prefix = "${local.application_name}-${local.environment}"
}
```

A második blokk hivatkozhat az elsőben definiált localra. A blokkok fájlbeli sorrendje nem végrehajtási sorrend: a Terraform a kifejezések közötti hivatkozások alapján állapítja meg a függőségeket.

### 7.2.1. Milyen kifejezést rendelhetsz egy localhoz?

A local value jobb oldalán bármely érvényes Terraform-kifejezés szerepelhet. Hivatkozhatsz többek között:
- input variable értékére, például `var.environment`;
- másik local value-ra, például `local.name_prefix`;
- resource attribútumára;
- data source attribútumára;
- függvény eredményére;
- literálra vagy összetett értékre, például listára, mapre vagy objectre.

Példák:

```hcl
variable "project_name" {
  type    = string
  default = "inventory"
}

variable "environment" {
  type    = string
  default = "test"
}

variable "extra_tags" {
  type    = map(string)
  default = {}
}

locals {
  name_prefix = "${var.project_name}-${var.environment}"

  common_tags = merge(
    {
      Project     = var.project_name
      Environment = var.environment
      ManagedBy   = "Terraform"
    },
    var.extra_tags
  )

  is_production = var.environment == "prod"
  tag_count     = length(local.common_tags)
}
```

A `name_prefix` két változóból állít elő egy nevet. A `common_tags` a `merge` függvénnyel egyesíti az alapértelmezett címkéket a felhasználó által megadottakkal. Ha azonos kulcs szerepel mindkét mapben, a későbbi argumentumban megadott érték érvényesül. A `is_production` logikai értéket számít, a `tag_count` pedig a címkék számát adja vissza.

A példában használt `merge` és `length` függvényeket a későbbi, beépített függvényekről szóló fejezetben részletesen is megismered. Itt a locals működésének bemutatása a cél.

### 7.2.2. Local value-k hatóköre

A local value csak abban a modulban érhető el, amelyben definiáltad. Egy másik modul nem hivatkozhat közvetlenül az első modul `local` értékeire.

Ha egy child module-nak szüksége van egy local value-ra, a hívó modul a `module` blokk megfelelő bemeneti argumentumán keresztül adja át:

```hcl
locals {
  deployment_name = "catalog-test"
}

module "application" {
  source = "./modules/application"

  name = local.deployment_name
}
```

A child module-ban ehhez a `name` nevű input variable-t kell deklarálni. A local value tehát a hívó modul belső értéke marad; a modulhatáron az input variable adja át az értéket.

## 7.3. Local value-k használata a konfigurációban

A locals leggyakoribb felhasználása a nevek, címkék és ismétlődő beállítások összeállítása.

### 7.3.1. Névprefix kialakítása

```hcl
variable "project_name" {
  type    = string
  default = "billing"
}

variable "environment" {
  type    = string
  default = "dev"
}

locals {
  name_prefix = "${var.project_name}-${var.environment}"
  bucket_name = "${local.name_prefix}-artifacts"
  log_name    = "${local.name_prefix}-logs"
}

output "resource_names" {
  value = {
    prefix = local.name_prefix
    bucket = local.bucket_name
    logs   = local.log_name
  }
}
```

A `name_prefix` egyszer állítja össze a projekt és a környezet nevét. A többi local erre épül, ezért a névképzés szabályát egyetlen helyen kell módosítani. A példa csak string kifejezéseket értékel ki; önmagában nem hoz létre bucketet vagy más infrastruktúrát.

### 7.3.2. Közös címkék összeállítása

```hcl
variable "project_name" {
  type    = string
  default = "billing"
}

variable "environment" {
  type    = string
  default = "dev"
}

variable "owner" {
  type    = string
  default = "platform-team"
}

variable "extra_tags" {
  type    = map(string)
  default = {}
}

locals {
  common_tags = merge(
    {
      Project     = var.project_name
      Environment = var.environment
      Owner       = var.owner
      ManagedBy   = "Terraform"
    },
    var.extra_tags
  )
}
```

A `local.common_tags` egy `map(string)` érték. Az olyan providerek, amelyek támogatják a címkézést, ezt az értéket több erőforrásnál is felhasználhatják:

```hcl
# Szemléltető részlet: a tags argumentumot az adott provider
# és resource támogatása szerint kell használni.
#
# resource "example_resource" "main" {
#   name = local.name_prefix
#   tags = local.common_tags
# }
```

A `tags` argumentum nem Terraform Core-nyelvi elem, hanem az adott resource provider-sémájának része. Mindig ellenőrizd az adott provider dokumentációjában, hogy a resource támogatja-e, és milyen típusú értéket vár.

## 7.4. Mi az output?

Az output (kimenet) egy modul által közzétett érték. A modul szerzője az `output` blokkal határozza meg, mely értékek legyenek elérhetők a modulon kívül. Az output tehát a modul kimeneti felületének része, nem pedig egy resource attribútumának másik neve.

Az output értékét bármely érvényes Terraform-kifejezés meghatározhatja: származhat például input variable-ből, local value-ból vagy resource attribútumából. A resource attribútum az adott resource-hoz tartozó adat; az output ezzel szemben ezt vagy más értéket névvel ellátva teszi közzé a modul használója számára. Egy output ezért akár több értékből összeállított object vagy más összetett érték is lehet.

Az outputnak több szerepe van:
- a root module értékeit a Terraform CLI segítségével le lehet kérdezni;
- a child module értékeit a hívó modul felhasználhatja;
- egy másik Terraform-konfiguráció a remote state mechanizmuson keresztül hozzáférhet a root module közzétett outputjaihoz;
- automatizálási folyamatok feldolgozhatják a kimeneteket.

Az output nem hoz létre és nem módosít infrastruktúrát. Egy már kiszámítható értéket tesz hozzáférhetővé. Az output értéke származhat local value-ból, input variable-ből, resource vagy data source attribútumából, függvényből, illetve más érvényes Terraform-kifejezésből.

Alap példa:

```hcl
variable "environment" {
  type    = string
  default = "test"
}

locals {
  deployment_name = "catalog-${var.environment}"
}

output "deployment_name" {
  description = "A telepítés összeállított neve."
  value       = local.deployment_name
}
```

A `deployment_name` output a `local.deployment_name` értékét teszi elérhetővé. A `description` dokumentálja, mit jelent a kimenet; nem változtatja meg az értékét.

## 7.5. Az output blokk felépítése

Az outputot az `output` blokkal deklarálod. A blokk címkéje az output neve:

```hcl
output "deployment_name" {
  description = "A telepítés neve."
  value       = local.deployment_name
}
```

A legfontosabb argumentumok:

| Argumentum | Szerep | Kötelező? |
|---|---|---|
| `value` | A közzétett értéket meghatározó kifejezés | Igen |
| `description` | Az output jelentését írja le | Nem |
| `sensitive` | Érzékenynek jelöli az outputot | Nem |
| `depends_on` | Kifejezett függőséget ad meg | Nem |
| `precondition` | Az output értékére vonatkozó előfeltételt ellenőriz | Nem |
| `ephemeral` | Meghatározott feltételekkel kihagyja az outputot a state- és plan-fájlból | Nem, Terraform 1.10-től |

A fejezet a leggyakrabban használt argumentumokra összpontosít. A verziófüggő lehetőségeket külön jelöljük.

### 7.5.1. value és description

A `value` argumentum határozza meg az output értékét. Bármely érvényes Terraform-kifejezés szerepelhet benne:

```hcl
output "project_name" {
  description = "A projekt neve."
  value       = var.project_name
}

output "common_tags" {
  description = "A modul által használt közös címkék."
  value       = local.common_tags
}
```

Az output neve a modulon belül legyen egyedi. Olyan nevet válassz, amelyből a modul használója következtetni tud az érték jelentésére. A `description` különösen hasznos újrafelhasználható moduloknál, mert a hívó félnek nem kell a modul teljes forráskódját átnéznie ahhoz, hogy megértse a kimenetet.

### 7.5.2. Output összetett értékkel

Az output nem csak string lehet. Listát, mapet vagy objectet is közzétehetsz:

```hcl
locals {
  application_info = {
    name        = "catalog"
    environment = "test"
    port        = 8080
    enabled     = true
  }
}

output "application_info" {
  description = "Az alkalmazás összefoglaló konfigurációja."
  value       = local.application_info
}
```

Az output megőrzi a kifejezés típusát és szerkezetét. Összetett értékek automatizált feldolgozásához általában a `terraform output -json` a megfelelő választás.

## 7.6. Root module és child module outputjai

Az output jelentése attól is függ, hogy root module-ban vagy child module-ban deklaráltad.

### 7.6.1. Root module output

A root module outputjai a Terraform CLI számára hozzáférhetők. Sikeres `terraform apply` után a Terraform az aktuális root module outputértékeket a state-ben tárolja, és a CLI-n keresztül lekérdezheted őket. A child module outputjai ezzel szemben a hívó modul kifejezéseiben használhatók fel; önálló, futások között megőrzött state-outputként nem tárolódnak. Ha a root module egy child module outputját továbbadja egy saját outputban, akkor a továbbadott érték root module outputként már bekerül a state-be.

```hcl
locals {
  service_name = "catalog-test"
  service_port = 8080
}

output "service_name" {
  description = "A szolgáltatás neve."
  value       = local.service_name
}

output "service_port" {
  description = "A szolgáltatás portja."
  value       = local.service_port
}
```

Egy provider és resource nélküli konfigurációban is lehetnek outputok. Ilyenkor a Terraform ki tudja számítani az értékeket, de a tartósan lekérdezhető root outputokhoz a konfigurációt alkalmazni kell, hogy az értékek bekerüljenek az aktuális state snapshotba.

### 7.6.2. Child module output

A child module outputja a hívó modul számára teszi elérhetővé az értéket. A hívó modul a `module.<modulnév>.<outputnév>` alakban hivatkozik rá.

Példa könyvtárszerkezet:

```text
project/
├── main.tf
└── modules/
    └── app/
        ├── main.tf
        └── outputs.tf
```

A child module, a `modules/app/outputs.tf` fájlban:

```hcl
locals {
  app_name = "catalog"
}

output "application_name" {
  description = "Az alkalmazás neve."
  value       = local.app_name
}

output "endpoint" {
  description = "Az alkalmazás végpontja."
  value       = "https://example.invalid"
}
```

A root module, a `main.tf` fájlban:

```hcl
module "app" {
  source = "./modules/app"
}

output "application_name" {
  description = "Az alkalmazás neve a child module-ból."
  value       = module.app.application_name
}

output "application_endpoint" {
  description = "Az alkalmazás végpontja a child module-ból."
  value       = module.app.endpoint
}
```

A child module outputja nem jelenik meg automatikusan a root module `terraform output` listájában. Ha a root modulból is le szeretnéd kérdezni, deklarálj egy root outputot, amely a child module outputjára hivatkozik. A root output neve eltérhet a child output nevétől.

A child module outputja a hívó modul konfigurációjában más kifejezésekhez is felhasználható, nem csak újabb outputban:

```hcl
module "app" {
  source = "./modules/app"
}

locals {
  deployment_summary = {
    name     = module.app.application_name
    endpoint = module.app.endpoint
  }
}
```

## 7.7. Outputok lekérdezése a Terraform CLI segítségével

A `terraform output` parancs az aktuális state-ben tárolt root module outputokat jeleníti meg. Nem futtat új tervet, és nem alkalmazza a konfigurációt.

Alap használat:

```bash
terraform output
```

Egyetlen output lekérdezése:

```bash
terraform output service_name
```

A parancs csak a root module outputjait jeleníti meg. Child module outputjához a root modulban külön outputot kell definiálni, ahogy a 7.6.2. pontban láttad.

### 7.7.1. Géppel feldolgozható JSON

A `-json` kapcsoló géppel feldolgozható JSON-kimenetet ad:

```bash
terraform output -json
```

Ezt például CI/CD-folyamatok vagy más automatizálási eszközök dolgozhatják fel. A JSON-kimenet az output értéke mellett olyan metaadatokat is tartalmaz, mint a típus és az érzékenységi jelölés.

**Biztonsági figyelmeztetés:** a `-json` kimenet a sensitive outputok tényleges értékét is tartalmazza. A JSON-fájlt vagy naplót ezért ugyanúgy védd, mint a state-et. Ne irányítsd ellenőrizetlenül nyilvános naplóba vagy CI-artifactba.

### 7.7.2. Egyszerű érték kiírása a -raw kapcsolóval

A `-raw` a megadott output értékét közvetlenül, extra formázás nélkül írja ki:

```bash
terraform output -raw service_name
```

A `-raw` csak string, number és bool típusú értékeknél használható. Összetett értékekhez a `-json` kapcsolót használd.

A `-raw` és a `-json` kapcsolóval a sensitive értékek is olvasható formában jelennek meg. A sensitive jelölés tehát nem akadályozza meg, hogy a felhasználó vagy egy automatizálás explicit módon lekérje az értéket.

### 7.7.3. Miért nem jelenik meg az output?

A `terraform output` a state-ben tárolt root outputokat olvassa. Ha a konfigurációban új outputot definiáltál, de még nem alkalmaztad a konfigurációt, az új érték nem feltétlenül szerepel az aktuális state snapshotban.

Ilyenkor:
1. ellenőrizd a konfigurációt a `terraform validate` paranccsal;
2. nézd át a `terraform plan` eredményét;
3. alkalmazd a konfigurációt, ha a terv megfelel a szándékodnak;
4. futtasd újra a `terraform output` parancsot.

A `terraform plan` során egy output értéke még lehet ismeretlen, ha olyan erőforrás-attribútumtól függ, amelyet csak az apply során tud meghatározni a provider. Ilyenkor a terv az értéket `(known after apply)` jelöléssel mutathatja.

## 7.8. Sensitive outputok

Az output blokkban a `sensitive = true` jelöléssel jelezheted, hogy az érték bizalmas:

```hcl
output "database_password" {
  description = "Az adatbázis jelszava."
  value       = var.database_password
  sensitive   = true
}
```

A sensitive output értékét a Terraform a szokásos CLI- és HCP Terraform-felületeken elrejti. A jelölés nem titkosítás, és nem akadályozza meg az érték state-ben való tárolását. Aki hozzáfér a state-hez vagy explicit módon sensitive értéket kér le, az megismerheti azt.

A következő parancsok a sensitive értékeket is megjelenítik:

```bash
terraform output -json
terraform output -raw database_password
terraform output database_password
```

A sima `terraform output` összesítő nézetében a sensitive érték rejtve marad, de a név szerinti lekérdezés és a gépi kimeneti formátum felfedi. Ezért:
- ne kérj le titkos outputot olyan terminálon, amelyet más is lát;
- ne mentsd a JSON-kimenetet védetlen fájlba;
- korlátozd a state hozzáférését;
- titokhoz csak akkor készíts outputot, ha arra valóban szükség van.

A `sensitive` jelölés részletesebb működését és korlátait az 6. fejezet mutatta be.

## 7.9. Ephemeral outputok

A Terraform 1.10.0-tól a child module output blokkjában használható az `ephemeral = true` argumentum. Az ephemeral output értéke futás közben továbbadható a megfelelő ephemeral kontextusokba, de nem kerül a state- és plan-fájlba.

Példa child module-ban:

```hcl
variable "session_token" {
  type      = string
  sensitive = true
  ephemeral = true
}

output "session_token" {
  value     = var.session_token
  sensitive = true
  ephemeral = true
}
```

Ez a példa egy rövid életű, érzékeny érték továbbadását szemlélteti. Az ephemeral output csak child module-ban használható; root module outputként nem készíthetsz vele tetszőleges, state-ből lekérdezhető kimenetet. Az érték csak olyan helyen használható tovább, amely támogatja az ephemeral adatokat.

A `sensitive` és az `ephemeral` eltérő célt szolgál:
- a `sensitive` elrejti az értéket a szokásos megjelenítésből, de az érték state-be kerülhet;
- az `ephemeral` a támogatott kontextusokban megakadályozza, hogy az érték a state- vagy plan-fájlba kerüljön;
- a két argumentum együtt is használható, ha az értéket el kell rejteni, és a tartós tárolását is el kell kerülni.

Az ephemeral használatának szigorú kontextusbeli korlátai vannak. A részletes szabályokat mindig a használt Terraform-verzió hivatalos dokumentációjában ellenőrizd.

## 7.10. Függőségek és ellenőrzési feltételek outputoknál

Az output értéke általában automatikus függőséget hoz létre. Ha az output például egy resource attribútumára hivatkozik, a Terraform tudja, hogy az output kiszámításához szüksége van az adott resource eredményére.

```hcl
output "file_path" {
  value = local_file.report.filename
}
```

A példában a `file_path` output a `local_file.report` resource attribútumát használja. A Terraform a hivatkozásból felismeri a függőséget.

### 7.10.1. depends_on

Az output blokkban a `depends_on` argumentummal kifejezett függőséget is megadhatsz. Erre ritkán van szükség; csak akkor használd, ha a kifejezésekből nem állapítható meg a szükséges sorrend.

```hcl
output "application_status" {
  value = "configured"

  depends_on = [
    null_resource.initialization
  ]
}
```

Ez csak szemléltető példa: a `null_resource` használatához megfelelő provider szükséges. A `depends_on` nem helyettesíti a valódi adatkapcsolatot. Ha az outputnak egy resource konkrét attribútumára van szüksége, közvetlenül arra az attribútumra hivatkozz.

### 7.10.2. precondition

Az output blokkban `precondition` ellenőrzést adhatsz meg. Ezzel az output kiszámítása előtt ellenőrizheted a szükséges feltételt:

```hcl
output "service_port" {
  value = var.service_port

  precondition {
    condition     = var.service_port >= 1 && var.service_port <= 65535
    error_message = "A service_port értékének 1 és 65535 közé kell esnie."
  }
}
```

A `precondition` azt ellenőrzi, hogy teljesülnek-e az output értékének kiértékeléséhez szükséges feltételek. Egyszerű bemeneti szabályoknál a változó `validation` blokkja általában egyértelműbb; output-előfeltételt akkor használj, ha a szabály kifejezetten a közzétett eredmény előállításához kapcsolódik.

## 7.11. A variable, locals, resource és output összehasonlítása

A négy elem különböző szerepet tölt be a Terraform-konfigurációban. A különbség megértéséhez érdemes együtt áttekinteni, honnan származik az értékük, mire használjuk őket, és hogyan kapcsolódnak a state-hez.

| Elem | Szerepe | Az érték eredete | State-ben való megjelenése |
|---|---|---|---|
| `variable` | A modul bemeneti paramétere | Külső értékforrás, vagy a `default` argumentum | A deklaráció és a változó önmagában nem state-objektum. Az érték sem kerül be automatikusan; a belőle származó, state-ben tárolt resource-attribútum vagy root output jelenhet meg a state-ben, ha a konfiguráció felhasználja. |
| `locals` | Belső, konfiguráción belüli érték definiálása és újrafelhasználása | Terraform-kifejezés kiértékelésének eredménye | A local value önmagában nem kerül a state-be. A belőle származó resource-attribútum vagy root output viszont tárolódhat. |
| `resource` | Egy kezelt objektum életciklusának kezelése | A konfiguráció argumentumai és a provider által szolgáltatott attribútumok | A resource-példány és a Terraform működéséhez szükséges attribútumai a state részei. |
| `output` | A modul által közzétett kimeneti érték | Bármely érvényes Terraform-kifejezés, például variable, local vagy resource attribútum | A root module outputértékei a state-ben tárolódnak. A child module outputjai a hívó modulban használhatók fel, de önálló, tartós outputként nem tárolódnak. Az ephemeral output kivétel. |

A táblázatból két fontos következtetés adódik:

- A `variable` és a `locals` nem erőforrások, ezért nincs saját resource-példányuk a state-ben. Attól, hogy egy kifejezés ezekre hivatkozik, maga a változó vagy local még nem válik külön state-objektummá.
- Az `output` nem a resource attribútumának másik neve. A resource attribútum az erőforrás adata; az output egy modul által közzétett, névvel ellátott érték, amely akár egy resource attribútumából is származhat.

A `sensitive` jelölés nem akadályozza meg az érték state-be kerülését. Az `ephemeral` megfelelő használata viszont lehetővé teszi, hogy az arra jogosult értékek kimaradjanak a state- és plan-fájlokból.

Ne hozz létre outputot minden localhoz. Csak azokat az értékeket tedd közzé, amelyekre a modul használójának ténylegesen szüksége van. Ugyanígy ne használj localt pusztán azért, hogy egy egyszer használt, magától értetődő kifejezést külön névvel láss el.

## 7.12. Gyakori hibák és javításuk

| Hiba | Ok | Javítás |
|---|---|---|
| `local.<név>` helyett `locals.<név>` szerepel | A definíciós blokk és a hivatkozási előtag neve eltér | Hivatkozáskor mindig az egyes számú `local` előtagot használd |
| Egy modul nem éri el egy másik modul local értékét | A local value hatóköre modulon belüli | Add át az értéket input variable-en keresztül |
| Két azonos nevű local szerepel | Egy modulon belül a local neveknek egyedinek kell lenniük | Adj különböző, jelentéses neveket |
| Az output nem látható a CLI-ban | Az output még nincs az aktuális state snapshotban, vagy child module-ban definiáltad root továbbadás nélkül | Alkalmazd a konfigurációt, illetve készíts root outputot |
| A child module outputjára hibásan hivatkozol | Nem a `module.<név>.<output>` alakot használod | Ellenőrizd a modulblokk nevét és a child output nevét |
| A `terraform output -json` titkot jelenít meg | A JSON mód nem rejti el a sensitive értéket | A kimenetet kezeld érzékeny adatként |
| Összetett outputot `-raw` kapcsolóval kérdezel le | A `-raw` csak string, number és bool értéket támogat | Használj `-json` formátumot |
| A local túl sok köztes értéket vezet be | A túlzott absztrakció nehezíti a kifejezés követését | Csak az ismétlődő vagy összetett kifejezéseket nevezd el |
| Az output értéke apply előtt ismeretlen | Az érték olyan resource attribútumtól függ, amely csak apply során állapítható meg | A planben fogadd el a `known after apply` állapotot, majd apply után kérdezd le |

## 7.13. Gyakorlófeladatok és teljes megoldások

A feladatok provider nélküli Terraform-konfigurációkkal dolgoznak. Nem hoznak létre felhőerőforrást. Az első feladat előtt készíts külön munkakönyvtárat, és minden feladatot külön alkönyvtárban oldj meg, vagy a következő feladat előtt cseréld le az előző konfiguráció fájljait. Így nem keverednek az azonos nevű változó- és outputdeklarációk.

Ahol a feladat CLI-ellenőrzést kér, az első futtatás előtt inicializáld a munkakönyvtárat:

```bash
terraform init -backend=false
```

A konfigurációkban a `terraform apply` nem hoz létre külső infrastruktúrát, mert nem tartalmaznak providert vagy resource blokkot. A state fájl ettől még létrejön, ezért ne töltsd fel automatikusan nyilvános repositoryba.

### 1. feladat – Névprefix képzése

**Cél:** két bemeneti változó összefűzése local value segítségével.

**Feladat:** deklaráld a `project_name` és `environment` string változókat, mindkettő kapjon alapértéket. A `locals` blokkban készíts `name_prefix` nevű localt a két értékből. Készíts root outputot, amely megjeleníti a prefixet.

**Megoldás és indoklás:**

A `main.tf`:

```hcl
variable "project_name" {
  type    = string
  default = "inventory"
}

variable "environment" {
  type    = string
  default = "test"
}

locals {
  name_prefix = "${var.project_name}-${var.environment}"
}

output "name_prefix" {
  value = local.name_prefix
}
```

Ellenőrzés:

```bash
terraform init -backend=false
terraform apply
terraform output name_prefix
```

A várt érték `inventory-test`. A két input variable adja a bemenetet, a local összeállítja a közös nevet, az output pedig közzéteszi azt.

### 2. feladat – Közös címkék létrehozása

**Cél:** map típusú local value összeállítása és közzététele.

**Feladat:** deklaráld a `project`, `environment` és `owner` string változókat. Hozz létre `common_tags` localt, amely mindhárom értéket, valamint a `ManagedBy = "Terraform"` címkét tartalmazza. Készíts outputot a teljes maphez.

**Megoldás és indoklás:**

```hcl
variable "project" {
  type    = string
  default = "catalog"
}

variable "environment" {
  type    = string
  default = "dev"
}

variable "owner" {
  type    = string
  default = "platform"
}

locals {
  common_tags = {
    Project     = var.project
    Environment = var.environment
    Owner       = var.owner
    ManagedBy   = "Terraform"
  }
}

output "common_tags" {
  value = local.common_tags
}
```

A `common_tags` mapként tárolja az összetartozó címkéket. Az output a teljes mapet teszi elérhetővé. Mivel az output összetett típusú, lekérdezéséhez használd a `terraform output common_tags` vagy a `terraform output -json` parancsot.

### 3. feladat – Feltételes local value

**Cél:** logikai kifejezés eredményének elnevezése.

**Feladat:** deklaráld az `environment` string változót `"dev"` alapértékkel. Készíts `is_production` localt, amely akkor igaz, ha az environment értéke `"prod"`. Készíts outputot a logikai értékhez.

**Megoldás és indoklás:**

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  is_production = var.environment == "prod"
}

output "is_production" {
  value = local.is_production
}
```

A `==` összehasonlító operátor logikai eredményt ad. Ha a változó értéke `prod`, a local értéke `true`; más értéknél `false`. Próbáld ki a `terraform apply -var="environment=prod"` paranccsal is.

### 4. feladat – Több locals blokk használata

**Cél:** több locals blokk és a local értékek közötti hivatkozás megértése.

**Feladat:** az első `locals` blokkban definiáld az `application_name` értéket. Egy második `locals` blokkban készíts `deployment_name` localt, amely az alkalmazás nevéből és a `environment` változóból áll. Készíts outputot a deployment névhez.

**Megoldás és indoklás:**

```hcl
variable "environment" {
  type    = string
  default = "test"
}

locals {
  application_name = "catalog"
}

locals {
  deployment_name = "${local.application_name}-${var.environment}"
}

output "deployment_name" {
  value = local.deployment_name
}
```

A Terraform a modul összes locals blokkját közös névtérként kezeli. A második blokk ezért hivatkozhat az első blokkban definiált localra. A blokkfájlok sorrendje nem imperatív végrehajtási sorrend.

### 5. feladat – Összetett output létrehozása

**Cél:** object típusú eredmény összeállítása és közzététele.

**Feladat:** deklaráld az `application_name`, `environment` és `replica_count` változókat. Készíts `application_info` nevű local objectet, amely mindhárom értéket tartalmazza. Készíts outputot az objecthez.

**Megoldás és indoklás:**

```hcl
variable "application_name" {
  type    = string
  default = "catalog"
}

variable "environment" {
  type    = string
  default = "test"
}

variable "replica_count" {
  type    = number
  default = 2
}

locals {
  application_info = {
    name          = var.application_name
    environment   = var.environment
    replica_count = var.replica_count
  }
}

output "application_info" {
  description = "Az alkalmazás konfigurációjának összefoglalója."
  value       = local.application_info
}
```

Az object három attribútumot tartalmaz. A `terraform output application_info` ember által olvasható formában jeleníti meg, a `terraform output -json` pedig automatizálás számára feldolgozható JSON-t ad.

### 6. feladat – Child module output továbbadása

**Cél:** child module outputjának elérése a root module-ból.

**Feladat:** készíts `modules/app` könyvtárat. A child module-ban deklarálj egy `application_name` localt, és készíts belőle `name` outputot. A root module hívja meg a child modult, majd egy root outputban adja tovább a child output értékét.

**Megoldás és indoklás:**

A `modules/app/outputs.tf`:

```hcl
locals {
  application_name = "catalog"
}

output "name" {
  description = "Az alkalmazás neve."
  value       = local.application_name
}
```

A root module `main.tf` fájlja:

```hcl
module "app" {
  source = "./modules/app"
}

output "application_name" {
  value = module.app.name
}
```

A `module.app.name` hivatkozás a `module` blokk címkéjét és a child module output nevét használja. A child output önmagában nem jelenik meg a root CLI-kimenetben; a root output teszi azt elérhetővé a `terraform output` számára.

Ellenőrzés:

```bash
terraform init -backend=false
terraform apply
terraform output application_name
```

A várt érték `catalog`.

### 7. feladat – Sensitive output kezelése

**Cél:** érzékeny output jelölése és a lekérdezés biztonsági következményeinek megértése.

**Feladat:** deklarálj `api_token` nevű string változót `sensitive = true` beállítással. Készíts belőle sensitive outputot. A teszteléshez kizárólag kitalált értéket használj.

**Megoldás és indoklás:**

```hcl
variable "api_token" {
  type      = string
  sensitive = true
}

output "api_token" {
  value     = var.api_token
  sensitive = true
}
```

Tesztelés:

```bash
terraform apply -var="api_token=not-a-real-token"
terraform output
```

Az összesítő outputnézet a sensitive értéket elrejti. Az alábbi parancsok azonban felfedik:

```bash
terraform output api_token
terraform output -json
```

Ezért a példában szereplő tesztértéket ne cseréld valódi tokenre, és a JSON-kimenetet is kezeld érzékeny adatként. A sensitive jelölés nem titkosítja a state-et.

### 8. feladat – Output lekérdezése JSON és raw formátumban

**Cél:** a CLI-kimeneti formátumok kiválasztása az érték típusa szerint.

**Feladat:** készíts egy string típusú `service_name` outputot és egy object típusú `service_info` outputot. Alkalmazd a konfigurációt, majd kérdezd le a stringet raw formátumban, az objectet JSON-ként.

**Megoldás és indoklás:**

```hcl
locals {
  service_name = "catalog-test"

  service_info = {
    name        = local.service_name
    environment = "test"
    port        = 8080
  }
}

output "service_name" {
  value = local.service_name
}

output "service_info" {
  value = local.service_info
}
```

Parancsok:

```bash
terraform init -backend=false
terraform apply
terraform output -raw service_name
terraform output -json service_info
```

A `-raw` egyszerű, stringgé alakítható értéket ír ki közvetlenül. Az object összetett típus, ezért a `-json` kapcsolóval kérdezhető le géppel feldolgozható formában.

### 9. feladat – Összetett modulbelső és tiszta kimeneti felület

**Cél:** input variable, locals és outputs együttes használata egy áttekinthető modulban.

**Feladat:** készíts provider nélküli konfigurációt a következő bemenetekkel:
- `project_name`: kötelező string;
- `environment`: string, alapértéke `"test"`;
- `owner`: string, alapértéke `"platform"`;
- `extra_tags`: `map(string)`, alapértéke üres map.

A locals blokk állítsa elő a `name_prefix` értéket, valamint a `common_tags` mapet. Készíts két outputot: az egyik a névprefixet, a másik a címkéket tegye közzé. A feladat végén alkalmazd a konfigurációt tfvars fájllal megadott projekt névvel.

**Megoldás és indoklás:**

A `main.tf`:

```hcl
variable "project_name" {
  description = "A projekt neve."
  type        = string
}

variable "environment" {
  description = "A célkörnyezet."
  type        = string
  default     = "test"
}

variable "owner" {
  description = "A projekt felelőse."
  type        = string
  default     = "platform"
}

variable "extra_tags" {
  description = "További, felhasználó által megadott címkék."
  type        = map(string)
  default     = {}
}

locals {
  name_prefix = "${var.project_name}-${var.environment}"

  common_tags = merge(
    {
      Project     = var.project_name
      Environment = var.environment
      Owner       = var.owner
      ManagedBy   = "Terraform"
    },
    var.extra_tags
  )
}

output "name_prefix" {
  description = "A projekt és a környezet összeállított neve."
  value       = local.name_prefix
}

output "common_tags" {
  description = "A modul által összeállított címkék."
  value       = local.common_tags
}
```

A `test.tfvars`:

```hcl
project_name = "inventory"

extra_tags = {
  CostCenter = "CC-104"
  Team       = "platform"
}
```

Ellenőrző parancsok:

```bash
terraform fmt
terraform init -backend=false
terraform validate
terraform plan -var-file="test.tfvars"
terraform apply -var-file="test.tfvars"
terraform output
terraform output -json common_tags
```

A `name_prefix` értéke `inventory-test`. A `common_tags` tartalmazza az alapcímkéket és az `extra_tags` map elemeit. Azonos kulcs esetén az `extra_tags` értéke írja felül az alapértéket, mert a `merge` hívásban ez a második map.

A konfiguráció nem tartalmaz providert vagy resource blokkot, ezért nem hoz létre külső infrastruktúrát. A Terraform CLI-parancsokat ebben a munkamenetben nem futtattam le; a fenti ellenőrzéseket a saját környezetedben végezheted el.

## 7.14. Összefoglalás

A local value és az output két különböző feladatot lát el. A `locals` blokkban a modulon belül újrahasznosítható, névvel ellátott kifejezéseket definiálsz. Az `output` blokkban azokat az értékeket teszed közzé, amelyekre a root module felhasználójának, a hívó modulnak vagy egy automatizálási folyamatnak szüksége van.

A fejezet legfontosabb tanulságai:
- A local value-t a `locals` blokkban definiálod, és `local.<név>` alakban használod.
- Egy modulban több `locals` blokk is lehet; a Terraform ezeket közös névtérként kezeli.
- A local value bármely érvényes Terraform-kifejezés eredménye lehet.
- A local value hatóköre a modult nem lépi át; másik modulnak input variable-en keresztül adhatod át.
- Az output a modul által közzétett értéket határozza meg.
- A child module outputjára a hívó modul a `module.<modulnév>.<outputnév>` alakban hivatkozik.
- A root module `terraform output` parancsával kérdezhetők le az aktuális state-ben tárolt root outputok.
- A `-json` összetett értékek és automatizálás esetén hasznos; a `-raw` egyszerű string, number és bool értékekhez való.
- A sensitive output szokásos megjelenítésben rejtett, de a state-ben tárolódhat, és explicit lekérdezéssel megjeleníthető.
- Az ephemeral child module output Terraform 1.10.0-tól érhető el, és a támogatott kontextusokban nem kerül state- vagy plan-fájlba.

### Tanulási ellenőrzőpont

A következő fejezet előtt ellenőrizd, hogy meg tudod-e válaszolni:

1. Mi a különbség az input variable és a local value között?
2. Miért egyes számú a local hivatkozási előtag, ha a blokk neve `locals`?
3. Lehet-e egy modulban több `locals` blokk?
4. Milyen Terraform-kifejezésekből készülhet local value?
5. Hozzáférhet-e egy child module a hívó modul local értékeihez közvetlenül?
6. Mi az output szerepe?
7. Hogyan hivatkozik a root module egy child module outputjára?
8. Miért nem jelenik meg automatikusan a child module outputja a root `terraform output` parancsában?
9. Mi a különbség a `terraform output -json` és a `terraform output -raw` között?
10. Mit kell tudnod a sensitive outputok explicit lekérdezéséről?
11. Milyen célra szolgál az ephemeral output, és melyik Terraform-verziótól érhető el?

Ha ezekre válaszolni tudsz, és a feladatokat önállóan meg tudod oldani, készen állsz a 8. fejezetre, amely a hivatkozásokat és függőségeket tárgyalja.

## Hivatalos források és további olvasnivaló

A Terraform nyelvi elemei és CLI-parancsai verziófüggők lehetnek. A saját projektedben használt Terraform-verzió hivatalos dokumentációját ellenőrizd.

1. **Local values – locals használata:** https://developer.hashicorp.com/terraform/language/values/locals
2. **Locals blokk referencia:** https://developer.hashicorp.com/terraform/language/block/locals
3. **Output values – kimenetek használata:** https://developer.hashicorp.com/terraform/language/values/outputs
4. **Output blokk referencia:** https://developer.hashicorp.com/terraform/language/block/output
5. **terraform output parancs:** https://developer.hashicorp.com/terraform/cli/commands/output
6. **Modulok konfigurálása és outputok elérése:** https://developer.hashicorp.com/terraform/language/modules/configuration
7. **Érzékeny adatok kezelése:** https://developer.hashicorp.com/terraform/language/manage-sensitive-data
8. **Terraform style guide – local value-k:** https://developer.hashicorp.com/terraform/language/style
