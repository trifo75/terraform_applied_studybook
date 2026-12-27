# 10. Ciklusok és iteráció

*For expressions, splat expressions, count, for_each és dynamic blocks*

## Tanulási célok

A fejezet végére érteni fogod, hogyan dolgozhatsz fel listákat, mapeket és más összetett értékeket ismétlődő kifejezésekkel, hogyan hozhatsz létre több resource- vagy module-példányt egyetlen blokk alapján, és hogyan állíthatsz elő ismétlődő nested blockokat. Megtanulod megkülönböztetni a `for` kifejezést, a splat expressiont, a `count` és `for_each` meta-argumentumokat, valamint a `dynamic` blokkot.

A példák Terraform 1.4.0 vagy újabb verziót feltételeznek, mert a provider nélküli resource-példák a beépített `terraform_data` resource-t használják. A `terraform_data` nem hoz létre külső infrastruktúrát, de a Terraform state-ben saját resource-példányként jelenik meg. A dinamikus blokkot bemutató AWS-példa külön AWS providert és AWS API-hozzáférést igényel.

## 10.1. Miért van szükség ciklusokra a Terraformban?

A Terraform-konfiguráció deklaratív: azt írod le, milyen erőforrásokat és milyen beállításokkal szeretnél kezelni. A konfigurációban mégis gyakran kell ismétlődő adatokat feldolgozni. Például:

- több környezethez tartozó beállításokat kell átalakítani;
- egy listából csak bizonyos elemeket szeretnél megtartani;
- több hasonló resource-t kell létrehozni;
- egy resource-on belül több azonos típusú nested blockot kell megadni.

A Terraform ezekre különböző nyelvi elemeket biztosít. Fontos, hogy nem ugyanazt a feladatot oldják meg.

| Eszköz | Mire használod? | Eredmény |
|---|---|---|
| `for` expression | Egy meglévő collection elemeinek feldolgozására és átalakítására | Tuple vagy object érték |
| Splat expression | Egy collection elemei azonos attribútumának lekérésére | Tuple érték |
| `count` meta-argumentum | Meghatározott számú, indexszel azonosított példány létrehozására | Számozott resource- vagy module-példányok |
| `for_each` meta-argumentum | Map- vagy string set-elemekhez rendelt példányok létrehozására | Kulccsal azonosított példányok |
| `dynamic` block | Ismétlődő nested blockok előállítására | Több konfigurációs blokk ugyanazon resource-on belül |

A `for` kifejezés önmagában nem hoz létre resource-t. A `count` és a `for_each` példányokat kezel, a `dynamic` pedig beágyazott blokkokat generál. A splat expression a `for` kifejezés tömörebb alternatívája bizonyos egyszerű lekérdezésekhez.

## 10.2. For expressions – collection elemeinek feldolgozása

A `for` expression (for kifejezés) egy meglévő összetett érték elemein halad végig, és minden elemhez kiszámít egy új értéket. A bemenet lehet list, tuple, set, map vagy object.

A `for` kifejezés szintaxisa kétféle eredményt ad:
- szögletes zárójelekkel tuple értéket hoz létre;
- kapcsos zárójelekkel object értéket hoz létre.

A kifejezés általános alakja:

```hcl
[for elem in collection : kifejezés]
```

Object eredmény esetén a kulcsot és az értéket is meg kell adnod:

```hcl
{for elem in collection : kulcs_kifejezés => érték_kifejezés}
```

A Terraform automatikus típuskonverziója miatt a tuple és object eredmény sok olyan helyen használható, ahol a konfiguráció listát vagy mapet vár. A kifejezés közvetlen eredménytípusa ettől még tuple, illetve object.

### 10.2.1. Egyszerű lista átalakítása

A legegyszerűbb esetben a bemeneti lista minden eleméből egy új listaelem készül:

```hcl
variable "service_names" {
  type    = list(string)
  default = ["catalog", "billing", "search"]
}

locals {
  uppercase_names = [
    for name in var.service_names : upper(name)
  ]
}

output "uppercase_names" {
  value = local.uppercase_names
}
```

A `for name in var.service_names` rész végigmegy a lista elemein. A `name` ideiglenes változó, amely minden lépésben az aktuális elem értékét veszi fel. A kettőspont utáni `upper(name)` kifejezés minden elemre külön kiértékelődik.

Az eredmény:

```hcl
[
  "CATALOG",
  "BILLING",
  "SEARCH",
]
```

Az eredeti lista nem módosul. A `for` kifejezés egy új értéket állít elő, amelyet például local value-ban tárolhatsz, outputként tehetsz közzé, vagy más konfigurációs kifejezésben használhatsz fel.

### 10.2.2. Index és érték egyidejű használata

Listák és tuple-ök feldolgozásakor az aktuális elem indexét is megkaphatod. Map és object esetén a második ideiglenes változó a kulcsot vagy attribútumnevet tartalmazza.

```hcl
variable "regions" {
  type    = list(string)
  default = ["eu-central-1", "eu-west-1", "us-east-1"]
}

locals {
  numbered_regions = [
    for index, region in var.regions : "${index}: ${region}"
  ]
}
```

A `numbered_regions` eredménye:

```hcl
[
  "0: eu-central-1",
  "1: eu-west-1",
  "2: us-east-1",
]
```

A számlálás nullától indul, ugyanúgy, mint a listák indexelésekor. Az indexet akkor használd, ha valóban része az eredménynek vagy a feldolgozás logikájának. Ha csak az elem értékére van szükséged, az egyváltozós forma egyszerűbb és áttekinthetőbb.

### 10.2.3. Map feldolgozása és új object létrehozása

Map vagy object esetén az első ideiglenes változó a kulcsot, a második az értéket jelenti:

```hcl
variable "service_ports" {
  type = map(number)

  default = {
    catalog = 8080
    billing = 8081
    search  = 8082
  }
}

locals {
  service_descriptions = {
    for service, port in var.service_ports :
    service => "A ${service} szolgáltatás portja: ${port}"
  }
}
```

A kapcsos zárójelek miatt az eredmény object lesz. A `service =>` rész az eredmény kulcsát határozza meg, a vessző utáni kifejezés pedig a hozzá tartozó értéket.

Az eredmény szerkezete:

```hcl
{
  catalog = "A catalog szolgáltatás portja: 8080"
  billing = "A billing szolgáltatás portja: 8081"
  search  = "A search szolgáltatás portja: 8082"
}
```

Az eredmény kulcsainak egyedieknek kell lenniük. Ha több bemeneti elem ugyanazt a kulcsot eredményezné, a Terraform hibát ad. Az ilyen eset kezelésére a későbbi csoportosítási mód használható.

### 10.2.4. Elemek szűrése az if feltétellel

A `for` kifejezés végén opcionális `if` feltételt adhatsz meg. Ezzel csak a feltételnek megfelelő elemek kerülnek az eredménybe.

```hcl
variable "service_names" {
  type    = list(string)
  default = ["catalog", "internal-metrics", "billing", "internal-admin"]
}

locals {
  public_services = [
    for name in var.service_names : name
    if !startswith(name, "internal-")
  ]
}
```

A `public_services` eredménye:

```hcl
[
  "catalog",
  "billing",
]
```

A szűrés az eredmény előállításakor történik. Az `if` feltétel hamis eredménye esetén az adott bemeneti elem kimarad az új collectionből; nem `null` értékként jelenik meg.

A feltétel a bemeneti elem alapján bármilyen logikai kifejezés lehet. Több feltételt a 9. fejezetben megismert logikai operátorokkal kapcsolhatsz össze.

### 10.2.5. Csoportosítási mód – azonos kulcsok kezelése

Object eredmény esetén alapértelmezés szerint minden eredménykulcsnak egyedinek kell lennie. Ha több bemeneti elem ugyanahhoz a kulcshoz tartozik, a `...` jelöléssel csoportosítási módot kapcsolhatsz be.

```hcl
variable "users" {
  type = map(object({
    role = string
  }))

  default = {
    anna   = { role = "admin" }
    bela   = { role = "viewer" }
    csilla = { role = "admin" }
    david  = { role = "editor" }
  }
}

locals {
  users_by_role = {
    for username, user in var.users :
    user.role => username...
  }
}
```

A három pont a kifejezésben a csoportosítási módot jelöli. Az eredményben minden szerepkörhöz egy lista tartozik:

```hcl
{
  admin  = ["anna", "csilla"]
  editor = ["david"]
  viewer = ["bela"]
}
```

A csoportosítás hasznos például akkor, ha egy map elemeit valamely attribútumuk szerint szeretnéd csoportokba rendezni. A csoportosítás nélkül a két admin szerepkörű felhasználó azonos `admin` kulcsot eredményezne, ami hibát okozna.

### 10.2.6. Az eredmény sorrendje

A `for` kifejezés rendezett és rendezetlen bemenetet is feldolgozhat. Ha rendezetlen collectionből – például mapből vagy setből – listát vagy tuple-t készítesz, a Terraform meghatározott rendezési szabályokat alkalmaz:

- map és object esetén a kulcsok vagy attribútumnevek lexikografikus sorrendje érvényesül;
- string elemeket tartalmazó set esetén az elemek lexikografikus sorrendbe kerülnek;
- más típusú set elemeinek sorrendje nem meghatározott, és a Terraform későbbi verzióiban változhat.

Ha az eredmény sorrendje nem lényeges, érdemes set típusú eredményt előállítani vagy a listát kifejezetten set-té alakítani a `toset()` függvénnyel. Ne építs üzleti logikát egy rendezetlen collection sorrendjére.

### 10.2.7. Összetett collection átalakítása

A `for` kifejezések egymásba is ágyazhatók. Ez lehetővé teszi például egy nested collection átalakítását vagy egy összetettebb object előállítását.

```hcl
variable "applications" {
  type = map(object({
    environment = string
    ports       = list(number)
  }))

  default = {
    catalog = {
      environment = "prod"
      ports       = [8080, 8443]
    }
    billing = {
      environment = "staging"
      ports       = [8081]
    }
  }
}

locals {
  application_ports = {
    for name, app in var.applications :
    name => [
      for port in app.ports : "${app.environment}-${port}"
    ]
  }
}
```

A külső kifejezés az alkalmazások mapjén halad végig, a belső kifejezés pedig az aktuális alkalmazás portlistáját dolgozza fel. Az eredmény megőrzi a külső kulcsokat, de az értékekben már az átalakított portlista szerepel.

Az egymásba ágyazott kifejezéseket érdemes külön local value-kra bontani, ha a logika nehezen olvashatóvá válik.

## 10.3. Splat expressions – attribútumok lekérése több elemből

A splat expression (splat kifejezés) rövidített szintaxis, amellyel egy lista vagy tuple minden elemének azonos attribútumát kérheted le. A splat különösen hasznos, ha a collection elemei objektumok, és egyetlen közös attribútumra van szükséged.

```hcl
variable "servers" {
  type = list(object({
    name = string
    size = string
  }))

  default = [
    { name = "web-1", size = "small" },
    { name = "web-2", size = "medium" },
    { name = "web-3", size = "large" },
  ]
}

locals {
  server_names = var.servers[*].name
}
```

A `[*]` minden listaelemen végighalad, és az elem `name` attribútumát gyűjti össze. Az eredmény:

```hcl
["web-1", "web-2", "web-3"]
```

A splat rövidebb, mint az alábbi, vele egyenértékű `for` kifejezés:

```hcl
[for server in var.servers : server.name]
```

A splat szintaxis listák és tuple-ök esetén használható. Mapekhez és összetettebb átalakításokhoz a `for` kifejezés az általánosabb megoldás. A splat nem helyettesíti a `for_each` meta-argumentumot: nem hoz létre resource-példányokat.

## 10.4. count – számozott példányok

A `count` meta-argumentum egy resource, data source vagy module blokkból meghatározott számú példányt hoz létre. A `count.index` az aktuális példány nulláról induló indexét adja.

```hcl
resource "terraform_data" "worker" {
  count = 3

  input = "worker-${count.index}"
}
```

A Terraform három példányt kezel:

```text
terraform_data.worker[0]
terraform_data.worker[1]
terraform_data.worker[2]
```

A `count` értéke nemnegatív egész szám, amelynek a tervezési szakaszban ismertnek kell lennie. Nem alapozhatod olyan resource-attribútumra, amely csak az apply során válik ismertté.

### 10.4.1. count lista alapján

```hcl
variable "service_names" {
  type    = list(string)
  default = ["api", "worker", "scheduler"]
}

resource "terraform_data" "service" {
  count = length(var.service_names)

  input = var.service_names[count.index]
}
```

A `length()` függvény a lista elemszámát adja vissza. A `count.index` segítségével minden példány a lista megfelelő elemét kapja.

### 10.4.2. A count indexelésének következményei

A `count` a példányokat sorszámmal azonosítja, nem az általuk képviselt üzleti elemmel. Ha a lista közepéről törölsz elemet, a mögötte álló elemek indexe eltolódik.

| Index | Eredeti érték |
|---:|---|
| 0 | api |
| 1 | worker |
| 2 | scheduler |

A `worker` eltávolítása után a `scheduler` a korábbi `[2]` címről `[1]` címre kerül. Ez a címek és a state-ben tárolt objektumok összevetése alapján nem kívánt módosításokat vagy cseréket eredményezhet.

A `count` akkor megfelelő, ha a példányok valóban felcserélhetők, és az index szerinti azonosítás természetes. Stabil, saját azonosítóval rendelkező elemekhez általában a `for_each` jobb.

### 10.4.3. Feltételes példánylétrehozás

```hcl
variable "create_audit_record" {
  type    = bool
  default = false
}

resource "terraform_data" "audit" {
  count = var.create_audit_record ? 1 : 0

  input = "audit-record"
}
```

Ha a változó `false`, a resource-nak nincs példánya. Ha `true`, létrejön a `terraform_data.audit[0]`.

Ha `count` szerepel a blokkban, a példányra indexszel hivatkozol. A `[0]` csak akkor érvényes, ha a példány létezik; opcionális resource esetén a hivatkozást a 9. fejezetben tanult feltételes kifejezéssel védd.

## 10.5. for_each – példányok kulcs alapján

A `for_each` egy map minden kulcsához vagy egy string set minden eleméhez külön példányt hoz létre. Resource, data source és module blokkon is használható. Resource, data source és module blokkon is használható. A map különösen hasznos, ha az egyes példányok eltérő beállításokat kapnak.

```hcl
variable "services" {
  type = map(object({
    port = number
    tier = string
  }))

  default = {
    api       = { port = 8080, tier = "backend" }
    worker    = { port = 9090, tier = "background" }
    scheduler = { port = 7070, tier = "background" }
  }
}

resource "terraform_data" "service" {
  for_each = var.services

  input = {
    name = each.key
    port = each.value.port
    tier = each.value.tier
  }
}
```

A példánycímek:

- `terraform_data.service["api"]`
- `terraform_data.service["worker"]`
- `terraform_data.service["scheduler"]`

A `for_each` által létrehozott blokkon belül az `each` objektum két fontos attribútumot ad:
- `each.key`: az aktuális map kulcsa;
- `each.value`: az aktuális map kulcshoz tartozó érték.

A map kulcsa a resource-példány címének része. Ezért olyan stabil, beszédes kulcsokat válassz, amelyek nem változnak meg egy beállítás kisebb módosításakor. A `catalog` jó kulcs; egy később generált, csak apply után ismert resource ID nem megfelelő.

### 10.5.1. for_each string set használatával

Ha minden példányhoz csak egyedi string értékre van szükséged, map helyett set is használható:

```hcl
variable "regions" {
  type    = set(string)
  default = ["eu-central", "eu-west", "us-east"]
}

resource "terraform_data" "region" {
  for_each = var.regions

  input = each.key
}
```

Set esetén az `each.key` és az `each.value` ugyanazt a stringet tartalmazza. A set nem őrzi meg a lista eredeti sorrendjét, és az ismétlődő elemeket eltávolítja.

A `for_each` nem alakítja át automatikusan a listát set-té. Ha listából szeretnél string setet készíteni, használd a `toset()` függvényt:

```hcl
locals {
  unique_regions = toset(["eu-central", "eu-west", "us-east"])
}

resource "terraform_data" "region" {
  for_each = local.unique_regions

  input = each.key
}
```

A konverzió során a sorrend elvész, az ismétlődő elemek pedig egyetlen set-elemmé olvadnak össze.

### 10.5.2. A for_each értékének a plan során ismertnek kell lennie

A Terraformnak a tervezési szakaszban meg kell határoznia, milyen példányokat kell kezelnie. Ezért a `for_each` bemenetének és minden példányazonosító kulcsának a plan során ismertnek kell lennie.

Helyes példa:

```hcl
variable "service_names" {
  type    = set(string)
  default = ["catalog", "billing"]
}

resource "terraform_data" "service" {
  for_each = var.service_names

  input = each.key
}
```

A példányok neve a bemeneti változóból már a terv készítésekor ismert.

Nem megfelelő olyan resource-attribútumot használni a `for_each` kulcsaként, amely csak az apply során létrejövő külső objektumtól függ:

```hcl
resource "terraform_data" "source" {
  input = "example"
}

# Hibás minta: a resource attribútuma a plan során még ismeretlen lehet.
resource "terraform_data" "derived" {
  for_each = toset([terraform_data.source.id])

  input = each.key
}
```

A `for_each` map esetén a kulcsoknak, set esetén az összes elemnek ismertnek kell lennie. A map értékei tartalmazhatnak apply során ismert attribútumokat, ha a példányok kulcsai ettől függetlenül már ismertek.

A `for_each` bemenete nem lehet sensitive érték, mert a Terraform a kulcsokat és set-elemeket a resource címében és a terv megjelenítésében is felhasználja. A kulcsok nem származhatnak olyan impure függvényekből sem, mint a `uuid()`, a `bcrypt()` vagy a `timestamp()`, mert ezek kiértékelését a Terraform elhalaszthatja.

### 10.5.3. for_each használata module blokkon

A `for_each` module blokkon is használható. Így ugyanazt a child module-t több, különböző bemenettel hívhatod meg.

```hcl
module "service" {
  for_each = var.services
  source   = "./modules/service"

  name        = each.key
  port        = each.value.port
  environment = each.value.environment
}
```

A module hívások példányait a kulcs azonosítja, például `module.service["catalog"]`. A child module minden példánya külön saját resource-okat kezel, miközben a hívó konfigurációban egyetlen module blokkot tartasz fenn.

A példa a `var.services` bemeneti szerkezetet a 10.5. pontban bemutatott maphez hasonlóan feltételezi. A tényleges modulhoz tartozó bemeneti változókat és a `source` útvonalat a child module definíciójához kell igazítani.

### 10.5.4. for_each láncolása

Ha két resource között egy-egyhez kapcsolat van, a már `for_each`-szel létrehozott resource-példányok mapje közvetlenül felhasználható egy másik resource `for_each` értékeként.

```hcl
variable "networks" {
  type = map(object({
    cidr = string
  }))

  default = {
    frontend = { cidr = "10.10.0.0/16" }
    backend  = { cidr = "10.20.0.0/16" }
  }
}

resource "terraform_data" "network" {
  for_each = var.networks

  input = {
    name = each.key
    cidr = each.value.cidr
  }
}

resource "terraform_data" "policy" {
  for_each = terraform_data.network

  input = {
    network_name = each.key
    network_data = each.value.output
  }
}
```

A második resource ugyanazokat a kulcsokat használja, mint az első. A Terraform így minden hálózati példányhoz pontosan egy policy példányt rendel. A második resource a hozzá tartozó első resource-példány kimenetére is hivatkozik, ezért a függőséget a Terraform automatikusan felismeri.

A láncolás csak akkor megfelelő, ha a két példányhalmaz között valóban egy-egyhez kapcsolat van. Ha az egyik oldalon több elem tartozhat a másikhoz, előbb alakítsd át a bemeneti collectiont a kívánt szerkezetre.

### 10.5.5. count és for_each összehasonlítása

| Szempont | `count` | `for_each` |
|---|---|---|
| Bemenet | Nemnegatív egész szám | Map vagy string set |
| Példány azonosítója | Numerikus index | Map kulcs vagy set elem |
| Hivatkozás | `resource.example[0]` | `resource.example["catalog"]` |
| Tipikus használat | Közel azonos példányok | Névvel vagy kulccsal azonosított, eltérő beállítású példányok |
| Lista sorrendjének változása | Az indexek eltolódhatnak | A stabil kulcsok megmaradnak |
| Használható együtt? | `for_each`-szel nem | `count`-tal nem |

A `count` akkor jó választás, ha a példányok felcserélhetők, és csak a darabszámuk számít. A `for_each` akkor előnyös, ha minden példánynak saját, stabil kulcsa van, vagy a példányok különböző konfigurációs értékeket kapnak.

A két meta-argumentum ugyanabban a resource vagy module blokkban nem használható együtt.

## 10.6. Dynamic blocks – ismétlődő nested blockok

A `dynamic` blokk akkor hasznos, ha egy resource, data source, provider vagy provisioner konfigurációjában egy adott típusú nested blockból több példányt kell előállítani.

A `for_each` meta-argumentum resource-példányokat hoz létre. A `dynamic` blokk ezzel szemben egy már létező blokk belső, ismételhető részeit generálja.

Általános szintaxisa:

```hcl
dynamic "block_type" {
  for_each = collection
  iterator = item

  content {
    # A generált nested block argumentumai
  }
}
```

- A `dynamic` utáni címke annak a nested blocknak a típusa, amelyet elő szeretnél állítani.
- A `for_each` megadja, hány nested block készüljön.
- Az `iterator` opcionális; ezzel nevezheted el az aktuális elemet képviselő ideiglenes objektumot.
- A `content` blokk tartalmazza az egyes generált nested blockok argumentumait.

Ha nem adsz meg `iterator` értéket, az ideiglenes változó neve a dynamic blokk címkéje lesz. Az iterator objektum `key` és `value` attribútumot tartalmaz.

### 10.6.1. Példa AWS data source használatával

Az alábbi példa az AWS provider `aws_ami` data source-ának ismétlődő `filter` nested blockjait állítja elő:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

variable "ami_filters" {
  type = map(object({
    values = list(string)
  }))

  default = {
    name = {
      values = ["al2023-ami-*-x86_64"]
    }
    virtualization-type = {
      values = ["hvm"]
    }
    root-device-type = {
      values = ["ebs"]
    }
  }
}

data "aws_ami" "selected" {
  owners      = ["amazon"]
  most_recent = true

  dynamic "filter" {
    for_each = var.ami_filters
    iterator = ami_filter

    content {
      name   = ami_filter.key
      values = ami_filter.value.values
    }
  }
}
```

A `dynamic "filter"` blokk a map minden eleméhez egy `filter` nested blockot állít elő. Az `ami_filter.key` adja meg a szűrő nevét, az `ami_filter.value.values` pedig a hozzá tartozó értékeket.

A példa a HashiCorp AWS provider 6.x verziócsaládját használja; ez a provider a Terraform Core-tól külön verziózódik. Az AWS API-lekérdezéshez AWS provider-konfiguráció és hitelesítő adatok szükségesek. A `filter` blokk pontos argumentumait az AWS provider `aws_ami` data source dokumentációja határozza meg.

### 10.6.2. Mikor nem használható dynamic blokk?

A `dynamic` blokk csak olyan nested blockot állíthat elő, amelyet a cél resource, data source, provider vagy provisioner sémája támogat. Nem használható tetszőleges új blokk vagy argumentum létrehozására.

Nem generálhatsz vele meta-argumentumokat, például `lifecycle` vagy `provisioner` blokkot. Ezeket a Terraformnak a dinamikus kifejezések kiértékelése előtt kell feldolgoznia.

Ha a cél csak egy lista, map vagy object érték átalakítása, használj `for` kifejezést. Ha több különálló resource-példányra van szükséged, használj `for_each`-et. A `dynamic` blokkot csak akkor válaszd, ha egy resource-on belül ismétlődő nested blockokat kell előállítanod.

## 10.7. Összetett példa – szolgáltatások feldolgozása és példányosítása

Az alábbi konfiguráció bemutatja, hogyan kapcsolódhatnak össze a `for` kifejezések és a `for_each` meta-argumentumok. A példa kizárólag a beépített `terraform_data` resource-t használja, ezért nem igényel külső providert vagy cloud hozzáférést.

```hcl
variable "services" {
  type = map(object({
    port        = number
    environment = string
    enabled     = bool
  }))

  default = {
    catalog = {
      port        = 8080
      environment = "prod"
      enabled     = true
    }
    billing = {
      port        = 8081
      environment = "staging"
      enabled     = true
    }
    internal = {
      port        = 9090
      environment = "dev"
      enabled     = false
    }
  }
}

locals {
  enabled_services = {
    for name, service in var.services :
    name => service
    if service.enabled
  }

  service_summary = {
    for name, service in local.enabled_services :
    name => "${service.environment}:${service.port}"
  }
}

resource "terraform_data" "service" {
  for_each = local.enabled_services

  input = {
    name        = each.key
    port        = each.value.port
    environment = each.value.environment
  }
}

output "service_summary" {
  value = local.service_summary
}

output "service_resource_ids" {
  value = {
    for name, service in terraform_data.service :
    name => service.id
  }
}
```

A konfiguráció lépései:

1. A `var.services` map három szolgáltatás beállításait tartalmazza.
2. A `local.enabled_services` egy `for` kifejezéssel kiszűri azokat az elemeket, amelyeknél az `enabled` értéke hamis.
3. A `local.service_summary` új objectet állít elő, amely a szolgáltatások környezetét és portját tömör szöveges értékként tárolja.
4. A `terraform_data.service` a szűrt map minden eleméhez külön resource-példányt hoz létre.
5. Az outputok megmutatják az átalakított összefoglalót és a létrejött resource-példányok azonosítóit.

A kikapcsolt `internal` szolgáltatás nem kerül be a `local.enabled_services` mapbe, ezért hozzá resource-példány sem jön létre. A két aktív szolgáltatás kulcsa stabil marad, így a példányok címe nem függ a listaelemek sorrendjétől.

## 10.8. Gyakori hibák és javításuk

| Hiba | Ok | Javítás |
|---|---|---|
| A `for` kifejezés eredményét rossz típusnak gondolod | A szögletes zárójel tuple-t, a kapcsos zárójel objectet eredményez | Ellenőrizd a körülvevő zárójeleket és a kívánt eredménytípust |
| Az object kulcsa nem egyedi | Több bemeneti elem ugyanazt a kulcsot eredményezi | Válassz egyedi kulcsot, vagy használd a csoportosítási módot (`...`) |
| A `for_each` listát kap | A `for_each` mapet vagy string setet vár | Használj mapet vagy explicit `toset()` konverziót |
| A `toset()` után eltűnik egy elem | A set eltávolítja az ismétlődő értékeket | Csak akkor alakíts listát setté, ha az egyediség és a sorrendvesztés elfogadható |
| A `for_each` kulcsa csak apply után ismert | A Terraform nem tudja a plan során meghatározni a példány címét | A példánykulcsokat ismert bemenetekből képezd |
| Sensitive értéket használsz `for_each` bemenetként | A példánykulcsok megjelennek a címekben és a tervben | A nem érzékeny azonosítókat válaszd külön az érzékeny értékektől |
| `count` és `for_each` együtt szerepel egy blokkban | A két meta-argumentum kölcsönösen kizárja egymást | Válaszd ki a feladathoz megfelelő egyiket |
| A lista közepéről törölt elem eltolja a count indexeit | A példányokat sorszám azonosítja | Stabil kulcsú elemeknél válts `for_each` használatára |
| `count = 0` mellett `[0]` hivatkozás szerepel | Nem létezik nulladik példány | Védd a hivatkozást feltételes kifejezéssel |
| A dynamic blokk nem támogatott blokkot generál | A cél resource vagy data source sémája nem tartalmaz ilyen nested blockot | Ellenőrizd a provider dokumentációját |
| Dynamic blokkban `lifecycle` vagy `provisioner` szerepel | A dynamic blokk nem generálhat meta-argumentumokat | A meta-argumentumokat közvetlenül a megfelelő blokkban add meg |

## 10.9. Gyakorlófeladatok és teljes megoldások

A feladatok Terraform 1.4.0 vagy újabb verziót igényelnek. A `terraform_data` resource használata miatt nem kell külső providert vagy cloud fiókot beállítanod. Az `apply` a helyi Terraform state-et módosítja, de a feladatok nem hoznak létre felhőinfrastruktúrát. Minden feladatot külön munkakönyvtárban oldj meg.

### 1. feladat – Lista elemeinek átalakítása

**Cél:** egyszerű `for` kifejezés és beépített függvény használata.

**Feladat:** deklarálj egy `application_names` nevű stringlistát a `catalog`, `billing` és `search` értékekkel. Készíts egy `locals` értéket, amely minden nevet nagybetűssé alakít. Készíts outputot az eredmény megjelenítésére.

**Megoldás és indoklás:**

```hcl
variable "application_names" {
  type    = list(string)
  default = ["catalog", "billing", "search"]
}

locals {
  uppercase_names = [
    for name in var.application_names : upper(name)
  ]
}

output "uppercase_names" {
  value = local.uppercase_names
}
```

A `for` kifejezés minden bemeneti elemen végrehajtja az `upper()` függvényt. A szögletes zárójelek miatt az eredmény tuple, amelyet a Terraform a listát váró helyeken automatikusan listaként tud kezelni.

### 2. feladat – Lista szűrése feltétellel

**Cél:** `for` kifejezés és `if` feltétel használata.

**Feladat:** deklarálj egy `service_names` listát, amely publikus és `internal-` előtagú szolgáltatásneveket is tartalmaz. Készíts olyan local value-t, amely csak a nem `internal-` előtagú neveket tartja meg. Készíts outputot.

**Megoldás és indoklás:**

```hcl
variable "service_names" {
  type    = list(string)
  default = [
    "catalog",
    "internal-metrics",
    "billing",
    "internal-admin",
  ]
}

locals {
  public_services = [
    for name in var.service_names : name
    if !startswith(name, "internal-")
  ]
}

output "public_services" {
  value = local.public_services
}
```

A `for` kifejezés minden névnél megvizsgálja az `if` feltételt. Csak azok az elemek kerülnek az eredménybe, amelyek nem `internal-` előtaggal kezdődnek.

### 3. feladat – Map értékeinek átalakítása

**Cél:** két ideiglenes változó és object eredmény használata.

**Feladat:** deklarálj egy `service_ports` mapet, amely a `catalog` és `billing` szolgáltatás portját tartalmazza. Készíts egy `service_urls` local value-t, amely minden kulcshoz a `http://localhost:<port>` alakú szöveget rendeli. Készíts outputot.

**Megoldás és indoklás:**

```hcl
variable "service_ports" {
  type = map(number)

  default = {
    catalog = 8080
    billing = 8081
  }
}

locals {
  service_urls = {
    for name, port in var.service_ports :
    name => "http://localhost:${port}"
  }
}

output "service_urls" {
  value = local.service_urls
}
```

A map feldolgozásakor a `name` a kulcsot, a `port` pedig az értéket tartalmazza. A kapcsos zárójelek object eredményt hoznak létre, amelyben a bemeneti kulcsok megmaradnak, az értékek pedig URL-szöveggé alakulnak.

### 4. feladat – Több resource létrehozása count segítségével

**Cél:** számozott resource-példányok létrehozása.

**Feladat:** hozz létre három `terraform_data.worker` példányt. Az egyes példányok input értéke tartalmazza az indexet. Készíts outputot, amely az összes példány output attribútumát listaként jeleníti meg.

**Megoldás és indoklás:**

```hcl
resource "terraform_data" "worker" {
  count = 3

  input = "worker-${count.index}"
}

output "worker_values" {
  value = terraform_data.worker[*].output
}
```

A `count.index` értéke rendre 0, 1 és 2. A splat expression a példányok output attribútumait egy tuple értékbe gyűjti össze, amely listát váró helyeken automatikusan konvertálható.

### 5. feladat – Példányok létrehozása for_each map alapján

**Cél:** kulccsal azonosított példányok létrehozása.

**Feladat:** deklarálj egy `services` mapet az `api`, `worker` és `scheduler` kulcsokkal, stringleírásokkal. Hozz létre minden kulcshoz egy `terraform_data.service` példányt. Az input tartalmazza a kulcsot és a leírást.

**Megoldás és indoklás:**

```hcl
variable "services" {
  type = map(string)

  default = {
    api       = "HTTP API"
    worker    = "Background worker"
    scheduler = "Scheduled jobs"
  }
}

resource "terraform_data" "service" {
  for_each = var.services

  input = {
    name        = each.key
    description = each.value
  }
}

output "service_values" {
  value = {
    for name, service in terraform_data.service :
    name => service.output
  }
}
```

A `for_each` minden map kulcshoz egy példányt rendel. Az output új objectet állít elő a példányok kimenetéből.

### 6. feladat – Lista átalakítása for_each számára

**Cél:** lista átalakítása string setté, majd példányok létrehozása.

**Feladat:** deklarálj egy `regions` stringlistát három régióval. A `terraform_data.region` resource minden egyedi régióhoz hozzon létre egy példányt a `toset()` függvény használatával. Készíts outputot a példányok kimenetéről.

**Megoldás és indoklás:**

```hcl
variable "regions" {
  type    = list(string)
  default = ["eu-central", "eu-west", "us-east"]
}

resource "terraform_data" "region" {
  for_each = toset(var.regions)

  input = each.key
}

output "region_values" {
  value = {
    for region, instance in terraform_data.region :
    region => instance.output
  }
}
```

A `toset()` eltávolítja az ismétlődő elemeket, és nem őrzi meg a lista sorrendjét. A `for_each` minden egyedi elemhez külön példányt hoz létre.

### 7. feladat – Map csoportosítása

**Cél:** ismétlődő kulcsok csoportosítása `for` expressionnel.

**Feladat:** deklarálj egy `users` mapet, amely felhasználónevekhez részlegnevet rendel. Készíts local értéket, amely részlegenként listába gyűjti a felhasználókat, majd outputot az eredményről.

**Megoldás és indoklás:**

```hcl
variable "users" {
  type = map(string)

  default = {
    anna   = "engineering"
    bence  = "sales"
    csilla = "engineering"
    david  = "sales"
  }
}

locals {
  users_by_department = {
    for username, department in var.users :
    department => username...
  }
}

output "users_by_department" {
  value = local.users_by_department
}
```

Az object kulcsa a részleg neve, értéke pedig az adott részleghez tartozó felhasználónevek listája. A csoportosító jelölés több értéket rendelhet ugyanahhoz a kulcshoz.

### 8. feladat – Dynamic blokk értelmezése

**Cél:** dinamikus nested blockok működésének felismerése.

**Feladat:** vizsgáld meg a 10.6.1. pont AWS AMI-példáját. Magyarázd el, mit jár be a `for_each`, mit jelent az `iterator = ami_filter`, és melyik rész határozza meg a generált `filter` blokkok tartalmát. A példát ne futtasd le AWS provider és tesztkörnyezet nélkül.

**Megoldás és indoklás:**

A `for_each = var.ami_filters` a map minden elemén végighalad. Az `iterator = ami_filter` az `ami_filter` nevet adja az aktuális elem objektumának. Az `ami_filter.key` az aktuális mapkulcs, az `ami_filter.value` pedig a szűrő adatait tartalmazó objektum. A `content` blokk argumentumaiból áll elő minden egyes `filter` nested block.

A dynamic blokk nem hoz létre önálló resource-példányt: egy már létező data source konfigurációján belül generál ismétlődő blokkokat.

## 10.10. Összefoglalás

A Terraform iterációs eszközei eltérő feladatokat oldanak meg:

- A `for` expression meglévő gyűjteményből tuple vagy object értéket állít elő.
- A `for` expression `if` feltétellel szűrni is tud.
- A mapet előállító `for` expression csoportosító jelöléssel összegyűjtheti az azonos kulcshoz tartozó értékeket.
- A splat expression egy lista vagy tuple minden elemének azonos attribútumát gyűjti össze.
- A `count` számozott resource- és module-példányokat hoz létre.
- A `for_each` map vagy string set elemeihez rendel külön példányokat.
- A `for_each` kulcsainak vagy set-elemeinek a tervezési szakaszban ismertnek kell lenniük.
- Stabil azonosítójú elemekhez általában a `for_each` alkalmasabb, mint a `count`.
- A `dynamic` blokk ismétlődő nested blockokat generál, nem önálló resource-példányokat.

### Tanulási ellenőrzőpont

A fejezet végére tudnod kell:
- listából új tuple-t, mapből új objectet előállítani `for` kifejezéssel;
- indexet, kulcsot és értéket használni az iteráció során;
- `if` feltétellel szűrni a feldolgozott elemeket;
- felismerni, mikor szükséges az object csoportosítási módja;
- splat expressionnel több elem azonos attribútumát lekérni;
- mapet és string setet használni `for_each` bemeneteként;
- megmagyarázni, miért kell a `for_each` példánykulcsainak a plan során ismertnek lenniük;
- kiválasztani a `count`, `for_each` és `dynamic` megfelelő használati esetét.

## Hivatalos források és további olvasnivalók

1. [For Expressions – Terraform Language](https://developer.hashicorp.com/terraform/language/expressions/for)
2. [Splat Expressions – Terraform Language](https://developer.hashicorp.com/terraform/language/expressions/splat)
3. [count Meta-Argument – Terraform Language](https://developer.hashicorp.com/terraform/language/meta-arguments/count)
4. [for_each Meta-Argument – Terraform Language](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each)
5. [Dynamic Blocks – Terraform Language](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks)
6. [Resource Block Reference – Terraform Language](https://developer.hashicorp.com/terraform/language/block/resource)
7. [Module Block Reference – Terraform Language](https://developer.hashicorp.com/terraform/language/block/module)
8. [AWS aws_ami Data Source – Terraform Registry](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ami)
