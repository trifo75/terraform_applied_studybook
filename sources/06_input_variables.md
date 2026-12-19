# 6. Input Variables – bemeneti változók

## A fejezet célja

A bemeneti változók (input variables) teszik lehetővé, hogy egy Terraform-modul konfigurációját a HCL-fájlok módosítása nélkül lehessen testre szabni. Ugyanaz a konfiguráció használható például fejlesztői, teszt- és éles környezetben, ha a környezetenként eltérő értékeket változókon keresztül kapja meg.

Ebben a fejezetben megismered a bemeneti változók deklarálását, értékadását, ellenőrzését és biztonságosabb kezelését. Az 5. fejezetben megismert adattípusokra építünk.

A fejezet végére képes leszel:
- megtervezni egy modul bemeneti felületét;
- helyesen használni a `variable` blokk argumentumait;
- megkülönböztetni a kötelező és az alapértékkel rendelkező változókat;
- értéket adni változóknak parancssorból, környezeti változóból és tfvars fájlból;
- értelmezni az értékforrások precedenciasorrendjét;
- validációs szabályokat írni;
- megérteni a `sensitive`, `nullable` és – a megfelelő Terraform-verziótól – az `ephemeral` beállítás szerepét;
- felismerni a bemenetek kezelésével kapcsolatos gyakori hibákat.

**Előfeltétel:** a korábbi fejezetekben megismert Terraform CLI és HCL-alapok, valamint az 5. fejezet adattípusai. A példák provider nélküli konfigurációkkal is kipróbálhatók, nem igényelnek felhőfiókot.

## 6.1. Mi az input variable?

A bemeneti változó (input variable) a modul paramétere: olyan értéket képvisel, amelyet a modul használója adhat meg. A változó deklarációja meghatározza, milyen típusú adatot vár a modul, a konfigurációban pedig a `var.` előtaggal hivatkozhatsz az aktuális értékére.

A root module változója több külső forrásból is kaphat értéket, például a `-var` vagy `-var-file` parancssori kapcsolóval, `TF_VAR_` kezdetű környezeti változóból, illetve automatikusan betöltött vagy külön megadott tfvars fájlból. Ha egyik forrás sem ad értéket, a `default` argumentumban megadott alapérték lép érvénybe. Ha nincs alapérték és más forrás sem szolgáltat értéket, a változó kötelező bemenet.

A `variable` deklarációja önmagában nem hoz létre erőforrást vagy önálló state-objektumot. A változó értéke sem kerül automatikusan a state-be pusztán attól, hogy deklaráltad vagy megadtad. Ha a konfiguráció az értéket egy state-ben tárolt elem, például egy resource attribútumának vagy egy root module outputnak a meghatározására használja, a felhasznált érték vagy az abból számított eredmény megjelenhet a state-ben. Ezért a változóba adott érzékeny értékek kezelésénél a state védelmére is figyelni kell.

Egy modulon belül a változó értékére a `var.` előtaggal hivatkozunk:

```hcl
variable "environment" {
  type    = string
  default = "test"
}

output "selected_environment" {
  value = var.environment
}
```

A `variable "environment"` blokk deklarálja a változót. A `var.environment` kifejezés a változó aktuális értékére hivatkozik. A változó neve a modulon belül egyedi kell legyen.

A bemeneti változók a modul külső felületének (module interface) részei. Segítségükkel a modul használója anélkül módosíthatja a konfiguráció beállításait, hogy a modul HCL-fájljait át kellene írnia. Nem szükséges azonban minden rögzített értékből változót készíteni. Azokat a beállításokat érdemes változóként megadni, amelyek értéke a különböző futtatások, környezetek vagy felhasználók esetén eltérhet.

### Root module és child module

A root module az a modul, amelynek könyvtárában a Terraform CLI-parancsokat futtatod. A benne deklarált változók értékét például parancssori kapcsolóval, környezeti változóval vagy tfvars fájlból adhatod meg.

A child module-t egy másik modul a `module` blokkal hívja meg. A hívó modul ebben a blokkban adja át a child module bemeneti változóinak értékét:

```hcl
module "application" {
  source = "./modules/application"

  name        = "catalog"
  environment = var.environment
}
```

A példában a `name` és az `environment` argumentum a child module azonos nevű bemeneti változójának ad értéket. A child module változóit nem állíthatod be közvetlenül a root module `-var` kapcsolójával. Ehelyett a root module saját változóinak értékét a `module` blokk argumentumaiban adod tovább.

## 6.2. A variable blokk felépítése

A változót a `variable` blokkal deklarálod. A blokk címkéje a változó neve:

```hcl
variable "instance_count" {
  description = "A példányok kívánt száma."
  type        = number
  default     = 2
}
```

A legfontosabb argumentumok:

| Argumentum | Szerep | Kötelező? |
|---|---|---|
| `description` | A változó célját és elvárt értékét írja le | Nem |
| `type` | Meghatározza az elfogadott típuskorlátozást | Nem, de ajánlott |
| `default` | Alapértéket ad, ha más forrás nem szolgáltat értéket | Nem |
| `validation` | Egyedi feltételt ellenőriz | Nem |
| `sensitive` | Érzékenynek jelöli az értéket | Nem |
| `nullable` | Meghatározza, lehet-e maga a változó null | Nem |
| `ephemeral` | Megakadályozza, hogy az érték state- vagy plan-fájlba kerüljön | Nem, Terraform 1.10-től |

A Terraform újabb verziói további változóargumentumokat is támogathatnak. A fejezet az általános modulfejlesztés legfontosabb beállításaira összpontosít; verziófüggő funkcióknál külön jelezzük a minimális verziót.

### 6.2.1. Név és description

A változó neve a `variable` blokk címkéje. Legyen rövid, egyértelmű és a célját kifejező. A neve a modulon belül egyedi, és érvényes HCL-azonosító kell legyen.

A `description` szöveges magyarázatot ad a változó céljáról és az elvárt értékről:

```hcl
variable "deployment_region" {
  description = "A telepítés célrégiója, például eu-central-1."
  type        = string
}
```

A description nem validáció: önmagában nem korlátozza az elfogadott értékeket. Arra szolgál, hogy a modul használója és a későbbi karbantartó megértse a változó jelentését.

### 6.2.2. type

A `type` argumentum rögzíti a változó típuskorlátozását. Használhatók az 5. fejezetben megismert primitív, collection és structural típusok:

```hcl
variable "project_name" {
  type = string
}

variable "replica_count" {
  type = number
}

variable "feature_enabled" {
  type = bool
}

variable "subnet_ids" {
  type = list(string)
}

variable "resource_tags" {
  type = map(string)
}
```

A típuskorlátozás segít a hibás típusú bemenetek korai felismerésében, és dokumentálja a modul elvárásait. Általános gyakorlatként minden változóhoz adj meg pontos típust. A típus nélküli változó elfogad bármilyen típust, ezért a konfiguráció kevésbé egyértelművé válik.

### 6.2.3. default és kötelező változók

Ha a változóhoz nem adsz meg `default` argumentumot, akkor a változó értékét kötelező megadni. A Terraform interaktív futtatáskor bekérheti az értéket, vagy más bemeneti forrásból olvashatja be.

```hcl
variable "environment" {
  description = "A célkörnyezet neve."
  type        = string
}
```

Ha nincs érték megadva, és a futtatás nem interaktív, a Terraform hibával leállhat, mert nem tudja meghatározni a változó értékét.

A `default` argumentum ezzel szemben alapértéket ad:

```hcl
variable "instance_count" {
  description = "A kívánt példányszám."
  type        = number
  default     = 2
}
```

Ha más értékforrás nem ad meg `instance_count` értéket, a Terraform a 2-t használja. Ha a változóhoz külső forrásból érték érkezik, az felülírja az alapértéket.

A `default` értékének illeszkednie kell a megadott típuskorlátozáshoz. A default kifejezés nem hivatkozhat más konfigurációs objektumokra; önálló, statikus alapértéket kell megadnia.

**Tervezési szempont:** csak akkor adj alapértéket, ha az valóban ésszerű és biztonságos alapértelmezés. Egy célrégió vagy példányszám esetében ez a projekt függvényében elfogadható lehet; egy jelszó esetében általában nem.

## 6.3. Értékadás a root module változóinak

A root module változói többféle forrásból kaphatnak értéket. A legfontosabbak:
- parancssori `-var` kapcsoló;
- parancssori `-var-file` kapcsoló;
- automatikusan betöltött változódefiníciós fájlok;
- a `TF_VAR_` kezdetű környezeti változók;
- a változó `default` argumentuma;
- HCP Terraform esetén a workspace-ben vagy variable setben megadott értékek.

A következő alfejezetekben ezeket vesszük sorra.

### 6.3.1. Értékadás a -var kapcsolóval

Egyetlen változó értékét közvetlenül a CLI-parancsban is megadhatod:

```bash
terraform plan -var="environment=test"
terraform plan -var="instance_count=3"
```

Több változót több `-var` kapcsolóval adhatsz meg:

```bash
terraform plan \
  -var="environment=test" \
  -var="instance_count=3"
```

A `-var` formátuma `név=érték`. A CLI-parancsban megadott összetett értékek idézőjelezése és escape-elése shellfüggő lehet. Összetett objektumok vagy hosszabb konfigurációk esetén általában áttekinthetőbb a tfvars fájl használata.

A `-var` alkalmas egyszeri felülírásra, de érzékeny adatot ne adj át könnyelműen közvetlenül a parancssorban. A parancs bekerülhet a shell előzményeibe, és bizonyos rendszereken a futó folyamat argumentumai is láthatók lehetnek.

### 6.3.2. Értékadás -var-file kapcsolóval

A `-var-file` egy változódefiníciós fájl betöltésére szolgál:

```bash
terraform plan -var-file="test.tfvars"
```

A fájl neve tetszőleges lehet, ha explicit módon adod meg a `-var-file` kapcsolóval. A `.tfvars` fájl HCL-szerű értékadásokat tartalmaz, nem `variable` blokkokat:

```hcl
environment    = "test"
instance_count = 2
monitoring     = true
```

A változókat továbbra is a modul `.tf` fájljaiban deklarálod. A tfvars fájl csak értékeket rendel a deklarált változókhoz.

A `-var-file` különösen hasznos, ha több környezethez külön bemeneti fájlokat szeretnél fenntartani:

```text
environments/
  dev.tfvars
  test.tfvars
  prod.tfvars
```

Például:

```bash
terraform plan -var-file="environments/dev.tfvars"
terraform plan -var-file="environments/prod.tfvars"
```

A tfvars fájlokban tárolhatók a nem titkos konfigurációs értékek. A titkos adatokat viszont mindig biztonságos, megfelelő hozzáférés-védelemmel ellátott helyen tárold. Titkokat tartalmazó fájlt ne tölts fel nyilvános vagy illetéktelenek által is elérhető Git-tárolóba.

### 6.3.3. Automatikusan betöltött tfvars fájlok

A Terraform a root module munkakönyvtárában automatikusan betölti a következő nevű fájlokat:
- `terraform.tfvars`;
- `terraform.tfvars.json`;
- `*.auto.tfvars`;
- `*.auto.tfvars.json`.

A `terraform.tfvars` és a `terraform.tfvars.json` fájl neve kötött. Az `*.auto.tfvars` és `*.auto.tfvars.json` mintának megfelelő fájlok automatikusan betöltődnek; több ilyen fájl esetén a Terraform lexikografikus fájlnév-sorrendben dolgozza fel őket.

Példa egy automatikusan betöltött fájlra:

```hcl
# test.auto.tfvars
environment    = "test"
instance_count = 2
```

A JSON formátumú változófájlban a változónevek a JSON objektum kulcsai:

```json
{
  "environment": "test",
  "instance_count": 2,
  "monitoring": true
}
```

A JSON fájl például `terraform.tfvars.json` vagy `test.auto.tfvars.json` néven használható.

**Fontos:** a tfvars fájl nem általános Terraform-konfigurációs fájl. Nem helyezhetsz el benne `variable`, `resource`, `locals` vagy `output` blokkot. Ezek deklarációja a modul konfigurációs fájljaiba tartozik.

### 6.3.4. Környezeti változók: TF_VAR_

A Terraform a `TF_VAR_` előtagú környezeti változókat is felhasználhatja root module bemeneti változóinak értékadására. A prefix után a Terraform-változó neve következik.

Például Linux vagy macOS shellben:

```bash
export TF_VAR_environment="test"
export TF_VAR_instance_count="2"

terraform plan
```

PowerShellben:

```powershell
$env:TF_VAR_environment = "test"
$env:TF_VAR_instance_count = "2"

terraform plan
```

Az összetett típusok környezeti változóként történő átadása nehezebben olvasható és shellfüggő lehet. Egyszerű string, number és bool bemeneteknél kényelmes, összetett adatokhoz általában a tfvars fájl áttekinthetőbb.

A környezeti változó csak abban a környezetben érhető el, amelyben beállítottad, valamint az onnan elindított programok számára. A beállítás módja shellenként és CI-rendszerenként eltérhet.

## 6.4. Az értékforrások precedenciája

Ugyanaz a root module változó több forrásból is kaphatna értéket. Ilyenkor a Terraform precedenciasorrendet alkalmaz: a magasabb prioritású forrásból származó érték felülírja az alacsonyabb prioritású forrás értékét.

A Terraform CLI dokumentációja szerinti általános sorrend, a legmagasabb prioritástól a legalacsonyabb felé:

1. HCP Terraform változók, valamint a parancssori `-var` és `-var-file` értékek; a parancssori kapcsolók a megadásuk sorrendjében érvényesülnek.
2. `*.auto.tfvars` és `*.auto.tfvars.json` fájlok, lexikografikus fájlnév-sorrendben.
3. `terraform.tfvars.json`.
4. `terraform.tfvars`.
5. `TF_VAR_name` környezeti változók.
6. A `variable` blokk `default` argumentuma.

Példa: a konfigurációban a default érték `"dev"`, a `terraform.tfvars` fájlban `"test"`, a `prod.auto.tfvars` fájlban pedig `"prod"` szerepel. Ha a parancssorban nincs további felülírás, a `prod.auto.tfvars` értéke lesz érvényes.

A parancssori felülírás még ezt is felülírja:

```bash
terraform plan -var="environment=staging"
```

Ebben a példában az érvényes érték `"staging"`.

**Gyakorlati következmény:** ha nem érted, miért nem a várt értékkel fut a konfiguráció, ellenőrizd az összes lehetséges bemeneti forrást és azok prioritását. A fájlok puszta megléte is befolyásolhatja a futtatást.

Ha több `-var` vagy `-var-file` kapcsolót adsz meg, a később megadott parancssori érték élvez elsőbbséget a korábbiakkal szemben. Ugyanazt a változót egyetlen bemeneti forráson belül ne deklaráld többször.

## 6.5. Változók validálása

A típuskorlátozás azt ellenőrzi, hogy a bemenet típusa megfelel-e az elvárásnak. Azt azonban nem feltétlenül ellenőrzi, hogy az érték a projekt szempontjából érvényes-e.

Például a `number` típus elfogadja a negatív számot is, de példányszámként a negatív érték értelmetlen. Ilyen szabályokhoz használható a `validation` blokk.

A validáció a változó deklarációján belül helyezkedik el:

```hcl
variable "instance_count" {
  description = "A példányok kívánt száma."
  type        = number

  validation {
    condition     = var.instance_count >= 1 && var.instance_count <= 5
    error_message = "Az instance_count értéke 1 és 5 közé essen."
  }
}
```

A validáció két kötelező argumentuma:
- `condition`: olyan kifejezés, amelynek eredménye true vagy false;
- `error_message`: a felhasználónak megjelenített hibaüzenet, ha a feltétel nem teljesül.

A Terraform a változó típusellenőrzése mellett a validációs feltételt is kiértékeli. Ha a feltétel hamis, a tervkészítés nem folytatható sikeresen, és megjelenik az általad megadott hibaüzenet.

### 6.5.1. Megengedett értékek ellenőrzése

Ha egy string csak előre meghatározott értékeket vehet fel, használhatod a `contains` függvényt:

```hcl
variable "environment" {
  description = "A célkörnyezet neve."
  type        = string

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Az environment csak dev, test vagy prod lehet."
  }
}
```

A `contains(list, value)` akkor ad true értéket, ha a lista tartalmazza a megadott értéket. A fenti szabály három környezetnevet engedélyez.

### 6.5.2. Szöveghossz ellenőrzése

A `length` függvény segítségével szövegek és gyűjtemények hosszát ellenőrizheted:

```hcl
variable "project_name" {
  description = "A projekt rövid neve."
  type        = string

  validation {
    condition     = length(var.project_name) >= 3 && length(var.project_name) <= 20
    error_message = "A project_name hossza 3 és 20 karakter között legyen."
  }
}
```

A feltétel legalább 3 és legfeljebb 20 karakteres nevet engedélyez. Ez a példa csak a hosszúságot ellenőrzi, a karakterkészletet nem.

### 6.5.3. Számérték tartományának ellenőrzése

A számértékeknél közvetlen összehasonlító operátorokat használhatsz:

```hcl
variable "retention_days" {
  description = "A megőrzési idő napokban."
  type        = number

  validation {
    condition     = var.retention_days >= 1 && var.retention_days <= 90
    error_message = "A retention_days értéke 1 és 90 közé essen."
  }
}
```

A feltétel a megadott tartományon kívüli értékeket elutasítja. Ha egész számra is szükség van, ezt külön feltétellel kell ellenőrizni; a `number` típus önmagában tört számot is megenged.

### 6.5.4. Formátum ellenőrzése regex és can segítségével

A `regex` függvény reguláris kifejezést illeszt egy szövegre. Ha nincs illeszkedés, a függvény hibát ad. Ezért használjuk validációs feltételekben a `can` függvénnyel együtt: a `can` azt ellenőrzi, hogy a `regex` kifejezés hibamentesen kiértékelhető-e.

```hcl
variable "project_code" {
  description = "Kisbetűvel kezdődő, betűket és számokat tartalmazó projektazonosító."
  type        = string

  validation {
    condition     = can(regex("^[a-z][a-z0-9-]{2,15}$", var.project_code))
    error_message = "A project_code 3–16 karakteres legyen, kisbetűvel kezdődjön, és csak kisbetűt, számot vagy kötőjelet tartalmazzon."
  }
}
```

A reguláris kifejezés a teljes stringet ellenőrzi a `^` és `$` horgonyokkal. Az első karakter kisbetű, ezt 2–15 kisbetű, szám vagy kötőjel követheti.

A reguláris kifejezések összetettek lehetnek. Csak akkor használj ilyen szabályt, ha valóban szükséges; egyszerű megengedett értéklistánál a `contains` olvashatóbb.

### 6.5.5. Több validációs szabály

Egy változóhoz több `validation` blokk is tartozhat. Ez akkor lehet hasznos, ha több, külön megfogalmazható feltételt szeretnél ellenőrizni:

```hcl
variable "service_name" {
  type = string

  validation {
    condition     = length(var.service_name) >= 3
    error_message = "A service_name legalább 3 karakter legyen."
  }

  validation {
    condition     = can(regex("^[a-z][a-z0-9-]*$", var.service_name))
    error_message = "A service_name kisbetűvel kezdődjön, és csak kisbetűt, számot vagy kötőjelet tartalmazzon."
  }
}
```

A validációs feltételek a típuskorlátozást egészítik ki, nem helyettesítik azt. A típus a szerkezetet, a validáció a megengedett értéktartományt vagy formátumot ellenőrzi.

**Verziómegjegyzés:** Terraform 1.9.0-tól a `validation` blokk feltételében a vizsgált változón kívül más konfigurációs értékekre is hivatkozhatsz. Ilyen például egy másik bemeneti változó, egy `locals` érték vagy egy data source értéke. A Terraform 1.9.0 előtti verziókban a validációs feltétel csak az éppen vizsgált változóra hivatkozhatott. A fejezet példái a saját változójukat ellenőrzik, ezért régebbi Terraform-verziókkal is használhatók.

## 6.6. Érzékeny változók: sensitive

A `sensitive = true` jelölés azt közli a Terraformmal, hogy a változó értékét érzékeny adatként kezelje, és a szokásos CLI-kimenetekben rejtse el.

```hcl
variable "admin_password" {
  description = "Az adminisztrátori hozzáférés jelszava."
  type        = string
  sensitive   = true
}
```

A Terraform a változóból származó értékeket is érzékenyként kezelheti. A plan és apply kimenetében a konkrét érték helyett például `(sensitive value)` jelenhet meg.

### 6.6.1. Mit nem jelent a sensitive?

A `sensitive = true` **nem titkosítás**, és nem garantálja, hogy az érték sehol nem tárolódik.

A jelölés önmagában:
- nem titkosítja a state fájlt;
- nem titkosítja a mentett plan fájlt;
- nem akadályozza meg, hogy a state-hez megfelelő jogosultsággal hozzáférő személy megismerje az értéket;
- nem védi meg a titkot, ha azt a konfiguráció más módon kiírja vagy továbbítja;
- nem helyettesíti a megfelelő secret management megoldást.

A state és a plan érzékeny adatokat tartalmazhat. Ezért gondoskodni kell a backend megfelelő hozzáférés-védelméről, az adatok titkosításáról, a jogosultságok szabályozásáról, valamint a CI/CD naplók és a mentett fájlok biztonságos kezeléséről.

A `sensitive` jelölés a megjelenítést szabályozza, nem az érték minden lehetséges tárolási és hozzáférési útját.

### 6.6.2. Érzékeny outputok

Ha egy output érzékeny értéket ad vissza, a Terraform megköveteli az érzékenység megfelelő jelölését:

```hcl
variable "admin_password" {
  type      = string
  sensitive = true
}

output "admin_password" {
  value     = var.admin_password
  sensitive = true
}
```

Az output `sensitive = true` beállítása elrejti az értéket a szokásos outputmegjelenítésből. Ez továbbra sem titkosítja a state-et. Aki jogosult a state olvasására, az az értékhez is hozzáférhet.

### 6.6.3. Titkok átadása

Titkokat ne tárolj verziókezelt tfvars fájlban, és ne írj be valódi jelszót a példákba. A titkok átadásához használj a környezetedhez illeszkedő, védett secret management megoldást. A környezeti változó is csak átadási mechanizmus: önmagában nem titkos tároló.

Kerüld a titkok közvetlen parancssori megadását, mert azok megjelenhetnek shell-előzményekben, folyamatlistákban vagy automatizálási naplókban. A Terraform state hozzáférését minden esetben korlátozd, és használd a backend által biztosított titkosítási és hozzáférés-vezérlési lehetőségeket.

## 6.7. Null értékek és nullable

A változó `nullable` argumentuma azt határozza meg, hogy maga a változó felveheti-e a `null` értéket.

Alapértelmezés szerint a `nullable` értéke true:

```hcl
variable "description" {
  type     = string
  nullable = true
  default  = "Managed by Terraform"
}
```

Ha egy változó null értéket is kaphat, a hívó explicit null értékkel felülírhatja az alapértéket.

Ha nem szeretnéd megengedni a null értéket:

```hcl
variable "environment" {
  type     = string
  nullable = false
  default  = "test"
}
```

A `nullable = false` biztosítja, hogy maga a változó ne legyen null. Ez nem jelenti azt, hogy az üres string vagy más, de nem null érték automatikusan érvénytelen; az ilyen tartalmi szabályokat külön validációval kell ellenőrizni.

Összetett típusoknál a `nullable = false` a teljes változó értékére vonatkozik. A belső attribútumok vagy elemek null értéke külön kérdés, amelyet az adott típus és a konfiguráció kezelése határoz meg.

Az `optional(...)` és a `nullable` nem ugyanaz:
- az `optional(...)` az object egy adott attribútumának elhagyhatóságát szabályozza;
- a `nullable` a teljes input variable null értékének megengedését szabályozza.

Az opcionális object attribútumokat az 5. fejezet mutatta be részletesen.

## 6.8. Ephemeral változók – rövid életű bemenetek

A Terraform 1.10-es verziójától elérhető az `ephemeral = true` változóargumentum. Az ephemeral változó értéke a futtatás közben felhasználható, de a Terraform nem írja bele a state és a plan fájlokba.

```hcl
variable "session_token" {
  description = "Rövid életű hozzáférési token."
  type        = string
  ephemeral   = true
}
```

Az ephemeral változó olyan ideiglenes adatokhoz lehet hasznos, amelyekre a futtatás során szükség van, de nem szabad őket a state-ben vagy a mentett plan fájlban tárolni.

Az ephemeral értékek csak meghatározott kontextusokban használhatók, például:
- provider konfigurációban;
- más ephemeral változóban;
- ephemeral resource-ban;
- resource write-only argumentumában, ha az adott argumentum ezt támogatja;
- ephemeral outputban, ahol a Terraform-verzió és a konfiguráció ezt lehetővé teszi.

Nem használhatsz tetszőleges helyen ephemeral értéket. A Terraform ellenőrzi, hogy az érték csak megengedett kontextusba kerüljön.

### 6.8.1. sensitive és ephemeral összehasonlítása

| Szempont | sensitive | ephemeral |
|---|---|---|
| CLI-kimenetben elrejti az értéket | Igen | Nem ez az elsődleges cél |
| State fájlba kerülhet | Igen | Nem |
| Mentett plan fájlba kerülhet | Igen | Nem |
| Felhasználás | Érzékeny adatok megjelenítésének korlátozása | Rövid életű adatok tárolásának elkerülése |
| Elérhetőség | A változóargumentum része | Terraform 1.10-től |

A két jelölés eltérő problémát old meg. A sensitive az érték megjelenítését korlátozza, az ephemeral pedig meghatározott feltételekkel megakadályozza a state- és plan-fájlba írást. Egyik sem helyettesíti a megfelelő titokkezelési és hozzáférés-védelmi gyakorlatot.

## 6.9. Változók tervezése és gyakori hibák

### 6.9.1. Jó változófelület kialakítása

A modul változóit a ténylegesen módosuló döntések alapján tervezd meg:
- minden változó kapjon egyértelmű nevet és leírást;
- minden változóhoz adj pontos típust;
- csak indokolt esetben adj alapértéket;
- a megengedett értékeket validációval korlátozd;
- az érzékeny adatokat jelöld sensitive-ként, és védd a state-et;
- ne tegyél minden belső részletet a modul külső felületére;
- a környezetenként eltérő értékeket külön, dokumentált bemeneti fájlokban kezeld.

### 6.9.2. Gyakori hibák

| Hiba | Ok | Javítás |
|---|---|---|
| Hiányzó kötelező változó | Nincs default és nem érkezik külső érték | Adj értéket valamelyik bemeneti forrásból |
| Hibás típusú érték | A bemenet nem felel meg a type korlátozásnak | Ellenőrizd a típusdeklarációt és az átadott értéket |
| A várt default nem érvényesül | Egy magasabb prioritású forrás felülírja | Ellenőrizd a tfvars fájlokat, környezeti és CLI-értékeket |
| A tfvars fájlban blokkot deklarálsz | A fájl értékadásra szolgál, nem moduldeklarációra | A változóblokkokat a .tf fájlban tartsd |
| A validation feltétele hibás | A feltétel nem bool eredményt ad vagy hibára fut | Használj megfelelő kifejezést és szükség esetén can függvényt |
| A sensitive érték megjelenik a state-ben | A sensitive nem titkosítja a state-et | Védd a backendet és korlátozd a hozzáférést |
| Titok kerül a Git repositoryba | A titkos értéket tartalmazó tfvars fájlt commitoltad | Használj titokkezelőt, és gondoskodj a kiszivárgott titok cseréjéről |
| Ephemeral érték nem használható egy helyen | Az adott kontextus nem támogatja az ephemeral értéket | Helyezd át támogatott kontextusba, vagy tervezz más adatátadást |

## 6.10. Gyakorlófeladatok és teljes megoldások

A feladatok provider nélküli Terraform-konfigurációkkal dolgoznak. Nem hoznak létre felhőerőforrást. A parancsok a változók értékadását, validációját és a konfiguráció ellenőrzését mutatják be. Ha új munkakönyvtárban dolgozol, az első tervkészítés előtt egyszer futtasd a `terraform init -backend=false` parancsot. A későbbi feladatok ugyanebben a könyvtárban ezt az inicializált környezetet feltételezik.

### 1. feladat – Kötelező és alapértékes változó

**Cél:** kötelező és default értékkel rendelkező változó deklarálása.

**Feladat:** készíts két változót:
- `environment`: kötelező string, amelynek nincs default értéke;
- `instance_count`: number, alapértéke 2.

Készíts outputot mindkét változóhoz. Adj értéket az environment változónak a parancssorban.

**Megoldás és indoklás:**

A `main.tf`:

```hcl
variable "environment" {
  description = "A célkörnyezet neve."
  type        = string
}

variable "instance_count" {
  description = "A kívánt példányszám."
  type        = number
  default     = 2
}

output "environment" {
  value = var.environment
}

output "instance_count" {
  value = var.instance_count
}
```

A parancs:

```bash
terraform plan -var="environment=test"
```

Az environment értéke kötelező, ezért a parancsban megadtuk. Az instance_count értékét nem adtuk meg, így a Terraform a default értéket használja. Mivel nincs resource, a terv nem tartalmaz infrastruktúra-létrehozást.

### 2. feladat – Környezeti tfvars fájl

**Cél:** külön változófájl használata környezetenként.

**Feladat:** deklaráld az `environment` és `instance_count` változókat. Készíts `test.tfvars` fájlt a tesztkörnyezet értékeivel, majd futtasd a tervkészítést a `-var-file` kapcsolóval.

**Megoldás és indoklás:**

A `main.tf`:

```hcl
variable "environment" {
  description = "A célkörnyezet neve."
  type        = string
}

variable "instance_count" {
  description = "A példányok kívánt száma."
  type        = number
  default     = 1
}

output "environment" {
  value = var.environment
}

output "instance_count" {
  value = var.instance_count
}
```

A `test.tfvars`:

```hcl
environment    = "test"
instance_count = 2
```

A parancs:

```bash
terraform plan -var-file="test.tfvars"
```

A `-var-file` betölti a megadott fájl értékadásait. Az instance_count default értékét a fájlban megadott 2 felülírja. A fájl nem tartalmaz variable blokkot, csak értékadásokat.

### 3. feladat – Automatikusan betöltött változófájl

**Cél:** automatikus tfvars betöltés megértése.

**Feladat:** használd az `environment` változót default nélkül. Készíts `test.auto.tfvars` fájlt, amelyben az értéke `"test"`. Futtasd a tervkészítést külön `-var-file` kapcsoló nélkül.

**Megoldás és indoklás:**

A `main.tf`:

```hcl
variable "environment" {
  type = string
}

output "environment" {
  value = var.environment
}
```

A `test.auto.tfvars`:

```hcl
environment = "test"
```

A parancs:

```bash
terraform plan
```

A Terraform automatikusan betölti a `*.auto.tfvars` mintának megfelelő fájlt a root module munkakönyvtárából. Ezért az environment változó értéke rendelkezésre áll explicit `-var-file` kapcsoló nélkül is.

### 4. feladat – Környezeti változó használata

**Cél:** TF_VAR_ előtagú környezeti változóval értéket adni.

**Feladat:** deklaráld a kötelező `environment` string változót. Állítsd be az értékét környezeti változóval, majd készíts tervet.

**Megoldás és indoklás:**

A `main.tf`:

```hcl
variable "environment" {
  type = string
}

output "environment" {
  value = var.environment
}
```

Linux vagy macOS:

```bash
export TF_VAR_environment="test"
terraform plan
```

PowerShell:

```powershell
$env:TF_VAR_environment = "test"
terraform plan
```

A Terraform a `TF_VAR_` előtag utáni név alapján rendeli a környezeti változót a megfelelő root module input variable-höz. A shell szintaxisától függően a változó beállításának módja eltér.

### 5. feladat – Megengedett környezetek validálása

**Cél:** contains függvény és validation blokk használata.

**Feladat:** deklaráld az `environment` string változót. Csak a `dev`, `test` és `prod` értékeket engedélyezd. Készíts outputot az értékhez.

**Megoldás és indoklás:**

```hcl
variable "environment" {
  description = "A célkörnyezet neve."
  type        = string

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Az environment csak dev, test vagy prod lehet."
  }
}

output "environment" {
  value = var.environment
}
```

A `contains` megvizsgálja, hogy a megadott lista tartalmazza-e a változó értékét. Ha például `staging` értéket adsz meg, a validáció meghiúsul, és a saját hibaüzenet jelenik meg.

Ellenőrzés:

```bash
terraform plan -var="environment=dev"
terraform plan -var="environment=staging"
```

Az első érték átmegy a validáción, a második nem. A második parancsot külön futtasd; a validációs hiba a kívánt működés része.

### 6. feladat – Számérték validálása

**Cél:** numerikus tartomány ellenőrzése.

**Feladat:** készíts `retention_days` nevű number változót. Az elfogadható érték 1 és 90 közé essen. Készíts outputot, és próbálj ki érvényes, illetve érvénytelen értéket.

**Megoldás és indoklás:**

```hcl
variable "retention_days" {
  description = "A megőrzési idő napokban."
  type        = number

  validation {
    condition     = var.retention_days >= 1 && var.retention_days <= 90
    error_message = "A retention_days értéke 1 és 90 közé essen."
  }
}

output "retention_days" {
  value = var.retention_days
}
```

Ellenőrző parancsok:

```bash
terraform plan -var="retention_days=30"
terraform plan -var="retention_days=120"
```

A 30 teljesíti a feltételt, a 120 kívül esik az engedélyezett tartományon. A number típus tört számot is megenged; ha csak egész napok elfogadhatók, további egészszám-ellenőrzésre is szükség van.

### 7. feladat – Sensitive változó

**Cél:** érzékeny változó és érzékeny output jelölése.

**Feladat:** deklarálj `admin_password` nevű string változót `sensitive = true` beállítással. Készíts az értékére hivatkozó, szintén érzékenyként jelölt outputot. Ne használj valódi jelszót.

**Megoldás és indoklás:**

```hcl
variable "admin_password" {
  description = "Tesztérték az érzékeny bemenet bemutatásához."
  type        = string
  sensitive   = true
}

output "admin_password" {
  value     = var.admin_password
  sensitive = true
}
```

Teszteléshez használj kitalált értéket, például:

```bash
terraform plan -var="admin_password=example-not-a-real-secret"
```

A sensitive jelölés a szokásos CLI-kimenetben elrejti az értéket. A state és a mentett plan fájl ettől még érzékeny adatot tartalmazhat. A példában használt tesztérték nem valódi titok; éles jelszót ne adj át közvetlenül parancssori kapcsolóval.

### 8. feladat – Precedenciasorrend vizsgálata

**Cél:** több értékforrás prioritásának megértése.

**Feladat:** deklaráld az `environment` változót `"dev"` default értékkel. Készíts `terraform.tfvars` fájlt `"test"` értékkel, valamint `prod.auto.tfvars` fájlt `"prod"` értékkel. Készíts outputot, majd futtasd a tervet először kapcsoló nélkül, utána parancssori felülírással.

**Megoldás és indoklás:**

A `main.tf`:

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

output "environment" {
  value = var.environment
}
```

A `terraform.tfvars`:

```hcl
environment = "test"
```

A `prod.auto.tfvars`:

```hcl
environment = "prod"
```

Első futtatás:

```bash
terraform plan
```

A `prod.auto.tfvars` magasabb prioritású, mint a `terraform.tfvars`, ezért az érvényes érték `"prod"`.

Második futtatás:

```bash
terraform plan -var="environment=staging"
```

A parancssori `-var` magasabb prioritású, ezért az érvényes érték `"staging"`. A precedencia működésének megfigyeléséhez a példában nincs validation blokk, amely a staging értéket elutasítaná.

### 9. feladat – Teljes bemeneti felület kialakítása

**Cél:** típus, alapérték, validáció és több bemeneti forrás együttes használata.

**Feladat:** készíts provider nélküli konfigurációt a következő változókkal:
- `application_name`: string, kötelező, legalább 3 karakter;
- `environment`: string, default `"test"`, csak `dev`, `test` vagy `prod`;
- `replica_count`: number, default 2, 1 és 5 közötti érték;
- `monitoring_enabled`: bool, default true.

Készíts outputot mindegyik változóhoz. Adj értéket az application_name változónak egy `test.tfvars` fájlból. Futtasd a formázást, az inicializálást backend nélkül és a validációt.

**Megoldás és indoklás:**

A `main.tf`:

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"
}

variable "application_name" {
  description = "Az alkalmazás neve."
  type        = string

  validation {
    condition     = length(var.application_name) >= 3
    error_message = "Az application_name legalább 3 karakter legyen."
  }
}

variable "environment" {
  description = "A célkörnyezet neve."
  type        = string
  default     = "test"

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Az environment csak dev, test vagy prod lehet."
  }
}

variable "replica_count" {
  description = "A kívánt példányszám."
  type        = number
  default     = 2

  validation {
    condition     = var.replica_count >= 1 && var.replica_count <= 5
    error_message = "A replica_count értéke 1 és 5 közé essen."
  }
}

variable "monitoring_enabled" {
  description = "Engedélyezett-e a monitoring."
  type        = bool
  default     = true
}

output "application_name" {
  value = var.application_name
}

output "environment" {
  value = var.environment
}

output "replica_count" {
  value = var.replica_count
}

output "monitoring_enabled" {
  value = var.monitoring_enabled
}
```

A `test.tfvars`:

```hcl
application_name = "inventory"
```

A parancsok:

```bash
terraform fmt
terraform init -backend=false
terraform validate
terraform plan -var-file="test.tfvars"
```

A `terraform fmt` egységesíti a HCL formázását. Az `init -backend=false` inicializálja a munkakönyvtárat backend inicializálása nélkül. A `validate` ellenőrzi a konfiguráció belső helyességét. A `plan` során a `test.tfvars` fájlból érkezik a kötelező application_name érték, a többi változó pedig a default értékét használja.

A konfiguráció nem tartalmaz providert vagy resource blokkot, ezért nem hoz létre külső infrastruktúrát. A Terraform CLI-parancsokat ebben a munkamenetben nem futtattam le; a fenti ellenőrzéseket a saját környezetedben végezheted el.

## 6.11. Összefoglalás

A bemeneti változók teszik a Terraform-modulokat rugalmasan konfigurálhatóvá. A modul szerzője a `variable` blokkokkal határozza meg a bemeneti felületet, a modul használója pedig a megfelelő értékforrásokon keresztül adja át a konkrét értékeket.

A fejezet legfontosabb tanulságai:
- A root module változóira `var.<név>` formában hivatkozol.
- A child module bemeneti értékeit a hívó modul `module` blokkjában adja át.
- A `type` meghatározza az elfogadott típuskorlátozást; minden változóhoz ajánlott pontos típust megadni.
- A `default` opcionálissá teszi a változó értékadását; default nélkül az érték kötelező.
- A root module értékei többek között `-var`, `-var-file`, tfvars fájlok és `TF_VAR_` környezeti változók útján érkezhetnek.
- A különböző értékforrások között meghatározott precedenciasorrend érvényesül.
- A `validation` a típuskorlátozáson felüli üzleti vagy formai szabályokat ellenőrzi.
- A `sensitive` elrejti az értéket a szokásos megjelenítésben, de nem titkosítja a state-et vagy a plan fájlt.
- A `nullable` a teljes változó null értékének megengedését szabályozza.
- Az `ephemeral` Terraform 1.10-től támogatott; a megfelelő kontextusokban megakadályozza az érték state- és plan-fájlba írását.

### Tanulási ellenőrzőpont

A következő fejezet előtt ellenőrizd, hogy meg tudod-e válaszolni:

1. Mi a különbség a kötelező és a default értékkel rendelkező változó között?
2. Hogyan hivatkozol egy input variable értékére a modulon belül?
3. Hogyan ad át egy root module értéket egy child module-nak?
4. Mi a különbség a `-var` és a `-var-file` között?
5. Mely fájlokat tölti be automatikusan a Terraform?
6. Mit jelent a `TF_VAR_` előtag?
7. Milyen sorrendben érvényesülnek az értékforrások?
8. Miben különbözik a típuskorlátozás és a validation?
9. Mit rejt el a `sensitive`, és mit nem véd meg?
10. Mi a különbség a `nullable` és az `optional(...)` között?
11. Miben különbözik a `sensitive` és az `ephemeral`?

Ha ezekre válaszolni tudsz, és a feladatokat önállóan meg tudod oldani, készen állsz a 7. fejezetre, amely a Locals és Outputs használatát tárgyalja.

## Hivatalos források és további olvasnivaló

A változóargumentumok és a Terraform CLI viselkedése verziófüggő lehet. A saját projektedben használt Terraform-verzió hivatalos dokumentációját ellenőrizd.

1. **Input variables – értékadás és precedencia:** https://developer.hashicorp.com/terraform/language/values/variables
2. **Variable block referencia – type, default, validation, sensitive, nullable, ephemeral:** https://developer.hashicorp.com/terraform/language/block/variable
3. **Terraform style guide – változótervezési ajánlások:** https://developer.hashicorp.com/terraform/language/style
4. **Típuskorlátozások:** https://developer.hashicorp.com/terraform/language/expressions/type-constraints
5. **Terraform CLI – parancssori változóértékek:** https://developer.hashicorp.com/terraform/cli/commands/plan
