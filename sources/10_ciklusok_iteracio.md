# 10. Ciklusok és iteráció

*for expressions, count, for_each, dynamic blocks*

## A fejezet célja

A Terraformban gyakran kell több hasonló értéket átalakítani, vagy ugyanazt a resource-t több példányban létrehozni. Az iterációs eszközök ezt ismétlődő blokkok helyett tömör, áttekinthető konfigurációval teszik lehetővé.

Négy eszközt különböztess meg:

- A for expression meglévő gyűjteményből új listát, tuple-t, mapet vagy objektumot állít elő.
- A count számozott resource- vagy module-példányokat hoz létre.
- A for_each map vagy string set elemeihez rendelt példányokat hoz létre.
- A dynamic blokk ismétlődő, beágyazott konfigurációs blokkokat állít elő.

Ezek nem egymás helyettesítői. A megfelelő eszközt az dönti el, hogy értéket alakítasz át, különálló példányokat hozol létre, vagy egy resource-on belül ismétlődő blokkstruktúrát állítasz elő.

**Előfeltétel:** az 5. fejezet listák, mapek, tuple-ök és objektumok témaköre, a 6. fejezet input variable-jei, a 7. fejezet locals és outputs elemei, valamint a 8. fejezet resource-hivatkozásai. A gyakorlati példák a Terraform 1.4.0 vagy újabb verziójának beépített terraform_data resource-típusát használják.

## 10.1. Miért van szükség iterációra?

Ha három hasonló resource-t szeretnél létrehozni, külön blokkokkal is megteheted:

~~~hcl
resource "terraform_data" "api" {
  input = "api"
}

resource "terraform_data" "worker" {
  input = "worker"
}

resource "terraform_data" "scheduler" {
  input = "scheduler"
}
~~~

Ez kevés elemnél kezelhető, de nagyobb elemszámnál ismétlődővé és nehezen karbantarthatóvá válik. Iterációval a példányok egy gyűjteményből származhatnak.

Fontos, hogy a for expression önmagában nem hoz létre resource-t. A count és a for_each példányokat kezel, a dynamic pedig beágyazott blokkokat generál.

## 10.2. for expression – értékek átalakítása

A for expression egy lista, tuple, map vagy objektum elemein halad végig, és minden elemhez új értéket rendel.

### 10.2.1. Lista előállítása

Általános szintaxisa:

~~~hcl
[for elem in gyűjtemény : kifejezés]
~~~

Példa:

~~~hcl
variable "service_names" {
  type    = list(string)
  default = ["api", "worker", "scheduler"]
}

locals {
  upper_service_names = [
    for name in var.service_names : upper(name)
  ]
}
~~~

A name az aktuális elem ideiglenes neve. Az upper(name) minden elemet nagybetűssé alakít. Az eredmény:

~~~hcl
["API", "WORKER", "SCHEDULER"]
~~~

A name nem input variable és nem local value: csak a for expressionen belül érvényes ideiglenes változó.

### 10.2.2. Index és érték használata

Lista vagy tuple bejárásakor az elem indexét is megadhatod:

~~~hcl
locals {
  numbered_services = [
    for index, name in var.service_names : "${index}: ${name}"
  ]
}
~~~

Az index nulláról indul, a name pedig az aktuális elem értéke. Az eredmény például ["0: api", "1: worker", "2: scheduler"].

### 10.2.3. Map vagy objektum bejárása

Map vagy objektum esetén az első ideiglenes változó a kulcsot, a második az értéket jelenti:

~~~hcl
variable "service_ports" {
  type = map(number)
  default = {
    api       = 8080
    worker    = 9090
    scheduler = 7070
  }
}

locals {
  service_descriptions = [
    for name, port in var.service_ports : "${name}: ${port}"
  ]
}
~~~

A name a map kulcsa, a port pedig a hozzá tartozó érték. Map bejárásakor ne építs az eredeti beírási sorrendre; a Terraform meghatározott rendezési szabályokat alkalmaz.

### 10.2.4. Map előállítása

Kapcsos zárójelű formával mapet vagy objektumot állíthatsz elő:

~~~hcl
{for kulcs, ertek in gyűjtemény : kulcskifejezés => értékkifejezés}
~~~

Példa:

~~~hcl
locals {
  service_ports = {
    api    = 8080
    worker = 9090
  }

  port_labels = {
    for name, port in local.service_ports :
    name => "port-${port}"
  }
}
~~~

Az eredmény egy map, amelynek kulcsai a szolgáltatásnevek, értékei pedig a képzett szövegek. A kulcsoknak egyedieknek kell lenniük.

### 10.2.5. Szűrés if feltétellel

A for expression végén if feltételt is megadhatsz. Csak a feltételnek megfelelő elemek kerülnek az eredménybe.

~~~hcl
variable "services" {
  type = map(object({
    port    = number
    enabled = bool
  }))

  default = {
    api       = { port = 8080, enabled = true }
    worker    = { port = 9090, enabled = false }
    scheduler = { port = 7070, enabled = true }
  }
}

locals {
  enabled_services = {
    for name, config in var.services :
    name => config
    if config.enabled
  }
}
~~~

Az eredmény csak az api és a scheduler elemet tartalmazza. A szűrés az eredeti változót nem módosítja, hanem új mapet állít elő.

### 10.2.6. Csoportosítás ismétlődő kulcsokkal

Alapértelmezés szerint a mapet előállító for expression egyedi kulcsokat vár. Ha több értéket szeretnél ugyanahhoz a kulcshoz rendelni, a kifejezés végére három pontból álló csoportosító jelölést tehetsz.

~~~hcl
variable "users" {
  type = map(object({
    department = string
    name       = string
  }))

  default = {
    user1 = { department = "engineering", name = "Anna" }
    user2 = { department = "sales",       name = "Bence" }
    user3 = { department = "engineering", name = "Csilla" }
  }
}

locals {
  users_by_department = {
    for user_id, user in var.users :
    user.department => user.name...
  }
}
~~~

Az eredményben minden részleghez a hozzá tartozó nevek listája tartozik. A csoportosító jelölést akkor használd, ha valóban több érték tartozhat ugyanahhoz a kulcshoz.

## 10.3. Splat expression – attribútumok lekérése több példányból

A splat expression rövidített szintaxis, amellyel egy gyűjtemény minden elemének azonos attribútumát kérheted le.

~~~hcl
variable "servers" {
  type = list(object({
    name = string
    size = string
  }))

  default = [
    { name = "web-1", size = "small" },
    { name = "web-2", size = "medium" },
    { name = "web-3", size = "large" }
  ]
}

locals {
  server_names = var.servers[*].name
}
~~~

A [*] minden listaelemen végighalad, és az elem name attribútumát gyűjti össze. A splat rövidebb, mint az alábbi, vele egyenértékű for expression:

~~~hcl
[for server in var.servers : server.name]
~~~

A splat lista és tuple esetén használható. Mapekhez és összetettebb átalakításokhoz a for expression az általánosabb megoldás.

## 10.4. count – számozott példányok

A count meta-argumentum egy resource vagy module blokkból meghatározott számú példányt hoz létre.

~~~hcl
resource "terraform_data" "worker" {
  count = 3

  input = "worker-${count.index}"
}
~~~

A Terraform három példányt kezel:

- terraform_data.worker[0]
- terraform_data.worker[1]
- terraform_data.worker[2]

A count.index az aktuális példány nulláról induló indexe. A count értéke nemnegatív egész szám, amelynek a tervezési szakaszban ismertnek kell lennie. Nem alapozhatod olyan resource-attribútumra, amely csak az apply során válik ismertté.

### 10.4.1. count lista alapján

~~~hcl
variable "service_names" {
  type    = list(string)
  default = ["api", "worker", "scheduler"]
}

resource "terraform_data" "service" {
  count = length(var.service_names)

  input = var.service_names[count.index]
}
~~~

A length a lista elemszámát adja vissza. A count.index segítségével minden példány a lista megfelelő elemét kapja.

### 10.4.2. A count indexelésének következményei

A count a példányokat sorszámmal azonosítja, nem az általuk képviselt üzleti elemmel. Ha a lista közepéről törölsz elemet, a mögötte álló elemek indexe eltolódik.

| Index | Eredeti érték |
|---:|---|
| 0 | api |
| 1 | worker |
| 2 | scheduler |

A worker eltávolítása után a scheduler a korábbi [2] címről [1] címre kerül. Ez a címek és a state-ben tárolt objektumok összevetése alapján nem kívánt módosításokat vagy cseréket eredményezhet.

A count akkor megfelelő, ha a példányok valóban felcserélhetők, és az index szerinti azonosítás természetes. Stabil, saját azonosítóval rendelkező elemekhez általában a for_each jobb.

### 10.4.3. Feltételes példánylétrehozás

~~~hcl
variable "create_audit_record" {
  type    = bool
  default = false
}

resource "terraform_data" "audit" {
  count = var.create_audit_record ? 1 : 0

  input = "audit-record"
}
~~~

Ha a változó false, a resource-nak nincs példánya. Ha true, létrejön a terraform_data.audit[0].

Ha count szerepel a blokkban, a példányra indexszel hivatkozol. A [0] csak akkor érvényes, ha a példány létezik; opcionális resource esetén a hivatkozást a 9. fejezetben tanult feltételes kifejezéssel védd.

## 10.5. for_each – példányok kulcs alapján

A for_each egy map minden kulcsához vagy egy string set minden eleméhez külön példányt hoz létre.

~~~hcl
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
~~~

A példánycímek:

- terraform_data.service["api"]
- terraform_data.service["worker"]
- terraform_data.service["scheduler"]

A each.key az aktuális map kulcsa, az each.value pedig a hozzá tartozó érték.

### 10.5.1. for_each string set használatával

~~~hcl
variable "regions" {
  type    = set(string)
  default = ["eu-central", "eu-west", "us-east"]
}

resource "terraform_data" "region" {
  for_each = var.regions

  input = each.key
}
~~~

Set esetén az each.key és az each.value ugyanazt a stringet tartalmazza. A set nem őrzi meg a lista sorrendjét, és az ismétlődő elemeket eltávolítja.

A for_each nem alakítja át automatikusan a listát setté. Ehhez használd a toset függvényt:

~~~hcl
for_each = toset(var.region_list)
~~~

### 10.5.2. A for_each kulcsainak ismertnek kell lenniük

A Terraformnak a terv elkészítésekor tudnia kell, milyen kulcsokkal azonosítja a példányokat. A map kulcsai vagy a set elemei ezért már a tervezési szakaszban legyenek ismertek. Ne használj olyan resource-attribútumot példánykulcsként, amely csak az apply során jön létre.

A for_each értéke nem lehet sensitive, mert a Terraform a példánykulcsokat megjeleníti a tervben és az erőforráscímekben. Titkos adatot ne használj példányazonosítóként.

### 10.5.3. Példányok címzése

~~~hcl
terraform_data.service["api"].output
~~~

A for_each-szel létrehozott példányra a kulcsával hivatkozol. A kulcs megváltoztatása a példány címét is megváltoztatja, ezért stabil azonosítót válassz, ne gyakran változó megjelenítési nevet.

## 10.6. count vagy for_each?

| Szempont | count | for_each |
|---|---|---|
| Példányazonosító | Nulláról induló index | Map-kulcs vagy set-elem |
| Bemeneti érték | Nemnegatív egész szám | Map vagy string set |
| Hivatkozás | resource.name[0] | resource.name["key"] |
| Tipikus használat | Közel azonos példányok | Saját kulccsal azonosított példányok |
| Lista közepéről törlés | Az indexek eltolódhatnak | A többi kulcs változatlan maradhat |
| Egyedi konfiguráció | Indexből származtatott érték | each.value alapján |

Egyszerű döntési szabály:

- Használj count-ot, ha meghatározott számú, közel azonos példányra van szükséged.
- Használj for_each-t, ha az elemeknek stabil kulcsuk vagy azonosítójuk van, és a konfigurációjuk eltérhet.
- Ha név szerint azonosított elemeket kezelsz, a map vagy set általában jobb alap, mint egy indexelt lista.

Egy resource vagy module blokkon belül a count és a for_each nem használható együtt.

## 10.7. dynamic blokk – ismétlődő beágyazott blokkok

A for expression értékeket állít elő, a count és a for_each különálló resource- vagy module-példányokat hoz létre. Egyik sem generál egy resource-on belül ismétlődő beágyazott blokkokat. Erre szolgál a dynamic blokk.

Példa az AWS provider aws_security_group resource-típusával:

~~~hcl
variable "ingress_rules" {
  type = map(object({
    port        = number
    protocol    = string
    cidr_blocks = list(string)
  }))

  default = {
    http = {
      port        = 80
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/8"]
    }
    https = {
      port        = 443
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/8"]
    }
  }
}

resource "aws_security_group" "example" {
  name = "example"

  dynamic "ingress" {
    for_each = var.ingress_rules
    iterator = rule

    content {
      from_port   = rule.value.port
      to_port     = rule.value.port
      protocol    = rule.value.protocol
      cidr_blocks = rule.value.cidr_blocks
    }
  }
}
~~~

Ez a példa az AWS provider sémáját használja, ezért a futtatásához az AWS provider és annak megfelelő konfigurációja szükséges.

A dynamic blokk részei:

- A dynamic "ingress" címke megadja, milyen típusú beágyazott blokk jön létre.
- A for_each megadja a bejárandó gyűjteményt.
- Az iterator nevet ad az aktuális elem ideiglenes objektumának. Ha elhagyod, az iterátor neve alapértelmezés szerint a dinamikus blokk címkéje.
- A content blokk tartalmazza a generált beágyazott blokk argumentumait.

A példában a rule.key a map kulcsa, a rule.value pedig a szabály adatait tartalmazó objektum.

### 10.7.1. Mikor ne használj dynamic blokkot?

A dynamic blokk csak olyan beágyazott blokkot generálhat, amelyet az adott resource, data source, provider vagy provisioner sémája támogat. Nem használható meta-argumentumok, például lifecycle vagy provisioner blokkok dinamikus előállítására.

Ne használj dynamic blokkot egyszerű argumentumok előállítására, és ne bonyolítsd vele a konfigurációt, ha néhány statikus beágyazott blokk olvashatóbb. Akkor indokolt, ha a blokkok száma és tartalma valóban változó bemenettől függ.

## 10.8. Gyakori hibák és javításuk

| Hiba | Ok | Javítás |
|---|---|---|
| A for_each listát kap | Mapet vagy string setet vár | Használj mapet vagy toset függvénnyel előállított setet |
| A for_each kulcsa plan során ismeretlen | A példánycím nem határozható meg tervezéskor | A kulcsokat ismert bemeneti értékekből képezd |
| A for_each sensitive értéket kap | A példánykulcsok láthatók a tervben és a címekben | Csak nem érzékeny azonosítókat használj |
| A lista közepéről törölt elem eltolja a count indexeit | A példányokat sorszám azonosítja | Stabil kulcsú elemeknél válts for_each használatára |
| count = 0 mellett [0] hivatkozás szerepel | Nem létezik nulladik példány | Védd a hivatkozást feltételes kifejezéssel |
| Egy blokkban count és for_each is szerepel | A két meta-argumentum kizárja egymást | Válassz egyetlen példánykezelési módot |
| A for expression mapje ismétlődő kulcsot állít elő | Több elem ugyanahhoz a kulcshoz tartozik | Használj csoportosító jelölést |
| A dynamic blokk nem várt blokkot generál | A blokk neve vagy tartalma nem felel meg a provider sémájának | Ellenőrizd a resource hivatalos provider-dokumentációját |

## 10.9. Gyakorlófeladatok és teljes megoldások

A feladatok a Terraform 1.4.0 vagy újabb verziójának beépített terraform_data resource-típusát használják. Nem szükséges külső provider vagy felhőfiók. A terraform apply a helyi Terraform state-et módosítja, de a feladatok nem hoznak létre felhőinfrastruktúrát.

Minden feladatot külön munkakönyvtárban oldj meg. A parancsok futtatása előtt inicializáld a munkakönyvtárat:

~~~bash
terraform init -backend=false
~~~

### 1. feladat – Lista átalakítása

**Cél:** listaelemek átalakítása új listává.

**Feladat:** deklarálj egy service_names stringlistát api, worker és scheduler elemekkel. Készíts local értéket, amely nagybetűssé alakítja a neveket, majd outputot az eredményről.

**Megoldás és indoklás:**

~~~hcl
variable "service_names" {
  type    = list(string)
  default = ["api", "worker", "scheduler"]
}

locals {
  upper_service_names = [
    for name in var.service_names : upper(name)
  ]
}

output "upper_service_names" {
  value = local.upper_service_names
}
~~~

A for expression minden listaelemet átad az upper függvénynek, majd az eredményeket új listába gyűjti.

### 2. feladat – Lista szűrése

**Cél:** for expression használata if feltétellel.

**Feladat:** deklarálj egy ports numberlistát a 80, 443, 8080 és 9090 értékekkel. Készíts local értéket, amely csak az 1024 alatti portokat tartalmazza, majd outputot az eredményről.

**Megoldás és indoklás:**

~~~hcl
variable "ports" {
  type    = list(number)
  default = [80, 443, 8080, 9090]
}

locals {
  privileged_ports = [
    for port in var.ports : port
    if port < 1024
  ]
}

output "privileged_ports" {
  value = local.privileged_ports
}
~~~

Csak azok a portok kerülnek az eredménybe, amelyekre a port < 1024 feltétel igaz. Az eredmény [80, 443].

### 3. feladat – Három resource létrehozása count segítségével

**Cél:** számozott resource-példányok létrehozása.

**Feladat:** hozz létre három terraform_data.worker példányt. Az egyes példányok input értéke tartalmazza az indexet. Készíts outputot, amely az összes példány output attribútumát listaként jeleníti meg.

**Megoldás és indoklás:**

~~~hcl
resource "terraform_data" "worker" {
  count = 3

  input = "worker-${count.index}"
}

output "worker_values" {
  value = terraform_data.worker[*].output
}
~~~

A count.index értéke rendre 0, 1 és 2. A splat expression a példányok output attribútumait egy listába gyűjti.

### 4. feladat – Példányok létrehozása for_each map alapján

**Cél:** kulccsal azonosított példányok létrehozása.

**Feladat:** deklarálj egy services mapet az api, worker és scheduler kulcsokkal, stringleírásokkal. Hozz létre minden kulcshoz egy terraform_data.service példányt. Az input tartalmazza a kulcsot és a leírást.

**Megoldás és indoklás:**

~~~hcl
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
~~~

A for_each minden map kulcshoz egy példányt rendel. Az output új mapet állít elő a példányok kimenetéből.

### 5. feladat – Lista átalakítása for_each számára

**Cél:** lista átalakítása string setté, majd példányok létrehozása.

**Feladat:** deklarálj egy regions stringlistát három régióval. A terraform_data.region resource minden egyedi régióhoz hozzon létre egy példányt a toset függvény használatával. Készíts outputot a példányok kimenetéről.

**Megoldás és indoklás:**

~~~hcl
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
~~~

A toset eltávolítja az ismétlődő elemeket, és nem őrzi meg a lista sorrendjét. A for_each minden egyedi elemhez külön példányt hoz létre.

### 6. feladat – count és for_each összehasonlítása

**Cél:** a példánycímek és az azonosítási módok megértése.

**Feladat:** modellezd ugyanazt a három szolgáltatást először count, majd for_each használatával, külön resource-blokkokban. Írd le a példánycímeket, és magyarázd el, mi történik a worker eltávolításakor.

**Megoldás és indoklás:**

~~~hcl
variable "service_names" {
  type    = list(string)
  default = ["api", "worker", "scheduler"]
}

resource "terraform_data" "count_service" {
  count = length(var.service_names)
  input = var.service_names[count.index]
}

variable "services" {
  type = map(string)
  default = {
    api       = "HTTP API"
    worker    = "Background worker"
    scheduler = "Scheduled jobs"
  }
}

resource "terraform_data" "each_service" {
  for_each = var.services
  input    = each.value
}
~~~

A count címek indexet használnak, a for_each címek a map kulcsait. A lista közepéről eltávolított elem eltolhatja a mögötte álló indexeket; a worker mapkulcs törlése nem változtatja meg az api és scheduler címét. A két meta-argumentumot egyetlen blokkon belül nem szabad együtt használni.

### 7. feladat – Map csoportosítása

**Cél:** ismétlődő kulcsok csoportosítása for expressionnel.

**Feladat:** deklarálj egy users mapet, amely felhasználónevekhez osztálynevet rendel. Készíts local értéket, amely osztályonként listába gyűjti a felhasználókat, majd outputot az eredményről.

**Megoldás és indoklás:**

~~~hcl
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
~~~

A map kulcsa az osztály neve, értéke pedig az adott osztályhoz tartozó felhasználónevek listája. A csoportosító jelölés több értéket rendelhet ugyanahhoz a kulcshoz.

### 8. feladat – dynamic blokk értelmezése

**Cél:** dinamikus beágyazott blokkok működésének felismerése.

**Feladat:** vizsgáld meg a 10.7. pont AWS security group példáját. Magyarázd el, mit jár be a for_each, mit jelent az iterator = rule, és melyik rész határozza meg a generált ingress blokkok tartalmát. A példát ne futtasd le AWS provider és tesztkörnyezet nélkül.

**Megoldás és indoklás:**

A for_each = var.ingress_rules a map minden elemén végighalad. Az iterator = rule a rule nevet adja az aktuális elem objektumának. A rule.key az aktuális mapkulcs, a rule.value a szabály adatait tartalmazó objektum. A content blokk argumentumaiból áll elő minden egyes ingress beágyazott blokk.

A dynamic blokk nem hoz létre önálló resource-példányt: egy már létező resource konfigurációján belül generál ismétlődő blokkokat.

## 10.10. Összefoglalás

A Terraform iterációs eszközei eltérő feladatokat oldanak meg:

- A for expression meglévő gyűjteményből új listát, tuple-t, mapet vagy objektumot állít elő.
- A for expression if feltétellel szűrni is tud.
- A mapet előállító for expression csoportosító jelöléssel összegyűjtheti az azonos kulcshoz tartozó értékeket.
- A splat expression egy gyűjtemény minden elemének azonos attribútumát gyűjti össze.
- A count számozott resource- és module-példányokat hoz létre.
- A for_each map vagy string set elemeihez rendel külön példányokat.
- A for_each kulcsainak vagy set-elemeinek a tervezési szakaszban ismertnek kell lenniük.
- Stabil azonosítójú elemekhez általában a for_each alkalmasabb, mint a count.
- Egy blokkon belül a count és a for_each nem használható együtt.
- A dynamic blokk ismétlődő beágyazott blokkokat generál, nem önálló resource-példányokat.

### Tanulási ellenőrzőpont

1. Mi a különbség a for expression és a count között?
2. Hogyan alakítasz át egy lista minden elemét egy új értékké?
3. Hogyan szűröd a for expression eredményét if feltétellel?
4. Hogyan jársz be egy mapet úgy, hogy a kulcs és az érték is rendelkezésre álljon?
5. Mire szolgál a csoportosító jelölés a mapet előállító for expressionben?
6. Mit jelent a splat expressionben a [*]?
7. Hogyan hivatkozol egy count-tal létrehozott példányra?
8. Miért okozhat nem kívánt változást a lista közepéről törölt elem count használatakor?
9. Milyen típusú értéket fogad el a for_each?
10. Miért kell a for_each kulcsainak már a tervezéskor ismertnek lenniük?
11. Mikor célszerű count helyett for_each-t választani?
12. Mire használható a dynamic blokk, és miben különbözik a for expressiontől?

Ha ezekre válaszolni tudsz, és a feladatokat önállóan meg tudod oldani, készen állsz a 11. fejezetre, amely a Terraform beépített függvényeit tárgyalja.

## Hivatalos források és további olvasnivaló

1. **For Expressions:** https://developer.hashicorp.com/terraform/language/expressions/for
2. **Splat Expressions:** https://developer.hashicorp.com/terraform/language/expressions/splat
3. **count meta-argument:** https://developer.hashicorp.com/terraform/language/meta-arguments/count
4. **for_each meta-argument:** https://developer.hashicorp.com/terraform/language/meta-arguments/for_each
5. **Dynamic Blocks:** https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks
6. **Resource Block Reference:** https://developer.hashicorp.com/terraform/language/block/resource
7. **Module Block Reference:** https://developer.hashicorp.com/terraform/language/block/module
