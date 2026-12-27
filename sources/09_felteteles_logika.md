# 9. Feltételes logika

*Conditional expressions, comparison and logical operators, conditional resource creation*

## A fejezet célja

A Terraform-konfigurációban gyakran kell egy értéket feltétel alapján kiválasztani, vagy eldönteni, hogy egy adott erőforrásra szükség van-e. A feltételes logika segítségével a konfiguráció a bemeneti értékekhez és a környezethez igazítható anélkül, hogy külön konfigurációs fájlokat kellene fenntartani minden esetre.

Ebben a fejezetben megismered az összehasonlító és logikai operátorokat, a feltételes kifejezések szintaxisát, valamint azt, hogyan lehet feltétel alapján opcionális resource-példányt létrehozni a `count` meta-argumentummal.

A fejezet végére képes leszel:
- összehasonlító kifejezéseket írni;
- több feltételt logikai operátorokkal összekapcsolni;
- értéket választani a feltételes kifejezés segítségével;
- feltételeket olvasható `locals` értékekbe szervezni;
- resource létrehozását `count` segítségével feltételhez kötni;
- helyesen hivatkozni a nulla vagy egy példánnyal rendelkező resource-ra;
- felismerni a feltételes logikával kapcsolatos gyakori típus- és kiértékelési hibákat.

**Előfeltétel:** az 5. fejezet adattípusai, a 6. fejezet input variable-jei, a 7. fejezet locals és outputs elemei, valamint a 8. fejezet resource-hivatkozásai. A példák a Terraform 1.4.0 vagy újabb verziójának beépített `terraform_data` resource-típusát használják, így külső provider és felhőfiók nélkül kipróbálhatók.

## 9.1. Miért van szükség feltételes logikára?

A konfigurációkban gyakran előfordul, hogy egy érték a környezettől vagy egy bemeneti beállítástól függ. Például:
- fejlesztői környezetben kisebb gépméretet, éles környezetben nagyobbat választunk;
- csak éles környezetben kapcsolunk be egy kiegészítő szolgáltatást;
- egy opcionális erőforrást csak akkor hozunk létre, ha a felhasználó engedélyezte;
- egy beállítás értékét két lehetséges lehetőség közül választjuk ki.

A Terraformban a feltételes logika két fő feladatra használható:

1. **Érték kiválasztása:** a feltétel eredményétől függően más értéket adunk vissza.
2. **Resource-példányok számának meghatározása:** a feltétel alapján egy resource-ból nulla, egy vagy több példányt hozunk létre.

Az első feladatra a feltételes kifejezés szolgál. A másodikhoz gyakran a `count` meta-argumentumot használjuk.

A `count` meta-argumentummal nemcsak feltételesen hozhatunk létre egy erőforrást, hanem több példányt is kezelhetünk. A többpéldányos használatot, a `count.index` működését és a `for_each`-szel való összehasonlítást a következő, 10. fejezet mutatja be részletesen.

## 9.2. Összehasonlító operátorok

Az összehasonlító operátorok két értéket hasonlítanak össze, és logikai (`bool`) eredményt adnak.

| Operátor | Jelentés | Példa |
|---|---|---|
| `==` | Egyenlő | `var.environment == "prod"` |
| `!=` | Nem egyenlő | `var.environment != "dev"` |
| `<` | Kisebb | `var.instance_count < 5` |
| `<=` | Kisebb vagy egyenlő | `var.instance_count <= 5` |
| `>` | Nagyobb | `var.instance_count > 1` |
| `>=` | Nagyobb vagy egyenlő | `var.instance_count >= 2` |

Az egyenlőségi operátorok (`==` és `!=`) értékek egyenlőségét vizsgálják. A rendezési összehasonlító operátorokat (`<`, `<=`, `>`, `>=`) számértékek összehasonlítására használd.

Példa:

```hcl
variable "environment" {
  type    = string
  default = "test"
}

variable "instance_count" {
  type    = number
  default = 2
}

locals {
  is_production       = var.environment == "prod"
  needs_extra_capacity = var.instance_count > 2
}
```

A `local.is_production` akkor `true`, ha az `environment` értéke pontosan `"prod"`. A `local.needs_extra_capacity` akkor `true`, ha a példányszám nagyobb kettőnél.

A Terraform a típuskonverziós szabályai szerint bizonyos összehasonlítások előtt automatikusan konvertálhat értékeket, de erre ne építs olvashatósági vagy működési szempontból fontos feltételeket. Törekedj azonos típusú értékek összehasonlítására.

## 9.3. Logikai operátorok

A logikai operátorok logikai értékeket kapcsolnak össze vagy fordítanak meg. Három operátort használhatsz:

| Operátor | Jelentés | Eredmény |
|---|---|---|
| `&&` | ÉS (AND) | Akkor `true`, ha mindkét feltétel igaz |
| `\|\|` | VAGY (OR) | Akkor `true`, ha legalább az egyik feltétel igaz |
| `!` | NEM (NOT) | Megfordítja a logikai értéket |

### 9.3.1. ÉS – `&&`

Az ÉS operátor akkor ad `true` eredményt, ha mindkét oldali feltétel igaz:

```hcl
locals {
  production_monitoring = (
    var.environment == "prod" &&
    var.enable_monitoring
  )
}
```

A `production_monitoring` csak akkor igaz, ha a környezet `"prod"`, és a monitoringot is engedélyezték.

### 9.3.2. VAGY – `||`

A VAGY operátor akkor ad `true` eredményt, ha legalább az egyik feltétel igaz:

```hcl
locals {
  needs_alerting = (
    var.environment == "prod" ||
    var.environment == "staging"
  )
}
```

A példában a riasztás akkor szükséges, ha a környezet éles vagy staging.

### 9.3.3. NEM – `!`

A NEM operátor egy logikai kifejezés eredményét fordítja meg:

```hcl
locals {
  monitoring_disabled = !var.enable_monitoring
}
```

Ha a `var.enable_monitoring` értéke `true`, akkor a `local.monitoring_disabled` értéke `false`, és fordítva.

### 9.3.4. Összetett feltételek

Több logikai operátort is használhatsz ugyanabban a kifejezésben:

```hcl
variable "environment" {
  type    = string
  default = "prod"
}

variable "enable_monitoring" {
  type    = bool
  default = true
}

variable "maintenance_mode" {
  type    = bool
  default = false
}

locals {
  create_alerting = (
    var.environment == "prod" &&
    var.enable_monitoring &&
    !var.maintenance_mode
  )
}
```

A riasztási konfiguráció csak éles környezetben, bekapcsolt monitoring mellett, karbantartási módon kívül jön létre.

Az összetett feltételeket bontsd több sorra, és használj zárójeleket, ha azok javítják az olvashatóságot. Ne próbálj egyetlen hosszú kifejezésbe minden üzleti szabályt belezsúfolni. A nehezebben áttekinthető feltételeket nevezd el a `locals` blokkban.

## 9.4. Operátorok kiértékelési sorrendje

Ha egy kifejezésben többféle operátort használsz, a Terraform meghatározott sorrendben értékeli ki őket. A feltételes logika szempontjából fontos sorrend:

1. `!` – logikai tagadás;
2. összehasonlító operátorok: `<`, `<=`, `>`, `>=`;
3. egyenlőségi operátorok: `==`, `!=`;
4. `&&` – logikai ÉS;
5. `||` – logikai VAGY.

Például:

```hcl
locals {
  should_deploy = (
    var.environment == "prod" ||
    var.environment == "staging" &&
    var.approved
  )
}
```

A zárójelek nélkül a `&&` magasabb prioritású, mint a `||`. Ezért a kifejezés így értelmeződik:

```hcl
locals {
  should_deploy = (
    var.environment == "prod" ||
    (var.environment == "staging" && var.approved)
  )
}
```

Ha az üzleti szabály más sorrendet kíván, zárójelekkel tedd egyértelművé. Ne hagyatkozz arra, hogy az olvasó fejből ismeri az operátorok prioritását.

## 9.5. Feltételes kifejezés

A feltételes kifejezés (conditional expression) egy feltétel alapján választ két érték közül.

Általános szintaxisa:

```hcl
feltétel ? igaz_érték : hamis_érték
```

- Ha a feltétel `true`, a kifejezés az `igaz_érték` eredményét adja.
- Ha a feltétel `false`, a kifejezés a `hamis_érték` eredményét adja.

Egyszerű példa:

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  instance_type = var.environment == "prod" ? "large" : "small"
}
```

Ha az `environment` értéke `"prod"`, a `local.instance_type` értéke `"large"`. Minden más értéknél `"small"`.

### 9.5.1. A két eredmény típusának kompatibilisnek kell lennie

A feltételes kifejezés mindkét ága egyetlen eredménytípust határoz meg. Ezért a két lehetséges érték típusának azonosnak vagy automatikusan közös típusra konvertálhatónak kell lennie.

Helyes példa:

```hcl
locals {
  replica_count = var.environment == "prod" ? 3 : 1
}
```

Mindkét ág számértéket ad.

A következő példa viszont nem jó tervezés:

```hcl
locals {
  selected_value = var.use_number ? 3 : "three"
}
```

A két ág eltérő típusú értéket ad. A Terraform bizonyos esetekben automatikus típuskonverzióval közös típust tud kialakítani, de erre ne építs. Ha string eredményt szeretnél, konvertáld kifejezetten a számot:

```hcl
locals {
  selected_value = var.use_number ? tostring(3) : "three"
}
```

A feltételes kifejezések típusára ugyanazok az alapelvek érvényesek, amelyeket az 5. fejezetben megismertél.

### 9.5.2. Feltételes kifejezés értékek kiválasztására

A feltételes kifejezést használhatod például környezetfüggő beállításokhoz:

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  instance_count = var.environment == "prod" ? 3 : 1
  enable_backups = var.environment == "prod" ? true : false
  service_tier   = var.environment == "prod" ? "premium" : "standard"
}
```

A `enable_backups` esetében a feltételes kifejezés helyett közvetlenül a feltételt is használhatnád:

```hcl
locals {
  enable_backups = var.environment == "prod"
}
```

Ha a feltétel két logikai érték közül választ, általában felesleges a `? true : false` forma. A feltétel maga már logikai értéket ad.

### 9.5.3. Több feltétel egymásba ágyazása

A feltételes kifejezések egymásba ágyazhatók, de a túlzott egymásba ágyazás nehezen olvasható konfigurációt eredményez.

```hcl
locals {
  instance_type = (
    var.environment == "prod" ? "large" :
    var.environment == "staging" ? "medium" :
    "small"
  )
}
```

A példa éles környezetben `large`, staging környezetben `medium`, minden más környezetben `small` értéket választ.

Ha sok lehetséges érték közül kell választani, mérlegeld a map használatát vagy a később tanult függvényeket. A feltételes kifejezést tartsd röviden és áttekinthetően.

## 9.6. Feltétel alapján opcionális resource létrehozása

A feltételes kifejezés nem hoz létre és nem töröl resource-példányt. Erre a resource blokk `count` meta-argumentuma használható.

A `count` egy nemnegatív egész számot vár:
- `0`: a resource-nak nincs példánya;
- `1`: egy példány jön létre;
- `2` vagy nagyobb érték: több példány jön létre.

Ha egy resource-t csak egy feltétel teljesülésekor szeretnél létrehozni, a `count` értékét a feltételes kifejezéssel `1`-re vagy `0`-ra állítsd.

```hcl
variable "create_audit_record" {
  type    = bool
  default = false
}

resource "terraform_data" "audit" {
  count = var.create_audit_record ? 1 : 0

  input = {
    purpose = "audit"
    enabled = true
  }
}
```

Ha a `create_audit_record` értéke `true`, létrejön a `terraform_data.audit[0]` példány. Ha `false`, a resource-nak egyetlen példánya sem lesz.

A `terraform_data` ebben a példában csak a Terraform state-ben nyilvántartott adatot kezel; külső infrastruktúrát nem hoz létre. A `count` működése ugyanígy alkalmazható provider által kezelt resource-okra is.

### 9.6.1. Hivatkozás a count-tal létrehozott resource-ra

A `count`-tal létrehozott példányok címének indexelését a 8.3.1. pont mutatta be. Opcionális resource esetén különösen fontos, hogy csak létező példányra hivatkozz. A nulladik példány címe például:

```hcl
terraform_data.audit[0].output
```

Ez a hivatkozás csak akkor érvényes, ha létezik a nulladik példány. Ha a `count` értéke `0`, nincs `terraform_data.audit[0]`.

Ezért az opcionális resource-ra mutató outputot is feltételesen kell megadni:

```hcl
output "audit_record" {
  value = var.create_audit_record ? terraform_data.audit[0].output : null
}
```

Ha a feltétel hamis, az output értéke `null`. Ha igaz, a resource példányának output attribútumát adja vissza.

A resource hivatkozásának minden használatakor gondolj arra, hogy a példány valóban létezik-e. A `count = 0` mellett a `[0]` indexre történő közvetlen hivatkozás érvénytelen.

### 9.6.2. A count értékének előre ismertnek kell lennie

A Terraformnak a resource-műveletek végrehajtása előtt meg kell határoznia, hány példányt kezeljen. Ezért a `count` értékének a tervezési szakaszban ismertnek kell lennie.

A `count` értéke származhat input variable-ből, local value-ból vagy más olyan kifejezésből, amelynek eredménye a terv elkészítésekor ismert. Nem alapozhatod olyan resource-attribútumra, amely csak az apply során létrejövő külső objektumtól függ, és ezért a tervezéskor még ismeretlen.

A feltétel legyen egyértelmű és a konfiguráció bemeneteiből meghatározható.

## 9.7. A feltételek szervezése locals értékekkel

Ha ugyanazt a feltételt több helyen használod, érdemes egy beszédes nevű local value-ba szervezni.

```hcl
variable "environment" {
  type    = string
  default = "prod"
}

variable "enable_monitoring" {
  type    = bool
  default = true
}

locals {
  is_production       = var.environment == "prod"
  monitoring_enabled = local.is_production && var.enable_monitoring
  instance_count      = local.is_production ? 3 : 1
}

resource "terraform_data" "monitoring" {
  count = local.monitoring_enabled ? 1 : 0

  input = {
    environment = var.environment
    tier        = local.is_production ? "critical" : "standard"
  }
}

output "instance_count" {
  value = local.instance_count
}
```

A konfigurációban a feltételek neve önmagában is elmagyarázza a szabályt. A `local.is_production` és a `local.monitoring_enabled` újrafelhasználható, így nem kell ugyanazt az összetett kifejezést több helyen megismételni.

Ne hozz létre local értéket minden egyszerű összehasonlításhoz. Akkor érdemes külön nevet adni egy feltételnek, ha többször használod, vagy a név érdemben javítja a konfiguráció olvashatóságát.

## 9.8. Gyakori hibák és javításuk

| Hiba | Ok | Javítás |
|---|---|---|
| A feltétel nem logikai értéket ad | A feltételes kifejezés első része nem `bool` | Használj összehasonlítást vagy logikai kifejezést |
| A feltételes kifejezés két ága eltérő típusú | A Terraform nem tud egyértelmű eredménytípust meghatározni | Adj kompatibilis típusú értékeket, szükség esetén használj explicit konverziót |
| `&&` helyett \|\| szerepel | A feltétel logikája nem a kívánt üzleti szabályt fejezi ki | Írd le külön a feltételeket, és ellenőrizd az igaz/hamis eseteket |
| Zárójelek nélkül félreérthető az összetett feltétel | Az operátorok prioritása eltérő | Használj zárójeleket és több soros formázást |
| `count = 0` mellett a konfiguráció a `[0]` példányra hivatkozik | Nem létezik ilyen példány | Védd a hivatkozást feltételes kifejezéssel, vagy kezeld a példánygyűjteményt megfelelően |
| A `count` értéke apply közben válna ismertté | A Terraformnak a tervezéskor kell ismernie a példányszámot | A `count` értékét ismert bemenetekből számítsd ki |
| Felesleges `? true : false` szerepel | A feltétel már eleve logikai eredményt ad | Használd közvetlenül a feltételt |
| Túl sok egymásba ágyazott feltételes kifejezés szerepel | A logika nehezen követhető | Bontsd kisebb feltételekre, vagy használj áttekinthető map-alapú megoldást |

## 9.9. Gyakorlófeladatok és teljes megoldások

A feladatok a Terraform 1.4.0 vagy újabb verziójának beépített `terraform_data` resource típusát használják. Nem szükséges külső provider vagy felhőfiók. A `terraform apply` a helyi Terraform state-et módosítja, de a példák nem hoznak létre felhőinfrastruktúrát. Minden feladatot külön munkakönyvtárban oldj meg, hogy a korábbi feladatok state-je és konfigurációja ne zavarja a következőt.

### 1. feladat – Környezetfüggő érték kiválasztása

**Cél:** feltételes kifejezés használata egyszerű értékválasztásra.

**Feladat:** deklarálj egy `environment` nevű string változót `"dev"` alapértékkel. Készíts egy `locals` blokkot, amely a `service_tier` értékét `"premium"`-ra állítja, ha a környezet `"prod"`, egyébként pedig `"standard"` értéket ad. Készíts outputot az eredmény megjelenítésére.

**Megoldás és indoklás:**

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  service_tier = var.environment == "prod" ? "premium" : "standard"
}

output "service_tier" {
  value = local.service_tier
}
```

A feltétel a környezet nevét hasonlítja össze a `"prod"` stringgel. Ha egyezés van, a local értéke `"premium"`; minden más esetben `"standard"`. A `terraform apply` után az output a state-ben tárolt root outputok között jelenik meg.

### 2. feladat – Több feltétel összekapcsolása

**Cél:** az `&&`, `||` és `!` operátorok használata.

**Feladat:** deklarálj `environment`, `enable_monitoring` és `maintenance_mode` változókat. A monitoring csak akkor legyen aktív, ha a környezet `"prod"` vagy `"staging"`, a monitoring engedélyezett, és nincs karbantartási mód. Az eredményt egy `locals` értékben tárold, majd készíts róla outputot.

**Megoldás és indoklás:**

```hcl
variable "environment" {
  type    = string
  default = "prod"
}

variable "enable_monitoring" {
  type    = bool
  default = true
}

variable "maintenance_mode" {
  type    = bool
  default = false
}

locals {
  supported_environment = (
    var.environment == "prod" ||
    var.environment == "staging"
  )

  monitoring_active = (
    local.supported_environment &&
    var.enable_monitoring &&
    !var.maintenance_mode
  )
}

output "monitoring_active" {
  value = local.monitoring_active
}
```

A `supported_environment` akkor igaz, ha a környezet a két támogatott érték valamelyike. A `monitoring_active` csak akkor igaz, ha ez a feltétel, az engedélyező változó és a karbantartási módot kizáró feltétel egyszerre teljesül.

### 3. feladat – Számértékek összehasonlítása

**Cél:** összehasonlító operátorok használata.

**Feladat:** deklarálj egy `requested_replicas` nevű number változót `2` alapértékkel. Készíts egy `locals` blokkot, amelyben a `needs_scaling` értéke igaz, ha a példányszám nagyobb kettőnél. Készíts outputot mind a bemeneti számról, mind a logikai eredményről.

**Megoldás és indoklás:**

```hcl
variable "requested_replicas" {
  type    = number
  default = 2
}

locals {
  needs_scaling = var.requested_replicas > 2
}

output "requested_replicas" {
  value = var.requested_replicas
}

output "needs_scaling" {
  value = local.needs_scaling
}
```

A `>` operátor két számot hasonlít össze, eredménye `bool`. A `2` alapértéknél a `needs_scaling` értéke `false`; három vagy több példányszámnál `true`.

### 4. feladat – Opcionális terraform_data resource

**Cél:** resource létrehozásának feltételhez kötése a `count` meta-argumentummal.

**Feladat:** deklarálj egy `create_audit_record` bool változót `false` alapértékkel. Hozz létre egy `terraform_data.audit` resource-t úgy, hogy csak akkor legyen egy példánya, ha a változó értéke igaz. A resource `input` értéke legyen egy object, amely tartalmazza az `"audit"` célt és az engedélyezett állapotot. Készíts outputot, amely létező példány esetén visszaadja a resource kimenetét, egyébként `null`.

**Megoldás és indoklás:**

```hcl
variable "create_audit_record" {
  type    = bool
  default = false
}

resource "terraform_data" "audit" {
  count = var.create_audit_record ? 1 : 0

  input = {
    purpose = "audit"
    enabled = true
  }
}

output "audit_record" {
  value = var.create_audit_record ? terraform_data.audit[0].output : null
}
```

A `count` értéke hamis bemenetnél nulla, igaz bemenetnél egy. Emiatt az output feltételes kifejezése csak akkor hivatkozik a `terraform_data.audit[0]` példányra, ha az létrejön. Az output másik ága `null`, ha nincs példány.

Próbáld ki mindkét esetet a `terraform plan` paranccsal: először hagyd a változó alapértékét, majd add meg a `-var="create_audit_record=true"` értéket.

### 5. feladat – Több szintű környezetválasztás

**Cél:** egymásba ágyazott feltételes kifejezés áttekinthető használata.

**Feladat:** deklarálj egy `environment` változót `"dev"` alapértékkel. A `locals` blokkban válassz `"large"` gépméretet éles, `"medium"` gépméretet staging, és `"small"` gépméretet minden más környezet esetén. Készíts outputot.

**Megoldás és indoklás:**

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  instance_size = (
    var.environment == "prod" ? "large" :
    var.environment == "staging" ? "medium" :
    "small"
  )
}

output "instance_size" {
  value = local.instance_size
}
```

A Terraform először az első feltételt értékeli ki. Ha az hamis, a második feltételt vizsgálja. Ha az is hamis, az utolsó ág értéke lesz az eredmény. Három környezetnél ez még áttekinthető; sok lehetséges érték esetén célszerű más megoldást választani.

### 6. feladat – Feltétel újrafelhasználása

**Cél:** összetett feltétel elnevezése és több helyen történő felhasználása.

**Feladat:** deklarálj `environment` és `enable_monitoring` változókat. Készíts `locals` értéket `monitoring_enabled` néven, amely csak éles környezetben és engedélyező változó mellett igaz. Használd ezt az értéket egy `terraform_data.monitoring` resource `count` meta-argumentumában, és készíts outputot arról, hogy a monitoring aktív-e.

**Megoldás és indoklás:**

```hcl
variable "environment" {
  type    = string
  default = "prod"
}

variable "enable_monitoring" {
  type    = bool
  default = true
}

locals {
  monitoring_enabled = (
    var.environment == "prod" &&
    var.enable_monitoring
  )
}

resource "terraform_data" "monitoring" {
  count = local.monitoring_enabled ? 1 : 0

  input = {
    environment = var.environment
    purpose     = "monitoring"
  }
}

output "monitoring_enabled" {
  value = local.monitoring_enabled
}
```

A feltétel egyetlen local value-ban szerepel, ezért a konfiguráció többi része a beszédes `local.monitoring_enabled` névre hivatkozik. A resource csak akkor kap egy példányt, ha mindkét feltétel teljesül. Az output a döntés eredményét teszi elérhetővé.

## 9.10. Összefoglalás

Ebben a fejezetben a Terraform feltételes logikáját ismerted meg.

- Az összehasonlító operátorok értékek egyenlőségét vagy számszerű viszonyát vizsgálják, és logikai eredményt adnak.
- A `&&`, `||` és `!` operátorokkal több feltételt kapcsolhatsz össze vagy fordíthatsz meg.
- A feltételes kifejezés (`feltétel ? igaz_érték : hamis_érték`) két érték közül választ; a két ág típusának kompatibilisnek kell lennie.
- A `count` meta-argumentummal egy resource létrehozását feltételhez kötheted. A `count = 0` azt jelenti, hogy nincs resource-példány.
- A `count`-tal létrehozott resource példányaira indexszel hivatkozol, ezért a nulla példányos esetet külön kezelned kell.
- A feltételeket beszédes local value-kba szervezheted, ha ez javítja az olvashatóságot.

### Tanulási ellenőrzőpont

A fejezet végére tudnod kell:
- megkülönböztetni az összehasonlító és logikai operátorokat;
- értelmezni egy összetett logikai kifejezés kiértékelési sorrendjét;
- feltételes kifejezéssel értéket választani;
- felismerni a két ág közötti típuseltérésből eredő hibát;
- feltétel alapján nulla vagy egy resource-példányt létrehozni;
- biztonságosan kezelni a `count = 0` esetet.

## Hivatalos források és további olvasnivaló

1. [Conditional Expressions – Terraform Language](https://developer.hashicorp.com/terraform/language/expressions/conditionals)
2. [Arithmetic and Logical Operators – Terraform Language](https://developer.hashicorp.com/terraform/language/expressions/operators)
3. [count Meta-Argument – Terraform Language](https://developer.hashicorp.com/terraform/language/meta-arguments/count)
4. [Resource Block Reference – Terraform Language](https://developer.hashicorp.com/terraform/language/block/resource)
5. [terraform_data Resource – Terraform Language](https://developer.hashicorp.com/terraform/language/resources/terraform-data)
