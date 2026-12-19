# 8. Hivatkozások és függőségek

*Resource references, named values és dependency graph*

## Tanulási célok

A fejezet végére érteni fogod, hogyan hivatkozhatsz a Terraform-konfiguráció különböző elemeire, hogyan ismeri fel a Terraform az erőforrások közötti függőségeket, és mikor van szükség explicit függőség megadására. Megtanulod értelmezni a függőségi gráfot, felismerni a körkörös függőséget, valamint használni a `terraform graph` parancsot.

A példák a Terraform 1.4.0 vagy újabb verziójában beépített `terraform_data` resource típust használják. Ehhez nem kell külső provider, és nem hoz létre felhőinfrastruktúrát. A `terraform_data` a Terraform saját, beépített providerén keresztül érhető el. A provider által biztosított resource-ok és data source-ok konkrét argumentumai ettől eltérhetnek.

## 8.1. Mit jelent a hivatkozás a Terraformban?

A Terraform-konfiguráció különböző elemei értékeket adnak át egymásnak. Egy resource például felhasználhatja egy másik resource azonosítóját, egy output közzétehet egy local value-t, egy module pedig átadhat egy bemeneti értéket a child module-nak.

Ezeket a kapcsolatokat **hivatkozásokkal** (references) fejezed ki. A hivatkozás nem pusztán egy érték beolvasása: amikor egy konfigurációs elem egy másik resource vagy module értékére hivatkozik, a Terraform ebből a két elem közötti függőségre is következtet.

### 8.1.1. Mi az a terraform_data?

A `terraform_data` a Terraform 1.4.0-tól elérhető, beépített resource-típusa. A Terraform saját, `terraform.io/builtin/terraform` forráscímű providerén keresztül biztosítja, ezért a használatához nem kell külön providert telepíteni vagy konfigurálni.

A `terraform_data` a szokásos resource-életciklust követi, de önmagában nem hoz létre és nem módosít külső infrastruktúrát. Olyan értékeket kezelhetünk vele resource-ként, amelyeknek saját state-bejegyzésre, függőségi kapcsolatra vagy életciklusra van szükségük. Arra is használható, hogy provisionert kapcsoljunk egy Terraform által kezelt életciklushoz, ha nincs olyan másik resource, amelyhez természetesen hozzárendelhetnénk a műveletet.

A legegyszerűbb példa:

```hcl
resource "terraform_data" "configuration" {
  input = {
    application = "catalog"
    environment = "test"
  }
}
```

A `terraform_data.configuration` valódi Terraform-resource-példányként jelenik meg a state-ben. Az `input` argumentumban megadott érték a resource `output` attribútumán keresztül érhető el. Ez nem jelenti azt, hogy a `terraform_data` általános helyettesítője lenne a provider-specifikus resource-oknak: nem hoz létre például virtuális gépet, hálózatot vagy adatbázist.

### 8.1.2. Mi az a provisioner, és hogyan kapcsolódik a terraform_data resource-hoz?

A `provisioner` egy resource blokkon belül megadott művelet, amelyet a Terraform az adott resource létrehozásához vagy törléséhez kapcsolódóan hajt végre. A provisioner nem önálló konfigurációs blokk, és nem kizárólag a `terraform_data` sajátossága: más resource blokkokban is használható.

A `terraform_data` akkor különösen hasznos, ha egy külső parancsot vagy műveletet szeretnél a Terraform erőforrás-életciklusához kötni, de nincs olyan tényleges infrastruktúra-resource, amelyhez a provisionert célszerű lenne elhelyezni.

A `local-exec` provisioner a Terraformot futtató gépen hajt végre parancsot; a `remote-exec` távoli gépen futtat parancsokat, a `file` provisioner pedig fájlokat másol távoli gépre. A provisionerek használata kerülendő, ha a feladat provider-erőforrással, cloud-init megoldással vagy más deklaratív eszközzel megoldható, mert a Terraform nem tudja teljes körűen követni a külső parancs által végrehajtott változásokat.

A következő példában a `terraform_data` egy másik resource kimenetére hivatkozik:

Például:

```hcl
resource "terraform_data" "configuration" {
  input = {
    application = "catalog"
    environment = "test"
  }
}

resource "terraform_data" "deployment" {
  input = terraform_data.configuration.output
}
```

A `terraform_data.deployment` a `terraform_data.configuration.output` értékét használja. A Terraform ezért felismeri, hogy a konfigurációs resource-nak a deployment resource előtt kell rendelkezésre állnia. A példa azt is mutatja, hogy a `terraform_data` értékeket kezelő resource-ként kapcsolódik a függőségi gráfhoz, noha nem hoz létre külső infrastruktúrát.

A függőség iránya mindig az értéket **felhasználó** elemtől az értéket **előállító** elem felé mutat a hivatkozásban, a végrehajtási sorrend viszont az előállítótól a felhasználó felé halad. A fenti példában tehát előbb a `configuration`, utána a `deployment` készül el.

## 8.2. Named values – névvel hivatkozható értékek

A Terraform többféle névvel hivatkozható értéket biztosít. Ezeket a nyelvi dokumentáció összefoglalóan *named values* néven említi.

| Elem | Hivatkozási alak | Mire hivatkozik? |
|---|---|---|
| Input variable | `var.<név>` | A modul bemeneti változójára |
| Local value | `local.<név>` | A modulban definiált local value-ra |
| Managed resource | `<típus>.<név>.<attribútum>` | A resource valamely attribútumára |
| Data source | `data.<típus>.<név>.<attribútum>` | A data source által lekérdezett adatra |
| Child module output | `module.<modulnév>.<outputnév>` | A child module által közzétett értékre |
| Terraform beépített értékek | például `path.module`, `terraform.workspace` | A konfigurációs környezet meghatározott adataira |

A pontos hivatkozási alakot mindig az adott elem típusa határozza meg. A resource típusát és nevét például nem cserélheted fel, és a local value-ra sem `locals.<név>` alakban hivatkozol.

### 8.2.1. Resource attribútumára történő hivatkozás

A managed resource általános hivatkozási alakja:

```hcl
<resource_típus>.<resource_név>.<attribútum>
```

A `terraform_data` példáján:

```hcl
resource "terraform_data" "source" {
  input = "catalog"
}

resource "terraform_data" "consumer" {
  input = terraform_data.source.output
}
```

A `terraform_data.source.output` a `source` nevű resource `output` attribútumára hivatkozik. A resource neve a második címke, az attribútum pedig a hivatkozás utolsó eleme.

A hivatkozásban szereplő attribútumnak az adott resource típusnál valóban léteznie kell. A provider dokumentációja sorolja fel az adott resource konfigurálható argumentumait és kimeneti attribútumait.

### 8.2.2. Data source-ra történő hivatkozás

A data source egy külső vagy már létező adatot kérdez le; nem hoz létre hozzá managed infrastruktúra-erőforrást. Hivatkozási alakja:

```hcl
data.<data_source_típus>.<név>.<attribútum>
```

Például egy AWS data source által lekérdezett AMI-azonosítóra így hivatkozhatsz:

```hcl
data "aws_ami" "selected" {
  # A tényleges keresési feltételeket az AWS provider dokumentációja határozza meg.
}

resource "aws_instance" "application" {
  ami           = data.aws_ami.selected.id
  instance_type = "t3.micro"
}
```

Ez szemléltető példa, nem önmagában futtatható konfiguráció: az AWS data source és resource használatához az AWS provider, a megfelelő argumentumok, valamint a szükséges hozzáférés beállítása is kell.

A `data.aws_ami.selected.id` hivatkozás egyszerre adja át a lekérdezett azonosítót, és hoz létre implicit függőséget a data source és az azt felhasználó resource között.

### 8.2.3. Local value-n keresztüli hivatkozás

A Terraform akkor is felismeri a függőséget, ha a resource attribútumára nem közvetlenül, hanem egy local value-n keresztül hivatkozol.

```hcl
resource "terraform_data" "source" {
  input = "catalog"
}

locals {
  source_value = terraform_data.source.output
}

resource "terraform_data" "consumer" {
  input = local.source_value
}
```

A `local.source_value` a `terraform_data.source.output` értékét tartalmazó kifejezés eredménye. A `consumer` resource így közvetetten hivatkozik a `source` resource-ra, a Terraform mégis felismeri a függőséget.

A local value tehát nem szakítja meg a függőségi kapcsolatot. A hivatkozási lánc minden elemét figyelembe veszi a Terraform.

### 8.2.4. Module outputra történő hivatkozás

A child module által közzétett outputot a hívó modul a `module` előtaggal éri el:

```hcl
module "application" {
  source = "./modules/application"
}

resource "terraform_data" "deployment" {
  input = module.application.application_name
}
```

A `module.application.application_name` a `application` címkéjű module hívás `application_name` nevű outputjára hivatkozik. A Terraform ebből a module hívás és a `deployment` resource közötti függőséget is felismeri.

A module hívás a child module outputjait teszi elérhetővé. A child module belső local value-i és resource címei nem válnak automatikusan közvetlenül elérhetővé a hívó modulból.

## 8.3. Resource címek és példányok

A resource **címe** (resource address) azonosítja a resource-t a Terraform-konfigurációban és a state-ben. Egyszerű, `count` vagy `for_each` nélkül deklarált resource esetén a cím alakja:

```text
<resource_típus>.<resource_név>
```

Például:

```hcl
resource "terraform_data" "configuration" {
  input = "catalog"
}
```

A resource címe:

```text
terraform_data.configuration
```

A hivatkozásban ehhez egy attribútumot is hozzáfűzhetsz:

```hcl
terraform_data.configuration.output
```

A resource címkéje nem azonos a tényleges felhőerőforrás nevét meghatározó argumentummal. A Terraform a címkéket a konfigurációs elem azonosítására használja.

### 8.3.1. Példányok címei

Ha egy resource blokkban később megismert `count` vagy `for_each` meta-argumentumot használsz, a resource több példánnyal rendelkezhet. Ilyenkor az egyes példányok címe indexet vagy kulcsot is tartalmaz.

```text
terraform_data.example[0]
terraform_data.example["blue"]
```

- A `count` által létrehozott példányokat numerikus index azonosítja.
- A `for_each` által létrehozott példányokat a map kulcsa vagy a set eleme alapján képzett kulcs azonosítja.

A `count` és a `for_each` részletes használatát a ciklusokról és iterációról szóló fejezet tárgyalja. Itt elég megjegyezni, hogy a példányosított resource hivatkozási alakja eltér az egyetlen példányból álló resource címétől.

## 8.4. Implicit függőség

A Terraform a konfigurációban szereplő hivatkozások alapján automatikusan felismeri a resource-ok és module-ok közötti függőségeket. Ezt **implicit függőségnek** (implicit dependency) nevezzük.

```hcl
resource "terraform_data" "network" {
  input = {
    name = "application-network"
  }
}

resource "terraform_data" "server" {
  input = {
    network = terraform_data.network.output
    name    = "application-server"
  }
}
```

A `server` resource a `network` resource kimenetét használja. Ezért a Terraform a következő sorrendet veszi figyelembe:

1. A `terraform_data.network` létrehozása vagy frissítése.
2. A `terraform_data.server` létrehozása vagy frissítése.

Nem kell külön megadnod a sorrendet. A hivatkozás elegendő ahhoz, hogy a Terraform felismerje a kapcsolatot.

### 8.4.1. Miért előnyös az implicit függőség?

Az implicit függőség a valódi adatkapcsolatot fejezi ki. A `server` resource nem csupán azért vár a `network` resource-ra, mert a konfiguráció készítője ezt a sorrendet választotta: ténylegesen felhasználja annak egyik értékét.

Ennek több előnye van:

- A Terraform pontosan látja, melyik érték melyik resource-ból származik.
- A függőség a konfigurációból automatikusan következik, ezért kevesebb kézi beállításra van szükség.
- A Terraform a független resource-okat párhuzamosan is feldolgozhatja.
- A konfiguráció könnyebben karbantartható, mert az adatkapcsolat közvetlenül látható.

### 8.4.2. A blokkfájlok sorrendje nem függőségi sorrend

A Terraform nem a `.tf` fájlok vagy a blokkok sorrendjéből állapítja meg a végrehajtás sorrendjét. A konfigurációban szereplő hivatkozásokat elemzi.

Az alábbi két blokk sorrendje ezért nem jelenti azt, hogy a `first` nevű resource készül el először:

```hcl
resource "terraform_data" "second" {
  input = terraform_data.first.output
}

resource "terraform_data" "first" {
  input = "initial value"
}
```

A `second` blokk szerepel előbb a fájlban, mégis a `first` resource-nak kell előbb rendelkezésre állnia, mert a `second` annak kimenetét használja.

A konfiguráció tagolásakor törekedj az áttekinthetőségre, de ne próbáld a blokkok átrendezésével vezérelni a végrehajtást.

## 8.5. Explicit függőség a depends_on segítségével

Előfordul, hogy két resource között valódi működési függőség van, de az egyik resource konfigurációja nem használja fel a másik egyik attribútumát sem. Ilyenkor a Terraform a hivatkozásokból nem tudja felismerni a szükséges sorrendet.

Ezt **rejtett függőségnek** (hidden dependency) nevezzük. A függőséget ilyenkor a `depends_on` meta-argumentummal adhatod meg.

```hcl
resource "terraform_data" "access_policy" {
  input = "policy-ready"
}

resource "terraform_data" "application" {
  input = "application-configured"

  depends_on = [
    terraform_data.access_policy
  ]
}
```

Ebben a szemléltető példában az alkalmazás működéséhez szükséges egy másik konfigurációs elem megléte, de az alkalmazás resource nem használja fel annak egyetlen attribútumát sem. A `depends_on` ezért kifejezetten megadja, hogy az `access_policy` resource műveleteinek meg kell előzniük az `application` resource műveleteit.

A példa a függőség deklarálását mutatja be; önmagában nem valósít meg hozzáférés-kezelést.

### 8.5.1. A depends_on szintaxisa

A `depends_on` értéke resource- vagy module-hivatkozások listája:

```hcl
resource "terraform_data" "application" {
  input = "configured"

  depends_on = [
    terraform_data.access_policy,
    terraform_data.audit_setup
  ]
}
```

A lista több függőséget is tartalmazhat. A hivatkozásokat statikusan kell megadni: a `depends_on` értéke nem lehet tetszőleges, futás közben összeállított kifejezés.

A meta-argumentum használható resource és module blokkokban. Data source és output blokkoknál is megadható, amikor valóban szükség van kifejezett függőségre.

### 8.5.2. Mikor indokolt a depends_on?

A `depends_on` akkor indokolt, ha:

- egy resource működéséhez szükséges egy másik resource előzetes létrehozása vagy konfigurálása;
- a függőség nem fejezhető ki közvetlen attribútumhivatkozással;
- egy module működése egy, a module argumentumaiban nem hivatkozott külső resource-tól függ;
- egy data source lekérdezésének meg kell várnia egy olyan resource műveletét, amelyre a data source argumentumai nem hivatkoznak.

Valós példa lehet, amikor egy virtuális gépen futó alkalmazás indulásához egy hozzáférési szabály előzetes létrehozása szükséges. Ha a virtuális gép konfigurációja nem használja fel a szabály egyik attribútumát sem, a Terraform nem tudja automatikusan felismerni ezt a működési kapcsolatot.

### 8.5.3. Miért ne használd túl gyakran?

A `depends_on` szélesebb függőséget hozhat létre, mint amire ténylegesen szükség van. Emiatt:

- a Terraform kevesebb műveletet végezhet párhuzamosan;
- a tervben több érték maradhat csak apply közben ismert;
- a terv konzervatívabbá válhat, és olyan változásokat is jelezhet, amelyek pontosabb adatkapcsolat esetén elkerülhetők lennének;
- module szintű függőség esetén a Terraform a teljes module feldolgozását a megadott függőség mögé sorolja.

Ezért először mindig vizsgáld meg, hogy kifejezhető-e a kapcsolat valódi attribútumhivatkozással. Ha igen, részesítsd előnyben az implicit függőséget.

**Kerüld az alábbi megoldást, ha nincs mögötte valódi működési ok:**

```hcl
resource "terraform_data" "application" {
  input = "configured"

  depends_on = [
    terraform_data.unrelated_log
  ]
}
```

Ha az alkalmazásnak nincs szüksége a naplózási resource-ra, a függőség csak mesterségesen korlátozza a Terraform műveleti szabadságát.

## 8.6. Függőség module szinten

A `module` blokkban is használhatod a `depends_on` meta-argumentumot. Ezzel azt adod meg, hogy a child module feldolgozása csak a megadott függőség műveleteinek befejezése után történhet.

```hcl
resource "terraform_data" "shared_configuration" {
  input = {
    environment = "test"
  }
}

module "application" {
  source = "./modules/application"

  depends_on = [
    terraform_data.shared_configuration
  ]
}
```

Ez a module szintű függőség a child module resource-ainak és data source-ainak feldolgozására is kihat. Ezért csak akkor használd, ha a module egészének valóban meg kell várnia a külső resource műveleteit.

Ha a child module-nak valójában csak egy konkrét értékre van szüksége, általában jobb azt input variable-en keresztül átadni:

```hcl
resource "terraform_data" "shared_configuration" {
  input = {
    environment = "test"
  }
}

module "application" {
  source = "./modules/application"

  environment = terraform_data.shared_configuration.output.environment
}
```

A második megoldás a tényleges adatkapcsolatot fejezi ki. A module csak azt az értéket kapja meg, amelyre szüksége van, a Terraform pedig az input kifejezésből felismeri a függőséget.

A fenti példák a függőség két lehetséges megadását mutatják be. A module argumentumának neve és típusa a child module saját változódeklarációjától függ.

## 8.7. Data source-ok és függőségek

A data source csak olvasási műveletet végez. A Terraform általában a plan készítésekor kérdezi le az adatot, hogy az eredményt már a terv összeállításakor felhasználhassa.

Ha a data source argumentumai már ismertek, a Terraform a lekérdezést a tervezési szakaszban végzi el. Ha viszont a data source olyan resource-tól függ, amelynek értéke csak az apply során válik ismertté, a lekérdezést a Terraform elhalaszthatja az apply szakaszra.

Például:

```hcl
resource "terraform_data" "configuration" {
  input = "catalog"
}

# Szemléltető példa: a data source típusa és argumentumai
# az adott provider dokumentációjától függenek.
data "example_service" "selected" {
  name = terraform_data.configuration.output
}
```

A data source `name` argumentuma a resource kimenetét használja. Ha ez az érték a plan készítésekor még nem ismert, a Terraform nem tudja előre elvégezni a lekérdezést. A tervben a data source eredménye ezért ismeretlenként jelenhet meg, majd az apply során válik elérhetővé.

### 8.7.1. Data source és explicit függőség

A data source blokkon is használhatsz `depends_on` argumentumot:

```hcl
resource "terraform_data" "service_setup" {
  input = "ready"
}

data "example_service" "status" {
  name = "catalog"

  depends_on = [
    terraform_data.service_setup
  ]
}
```

Ez akkor lehet szükséges, ha a lekérdezésnek meg kell várnia a `service_setup` resource műveleteit, de a data source argumentumai nem hivatkoznak annak attribútumaira.

Az explicit függőség miatt a Terraform a data source lekérdezését elhalaszthatja az apply szakaszra. A tervben ilyenkor a data source értékei csak később válhatnak ismertté. Ne adj meg `depends_on` értéket pusztán azért, hogy „biztosra menj”: előbb ellenőrizd, hogy valóban rejtett függőségről van-e szó.

## 8.8. A függőségi gráf

A Terraform a konfigurációból **függőségi gráfot** (dependency graph) épít. A gráf csúcsai a feldolgozandó konfigurációs elemeket, élei pedig a köztük lévő függőségeket jelölik.

Egyszerű példa:

```hcl
resource "terraform_data" "network" {
  input = "network"
}

resource "terraform_data" "database" {
  input = {
    network = terraform_data.network.output
  }
}

resource "terraform_data" "application" {
  input = {
    database = terraform_data.database.output
  }
}
```

A függőségi kapcsolat:

```text
network → database → application
```

A nyíl a végrehajtási sorrendet mutatja: a `network` műveletei után következik a `database`, majd az `application`.

Egy másik, független resource ugyanabban a konfigurációban a lánccal párhuzamosan is feldolgozható, ha nincs közöttük függőségi kapcsolat.

### 8.8.1. Párhuzamos végrehajtás

A Terraform a függőségi gráf alapján állapítja meg, hogy mely műveletek kezdhetők el. Egy resource művelete akkor indulhat el, amikor minden szükséges függősége teljesült.

Például:

```text
             network
             /     \
       database   cache
             \     /
            application
```

Ebben a gráfban a `database` és a `cache` egyaránt a `network` után következik, de egymástól függetlenek. A Terraform ezért párhuzamosan is feldolgozhatja őket. Az `application` csak akkor következhet, amikor mindkét függősége teljesült.

A párhuzamos feldolgozás nem garantálja, hogy a független műveletek ténylegesen egyszerre futnak. A Terraform a rendelkezésre álló párhuzamossági korlát és a műveletek állapota alapján ütemezi őket.

### 8.8.2. Törlési sorrend

A függőségek a törlési műveletek sorrendjét is meghatározzák. Ha a `database` a `network` resource-tól függ, a Terraform létrehozáskor előbb a hálózatot, majd az adatbázist kezeli. Törléskor a sorrend megfordul: előbb az adatbázis, majd a hálózat törlődik.

Ez azért fontos, mert a függő erőforrásnak a saját törléséhez még szüksége lehet az alapjául szolgáló erőforrásra. A függőségi gráf így nemcsak a létrehozás, hanem a frissítés és a törlés műveleti sorrendjét is vezérli.

### 8.8.3. Körkörös függőség

Körkörös függőség (circular dependency) akkor keletkezik, ha két vagy több elem egymástól kölcsönösen függ, így egyik sem dolgozható fel a másik előtt.

Például:

```hcl
resource "terraform_data" "first" {
  input = terraform_data.second.output
}

resource "terraform_data" "second" {
  input = terraform_data.first.output
}
```

A `first` a `second` kimenetére hivatkozik, a `second` pedig a `first` kimenetére. A Terraform nem tud olyan végrehajtási sorrendet felállítani, amely mindkét függőséget teljesíti.

A körkörös függőség hibát okoz. A Terraform nem tud érvényes függőségi gráfot készíteni, ezért a konfigurációt nem lehet így alkalmazni.

**A javítás menete:**

1. Keresd meg a hibaüzenetben megnevezett resource-okat vagy module-okat.
2. Vizsgáld meg, melyik hivatkozás hozza létre a visszafelé mutató kapcsolatot.
3. Döntsd el, hogy valamelyik függőség felesleges-e.
4. Ha mindkét elemnek szüksége van a másik adataira, alakítsd át a konfigurációt úgy, hogy a közös adat egy harmadik, önálló értékből vagy modulból származzon.
5. Készíts új tervet, és ellenőrizd a gráfot.

A körkörös függőség nem oldható meg a blokkok átrendezésével vagy a fájlok átnevezésével. A tényleges adat- vagy működési kapcsolatot kell átalakítani.

## 8.9. A függőségi gráf megjelenítése a terraform graph paranccsal

A `terraform graph` parancs a konfiguráció vagy egy végrehajtási terv függőségi gráfját írja ki. A kimenet DOT formátumú szöveg, amelyet Graphviz eszközökkel lehet ábrává alakítani.

Alapvető használat:

```bash
terraform graph
```

A parancs alapértelmezésben egyszerűsített, főként a resource-ok közötti függőségi sorrendet bemutató gráfot ad.

A tervhez kapcsolódó gráf megjelenítéséhez előbb készíts tervfájlt:

```bash
terraform plan -out=tfplan
terraform graph -plan=tfplan
```

A `-plan` kapcsoló a megadott terv alapján készít gráfot, és apply típusú gráfot választ.

### 8.9.1. Gráftípus kiválasztása

A `-type` kapcsolóval részletesebb gráftípust kérhetsz:

```bash
terraform graph -type=plan
terraform graph -type=apply
terraform graph -type=plan-destroy
```

A részletes gráftípusok a Terraform belső működésének további elemeit is megjeleníthetik. Emiatt nagy konfigurációknál jóval összetettebbek lehetnek az alapértelmezett gráfnál.

A körkörös függőségek vizsgálatához a `-draw-cycles` kapcsoló is használható valódi műveleti gráftípus kiválasztásakor:

```bash
terraform graph -type=plan -draw-cycles
```

A kapcsoló a felismert köröket kiemeli a gráfban. Nem javítja ki a hibás konfigurációt; a függőségi kapcsolatot neked kell átalakítanod.

### 8.9.2. DOT kimenet és Graphviz

A `terraform graph` nem feltétlenül készít közvetlenül PNG- vagy SVG-képet. A parancs DOT szöveget ír ki. Ezt egy Graphviz telepítéssel alakíthatod képpé.

Például:

```bash
terraform graph -type=plan > graph.dot
dot -Tsvg graph.dot -o graph.svg
```

A `dot` a Graphviz parancssori eszköze. A `-Tsvg` SVG-kimenetet kér, a `-o` pedig a célfájlt adja meg.

A gráf elsősorban hibakereséshez és a bonyolult függőségek megértéséhez hasznos. Nem helyettesíti a `terraform plan` kimenetének áttekintését.

## 8.10. Gyakori hibák és javításuk

| Hiba | Ok | Javítás |
|---|---|---|
| Hibás resource hivatkozás | Felcserélted a resource típusát vagy nevét, esetleg nem létező attribútumot használsz | Ellenőrizd a blokk címkéit és a provider vagy resource dokumentációját |
| `local.<név>` helyett `locals.<név>` szerepel | A definíciós blokk neve és a hivatkozási előtag eltér | Hivatkozáskor az egyes számú `local` előtagot használd |
| `data` előtag nélkül hivatkozol data source-ra | A data source külön névtérben szerepel | Használd a `data.<típus>.<név>.<attribútum>` alakot |
| A resource-ok sorrendjét a fájlban próbálod beállítani | A Terraform nem a blokkok sorrendje alapján építi fel a függőségeket | Fejezd ki a kapcsolatot attribútumhivatkozással vagy indokolt esetben `depends_on` használatával |
| Indokolatlanul sok `depends_on` szerepel | Mesterséges függőségek korlátozzák a párhuzamos végrehajtást | Csak a valóban rejtett függőségeket add meg |
| A data source értéke csak apply után ismert | A lekérdezés olyan értéktől függ, amely plan közben még nem ismert | Ellenőrizd a függőséget; a `known after apply` jelzés ilyen esetben várható |
| Körkörös függőség jelenik meg | Két vagy több konfigurációs elem kölcsönösen egymásra hivatkozik | Alakítsd át a hivatkozásokat úgy, hogy a gráf körmentes legyen |
| A `terraform graph` kimenete nehezen olvasható | Nagy vagy részletes műveleti gráfot kértél | Használd az alapértelmezett gráfot, vagy szűkítsd a vizsgált konfigurációt |
| A `terraform graph` nem készít képfájlt | A parancs DOT szöveget ad vissza | Mentsd fájlba, majd Graphviz `dot` eszközzel alakítsd képpé |

## 8.11. Gyakorlófeladatok és teljes megoldások

A feladatok a Terraform 1.4.0 vagy újabb verziójának beépített `terraform_data` resource típusát használják. Nem szükséges külső provider, és a példák nem hoznak létre felhőinfrastruktúrát. A Terraform state fájlt azonban ezek a feladatok is létrehozzák, ezért a munkakönyvtárat ne töltsd fel automatikusan nyilvános repositoryba.

Minden feladatot külön alkönyvtárban oldj meg, vagy a következő feladat előtt cseréld le az előző konfiguráció fájljait. Ahol a feladat CLI-ellenőrzést kér, előbb inicializáld a munkakönyvtárat:

```bash
terraform init -backend=false
```

A megoldásokban szereplő `terraform apply` parancsok a helyi Terraform state-et módosítják, de nem hoznak létre felhőerőforrásokat. A `terraform destroy` segítségével a feladat végén törölheted a `terraform_data` példányokat a state-ből.

### 1. feladat – Resource attribútumára történő hivatkozás

**Cél:** egyszerű resource-hivatkozás és implicit függőség felismerése.

**Feladat:** hozz létre egy `terraform_data.source` resource-t, amelynek `input` értéke `"catalog"`. Készíts egy második, `terraform_data.consumer` nevű resource-t, amely a `source` resource `output` attribútumát használja. Magyarázd el, melyik resource függ a másiktól.

**Megoldás és indoklás:**

```hcl
resource "terraform_data" "source" {
  input = "catalog"
}

resource "terraform_data" "consumer" {
  input = terraform_data.source.output
}
```

A `consumer` resource a `source` resource `output` attribútumára hivatkozik. Ez implicit függőséget hoz létre. A Terraform előbb a `source` resource-t kezeli, és csak utána a `consumer` resource-t.

Ellenőrzés:

```bash
terraform init -backend=false
terraform plan
terraform apply
terraform state list
terraform destroy
```

A state listában mindkét resource címét megtalálod. A `terraform destroy` a függőségi sorrenddel ellentétes irányban távolítja el őket.

### 2. feladat – Hivatkozás local value-n keresztül

**Cél:** annak megértése, hogy a local value nem szakítja meg az implicit függőséget.

**Feladat:** hozz létre egy `terraform_data.source` resource-t. A kimenetére egy `locals` blokkban hivatkozz `source_value` néven. Egy második resource a `local.source_value` értékét használja. Magyarázd el, hogyan ismeri fel a Terraform a függőséget.

**Megoldás és indoklás:**

```hcl
resource "terraform_data" "source" {
  input = "configuration"
}

locals {
  source_value = terraform_data.source.output
}

resource "terraform_data" "consumer" {
  input = local.source_value
}
```

A local value a `terraform_data.source.output` kifejezés eredményét tárolja. A `consumer` a local value-n keresztül használja fel ezt az értéket, ezért a Terraform továbbra is felismeri a `source` és a `consumer` közötti függőséget.

A local value csak nevet ad a kifejezésnek; nem változtatja meg a mögöttes függőségi kapcsolatot.

### 3. feladat – Független resource-ok

**Cél:** annak felismerése, hogy a Terraform csak a tényleges függőségeket kényszeríti sorrendbe.

**Feladat:** hozz létre két resource-t, `terraform_data.first` és `terraform_data.second` néven. Egyik se hivatkozzon a másikra. Készíts tervet, és magyarázd el, milyen függőségi kapcsolat van közöttük.

**Megoldás és indoklás:**

```hcl
resource "terraform_data" "first" {
  input = "first"
}

resource "terraform_data" "second" {
  input = "second"
}
```

A két resource között nincs hivatkozás, ezért nincs közöttük közvetlen függőségi kapcsolat. A Terraform mindkettőt feldolgozhatja egymástól függetlenül, akár párhuzamosan is.

A konfigurációban szereplő blokk-sorrend nem hoz létre függőséget. A tényleges ütemezést a függőségi gráf és a párhuzamossági korlát határozza meg.

### 4. feladat – Rejtett függőség megadása

**Cél:** az explicit függőség használata olyan esetben, amikor nincs adatkapcsolat.

**Feladat:** hozz létre egy `terraform_data.setup` resource-t és egy `terraform_data.application` resource-t. Az alkalmazás konfigurációja ne használja fel a setup attribútumát, de a működési feltételezés szerint a setup műveleteinek előbb kell befejeződniük. Add meg a függőséget `depends_on` segítségével.

**Megoldás és indoklás:**

```hcl
resource "terraform_data" "setup" {
  input = "setup-complete"
}

resource "terraform_data" "application" {
  input = "application-configured"

  depends_on = [
    terraform_data.setup
  ]
}
```

A `depends_on` explicit függőséget hoz létre. A Terraform a `setup` műveleteinek befejezése előtt nem kezdi meg az `application` műveleteit.

A példa a rejtett függőség szemléltetésére szolgál. Ha a két resource között valódi adatkapcsolat lenne, akkor a `depends_on` helyett inkább közvetlen attribútumhivatkozást használj.

### 5. feladat – Indokolatlan depends_on eltávolítása

**Cél:** az implicit és explicit függőség közötti különbség felismerése.

**Feladat:** vizsgáld meg az alábbi konfigurációt. A `consumer` resource a `source` kimenetét használja, de emellett explicit `depends_on` kapcsolatot is megad. Írd át a konfigurációt úgy, hogy ne tartalmazzon felesleges explicit függőséget.

```hcl
resource "terraform_data" "source" {
  input = "catalog"
}

resource "terraform_data" "consumer" {
  input = terraform_data.source.output

  depends_on = [
    terraform_data.source
  ]
}
```

**Megoldás és indoklás:**

```hcl
resource "terraform_data" "source" {
  input = "catalog"
}

resource "terraform_data" "consumer" {
  input = terraform_data.source.output
}
```

A `consumer` már az `input` argumentumban hivatkozik a `source` resource-ra. A Terraform ebből automatikusan felismeri a függőséget. A `depends_on` ugyanazt a kapcsolatot ismételte meg, ezért eltávolítható.

### 6. feladat – Körkörös függőség felismerése és javítása

**Cél:** körkörös függőség azonosítása és megszüntetése.

**Feladat:** vizsgáld meg az alábbi konfigurációt, és magyarázd el, miért nem alkalmazható:

```hcl
resource "terraform_data" "first" {
  input = terraform_data.second.output
}

resource "terraform_data" "second" {
  input = terraform_data.first.output
}
```

Alakítsd át úgy, hogy a két resource egy harmadik, közös bemeneti értékből dolgozzon, és ne hivatkozzanak kölcsönösen egymásra.

**Megoldás és indoklás:**

```hcl
variable "shared_value" {
  type    = string
  default = "catalog"
}

resource "terraform_data" "first" {
  input = var.shared_value
}

resource "terraform_data" "second" {
  input = var.shared_value
}
```

Az eredeti konfigurációban a `first` a `second` kimenetétől, a `second` pedig a `first` kimenetétől függött. Ez körkörös függőséget hozott létre.

A javított konfigurációban mindkét resource ugyanazt a bemeneti változót használja. Egyik resource sem függ a másiktól, ezért a körkörös kapcsolat megszűnik.

### 7. feladat – Többlépcsős függőségi lánc

**Cél:** több egymásra épülő resource függőségi sorrendjének megértése.

**Feladat:** készíts három resource-t:
- `terraform_data.network`;
- `terraform_data.database`;
- `terraform_data.application`.

A database használja a network kimenetét, az application pedig a database kimenetét. Írd le a létrehozási és törlési sorrendet.

**Megoldás és indoklás:**

```hcl
resource "terraform_data" "network" {
  input = "network-ready"
}

resource "terraform_data" "database" {
  input = terraform_data.network.output
}

resource "terraform_data" "application" {
  input = terraform_data.database.output
}
```

A függőségi lánc:

```text
network → database → application
```

Létrehozáskor a Terraform előbb a hálózati, utána az adatbázis-, végül az alkalmazás resource-t kezeli. Törléskor a sorrend megfordul: előbb az alkalmazás, utána az adatbázis, végül a hálózat kerül törlésre.

### 8. feladat – Függőségi gráf előállítása

**Cél:** a `terraform graph` parancs használata és kimenetének értelmezése.

**Feladat:** használd a 7. feladat három resource-ból álló konfigurációját. Inicializáld a munkakönyvtárat, majd állítsd elő a függőségi gráf DOT kimenetét. Mentsd el `graph.dot` néven.

**Megoldás és indoklás:**

```bash
terraform init -backend=false
terraform graph > graph.dot
```

A `graph.dot` fájl DOT formátumú szöveget tartalmaz. Ha a Graphviz telepítve van, SVG-képet készíthetsz belőle:

```bash
dot -Tsvg graph.dot -o graph.svg
```

A gráfban a három resource közötti függőségi kapcsolatot keresd. A részletes gráftípusok további belső csomópontokat is megjeleníthetnek, ezért első ellenőrzésként az alapértelmezett kimenet használata célszerű.

### 9. feladat – Függőség local value-n és több erőforráson keresztül

**Cél:** többféle hivatkozás együttes értelmezése.

**Feladat:** deklarálj egy `project_name` string input variable-t. Hozz létre egy `terraform_data.naming` resource-t, amely a változóból kapja az inputját. Egy local value hivatkozzon a resource kimenetére. Végül egy `terraform_data.deployment` resource használja a local value-t. Készíts root outputot a deployment resource kimenetéből. Magyarázd el a teljes függőségi láncot.

**Megoldás és indoklás:**

```hcl
variable "project_name" {
  type    = string
  default = "catalog"
}

resource "terraform_data" "naming" {
  input = var.project_name
}

locals {
  deployment_name = terraform_data.naming.output
}

resource "terraform_data" "deployment" {
  input = local.deployment_name
}

output "deployment_value" {
  value = terraform_data.deployment.output
}
```

A függőségi lánc:

```text
var.project_name
       ↓
terraform_data.naming
       ↓
local.deployment_name
       ↓
terraform_data.deployment
       ↓
output.deployment_value
```

A változó önmagában nem resource, ezért nem része a resource-ok közötti műveleti sorrendnek. A `naming` resource a változó értékét használja. A local value megőrzi a `naming` resource-ra mutató hivatkozást, a `deployment` resource pedig ezen keresztül függ a `naming` resource-tól. Az output a deployment kimenetét teszi elérhetővé.

Ellenőrzés:

```bash
terraform init -backend=false
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output deployment_value
terraform destroy
```

A konfiguráció nem használ külső providert, és nem hoz létre felhőinfrastruktúrát. A Terraform CLI-parancsokat ebben a munkamenetben nem futtattam le; a fenti ellenőrzéseket a saját környezetedben végezheted el.

## 8.12. Összefoglalás

A Terraform a konfigurációban szereplő hivatkozásokból automatikusan felismeri a resource-ok és module-ok közötti függőségeket. Ezek a kapcsolatok határozzák meg a létrehozási, frissítési és törlési műveletek sorrendjét.

A fejezet legfontosabb tanulságai:

- A named values különböző konfigurációs elemekre hivatkoznak, például input variable-re, local value-ra, resource-ra, data source-ra és module outputra.
- A resource címét a resource típusa és neve alkotja; attribútumra a cím után további hivatkozással utalsz.
- A data source hivatkozási alakja a `data.<típus>.<név>.<attribútum>`.
- A module outputot a `module.<modulnév>.<outputnév>` alakban éred el.
- A Terraform a közvetlen és local value-n keresztüli hivatkozásokból is felismeri az implicit függőséget.
- A blokkok fájlbeli sorrendje nem határozza meg a végrehajtás sorrendjét.
- A `depends_on` rejtett függőség kifejezésére szolgál; csak indokolt esetben használd.
- A data source lekérdezése a plan során történik, ha a szükséges bemeneti értékek már ismertek; egyébként az apply szakaszra halasztódhat.
- A Terraform függőségi gráfot épít, és ennek alapján ütemezi a műveleteket.
- A független műveletek párhuzamosan is futhatnak, a törlési sorrend pedig a létrehozási sorrend fordítottja.
- A körkörös függőség érvénytelen gráfot eredményez, ezért a hivatkozásokat át kell alakítani.
- A `terraform graph` DOT formátumú gráfleírást ad, amely Graphviz eszközzel képpé alakítható.

### Tanulási ellenőrzőpont

A következő fejezet előtt ellenőrizd, hogy meg tudod-e válaszolni:

1. Mi a különbség a resource cím és a resource attribútumára történő hivatkozás között?
2. Milyen alakban hivatkozol input variable-re, local value-ra, data source-ra és child module outputra?
3. Hogyan ismeri fel a Terraform az implicit függőséget?
4. Miért nem határozza meg a blokkok fájlbeli sorrendje a végrehajtás sorrendjét?
5. Mikor indokolt a `depends_on` használata?
6. Miért kerülendő a szükségtelen explicit függőség?
7. Mikor halaszthatja el a Terraform a data source lekérdezését az apply szakaszra?
8. Hogyan határozza meg a függőségi gráf a létrehozás és a törlés sorrendjét?
9. Mi okoz körkörös függőséget, és hogyan javítható?
10. Mire használható a `terraform graph` parancs, és milyen formátumú kimenetet ad?

Ha ezekre válaszolni tudsz, és a feladatokat önállóan meg tudod oldani, készen állsz a 9. fejezetre, amely a feltételes logikát tárgyalja.

## Hivatalos források és további olvasnivaló

A Terraform nyelvi elemei és CLI-parancsai verziófüggők lehetnek. A saját projektedben használt Terraform-verzió hivatalos dokumentációját ellenőrizd.

1. **References to Named Values – névvel hivatkozható értékek:** https://developer.hashicorp.com/terraform/language/expressions/references
2. **Configure Resource Dependencies – resource-függőségek:** https://developer.hashicorp.com/terraform/language/resources/configure
3. **depends_on meta-argument – explicit függőség:** https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on
4. **Dependency Graph – a függőségi gráf működése:** https://developer.hashicorp.com/terraform/internals/graph
5. **terraform graph command – gráf előállítása:** https://developer.hashicorp.com/terraform/cli/commands/graph
6. **Query Data Sources – data source-ok lekérdezése:** https://developer.hashicorp.com/terraform/language/data-sources
7. **Module Configuration – module hívások és függőségek:** https://developer.hashicorp.com/terraform/language/modules/configuration
8. **terraform_data resource – beépített resource típus:** https://developer.hashicorp.com/terraform/language/resources/terraform-data
