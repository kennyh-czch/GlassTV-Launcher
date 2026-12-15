# GlassTV – Android Launcher

<img width="1311" height="728" alt="image" src="https://github.com/user-attachments/assets/4870503f-f93f-4df3-a30c-6f87535bcce6" />

**GlassTV** je rychlý a přehledný launcher bez reklam a zbytečného balastu, navržený pro chytré televizory a multimediální boxy se systémem **Android TV** a **Google TV** (rozhraní *Leanback*, zobrazení na šířku). Je plně přizpůsobený pro ovládání klasickým dálkovým ovladačem i hlasem.

---

## ✨ Co GlassTV umí

**🎙️ Hlasové ovládání a chytrý asistent**

Stačí stisknout ikonu mikrofon a mluvit česky – asistent rozumí přirozené řeči (a zvládne i klasické zadávání textem):

▸ **Ovládání hlasem na jeden příkaz:** Hlasem spustíte libovolnou aplikaci, vyhledáte film, zjistíte aktuální informace nebo ovládnete chytrou domácnost.  
▸ **Filmy a seriály:** Okamžité vyhledání titulu s plakátem, hodnocením v %, popisem děje a spuštěním traileru jedním kliknutím na YouTube *(funguje ihned i bez API klíče)*.  
▸ **AI odpovědi a živá data z webu *(volitelné)*:** Díky propojení s Google Gemini a vyhledáváním na internetu odpoví na aktuální dotazy, zprávy nebo počasí kdekoli na světě.

**🧊 Jednoduchý design**

Čistá domovská obrazovka se zobrazením svátků. Průsvitné skleněné karty, jemné rozmazání pozadí.

**📱 Pohodlné nastavení z mobilu přes QR kód**

Žádné zdlouhavé vyťukávání dlouhých tokenů na televizním ovladači. Stačí naskenovat QR kód telefonem a přes jednoduchou webovou stránku v domácí Wi-Fi jedním klepnutím nahrát vlastní tapety nebo uložit klíče pro Gemini a Home Assistant.

**🖼️ Online tapety, oblíbené a přizpůsobení plochy**

▸ **Hlasové i textové hledání tapet:** Vyhledávač je napojený na rozsáhlou databázi tapet. Běžné pojmy a témata (příroda, vesmír, zvířata, města, auta, sci-fi apod.) můžete hledat **česky** – aplikace si je sama přeloží. Pokud chcete najít něco konkrétního (např. konkrétní model auta, značku, název filmu nebo hry), stačí zadat dotaz **přímo anglicky nebo v originálním názvu**.  
▸ **Oblíbené a automatické střídání:** Nalezené tapety si můžete ukládat do **Oblíbených** nebo zapnout automatické střídání pozadí každou minutu.  
▸ **Vlastní tapety z telefonu:** Nahrání vlastních fotek z galerie mobilu přímo na pozadí televize s automatickou optimalizací rozlišení.  
▸ **Barevné motivy:** Vestavěné minimalistické barevné přechody.  
▸ **Úprava aplikací na ploše:** Připnutí a seřazení nejpoužívanějších aplikací a skrytí nechtěných systémových položek s možností kdykoli je obnovit.

**🏠 Integrace Home Assistant *(volitelné)***

▸ Přehledová karta domácnosti se souhrnem aktivních světel, otevřených dveří, běžících zařízení a teplot v bytě *(pokud integraci nepoužíváte, karta se automaticky skryje)*.  
▸ Ovládání světel (zapnutí/vypnutí, jas, RGB barvy), zásuvek, vysavače nebo scén hlasem i textem.  
▸ **Správné pojmenování zařízení v HA:** GlassTV i Gemini poznají místnost a typ zařízení přímo podle jeho názvu *(samotné přiřazení do Oblastí se přes API nepřenáší)*. V Home Assistantovi proto v **Nastavení → Zařízení a služby → Zařízení** jednotlivá zařízení srozumitelně pojmenujte včetně místnosti (např. *„Světlo obývák“*, *„Teploměr ložnice“*, *„Vchodové dveře“*) a potvrďte aktualizaci názvů entit – hlasový asistent pak přesně ví, co má ovládat, a karta Domácnost správně roztřídí pokojové teploty.

**⛅ Počasí**

Přehledný widget počasí s rychlou volbou měst nebo zadáním vlastní obce – funguje okamžitě bez API klíče.

---

## 📱 Kompatibilita a požadavky

▸ **Systém:** Android TV 9.0 – 14+ / Google TV *(rozhraní Leanback, zobrazení na šířku)*.  
▸ **Doporučený hardware:** Minimálně **2 GB RAM** (ověřeno na *Xiaomi Mi Box S*, *Chromecast Google TV*, *nVidia Shield*).  
▸ **Nepodporováno:** Samsung (Tizen), LG (webOS) a necertifikované krabičky s klasickým mobilním Androidem (AOSP).

---

> **⚠️ Upozornění**  
> **GlassTV** je poskytován zcela zdarma „tak jak je“ bez jakýchkoliv záruk na bezchybnou funkčnost na všech zařízeních. Instalaci aplikace, zapnutí režimu pro vývojáře i nastavení služby usnadnění přístupu provádíte **výhradně na vlastní odpovědnost**. Autor nenese odpovědnost za případné potíže se systémem, ztrátu dat ani jiné škody vzniklé používáním nebo nesprávným nastavením aplikace. Projekt není oficiálním produktem společnosti Google ani žádného výrobce televizorů. Zobrazené online tapety pocházejí z veřejných databází třetích stran a autorská práva k nim náleží jejich původním autorům.

---

## 1. Stažení a instalace (přes mobil nebo počítač)

> **Proč instalovat tímto postupem a ne přes běžný správce souborů?**  
> Systémy **Android TV / Google TV 13 a 14+** u aplikací nainstalovaných klasicky z flashky nebo přes běžný správce souborů z bezpečnostních důvodů zablokují službu *Usnadnění přístupu* – přepínač pro nastavení výchozího launcheru se pak okamžitě sám vypíná. Instalace přes bezplatnou aplikaci **ADB TV** z obchodu Google Play toto omezení čistě vyřeší, aniž by se musel zakazovat původní systémový launcher. Díky tomu vám **zůstane na 100 % funkční i Chromecast**.

1. **Stažení instalačního souboru do mobilu, tabletu nebo PC:**  
   ▸ Otevřete na svém telefonu, tabletu nebo počítači tuto stránku na GitHubu, v pravém sloupci klikněte na **Releases** a stáhněte si instalační balíček **`.apk`**.

2. **Povolení režimu pro vývojáře v televizoru:**  
   ▸ V televizoru otevřete **Nastavení → Předvolby zařízení** *(nebo **Systém**)* → **O zařízení** a 7× rychle klikněte na **Číslo sestavení**, dokud se na obrazovce neobjeví hláška *„Nyní jste vývojářem!“*.  
   ▸ Vraťte se o jeden krok zpět, otevřete nově zobrazenou nabídku **Možnosti pro vývojáře** a zapněte **Ladění přes USB** *(případně **Bezdrátové ladění** / **Ladění přes síť**)*.

3. **Odeslání a instalace do TV přes aplikaci ADB TV:**  
   ▸ Z obchodu Google Play si v televizoru nainstalujte bezplatnou aplikaci **ADB TV: App Manager**, otevřete ji a potvrďte na obrazovce povolení ladění (*Vždy povolit* → **OK**).  
   ▸ V levém panelu aplikace **ADB TV** vyberte **Instalovat aplikaci** *(Install)* a zvolte možnost **Instalovat z jiného zařízení** *( Povolte oprávnění k souborům)*.  
   ▸ Na obrazovce televizoru se zobrazí webová adresa ve tvaru **`adb.li/tvi`** a **párovací kód**.  
   ▸ Otevřete tuto adresu v internetovém prohlížeči na svém mobilu, tabletu nebo počítači, zadejte párovací kód z televize, v řádku pro výběr souboru vyberte stažený `.apk` balíček a odešlete jej k instalaci. *(Pokud jste aplikaci předtím zkoušeli nainstalovat přes běžný správce souborů, nejdříve ji v Nastavení TV odinstalujte.)*

*(Po dokončení instalace můžete v **Možnostech pro vývojáře** ladění opět bezpečně vypnout.)*

---

## 2. Nastavení jako výchozí obrazovky (tlačítko Domů)

1. Spusťte **GlassTV** ze seznamu aplikací, otevřete **boční panel** tlačítkem na obrazovce vedle mikrofonu a klikněte na položku **Vzhled TV**.
2. V otevřeném nastavení sjeďte úplně dolů a klikněte na tlačítko **Nastavit** *(u volby Výchozí launcher)*.
3. V otevřené systémové nabídce sjeďte úplně dolů na položku **GlassTV Launcher**, přepněte přepínač na **Zapnuto** a potvrďte **OK**.
4. Stiskněte tlačítko **Domů/Zpět** na dálkovém ovladači – od této chvíle se bude automaticky otevírat **GlassTV**.

▸ **Ruční cesta *(pokud tlačítko v nastavení GlassTV na vaší TV nereaguje)*:**  
Otevřete v televizoru přímo systémové **Nastavení → Přístupnost** *(u některých televizorů **Systém → Usnadnění přístupu**)*, sjeďte úplně dolů na **GlassTV Launcher**, zapněte přepínač a potvrďte **OK**.

*(Poznámka pro Android TV / Google TV 14: Systém může po úplném restartu zařízení ze zásuvky z bezpečnostních důvodů vypnout službu usnadnění přístupu všem launcherům třetích stran. Pokud by tahle situace nastala stačí přepínač v bodě 3 znovu zapnout.)*

---

## 3. Získání bezplatného klíče Gemini API *(volitelné)*

Pokud chcete využít **GlassTV naplno** – tedy odemknout chytrého hlasového asistenta, podrobné filmové karty (děj, hodnocení, tvůrci), aktuální odpovědi z webu, předpověď počasí nebo ovládání chytré domácnosti (Home Assistant) běžnou řečí – stačí do aplikace vložit vlastní **Google Gemini API klíč**.

- **Je to zcela zdarma:** Google nabízí bezplatný tarif (*Free tier*), který pro běžné domácí používání na televizi bohatě stačí a **nevyžaduje zadání platební karty**.
- **Bezpečně a lokálně:** Váš klíč zůstává uložený výhradně v paměti vaší televize a slouží pouze pro přímou komunikaci mezi launcherem a službou Google Gemini.

#### Jak klíč získat a vložit během jedné minuty:

1. **Otevřete Google AI Studio:** Na mobilu nebo počítači přejděte na stránku **[aistudio.google.com](https://aistudio.google.com)** a přihlaste se svým běžným Google účtem (stejným, jaký používáte třeba pro Gmail nebo YouTube).
2. **Vygenerujte nový klíč:** V menu zvolte položku **Get API key** a klikněte na tlačítko **Create API key** *(pokud se při prvním spuštění zobrazí dotaz na vytvoření nového projektu nebo odsouhlasení podmínek, jednoduše ho potvrďte)*.
3. **Zkopírujte vygenerovaný kód:** Zobrazí se dlouhý textový klíč (začíná znaky `AIza...`). Zkopírujte ho do schránky tlačítkem **Copy**.
4. **Pošlete ho do TV přes QR kód:** Abyste nemuseli dlouhý kód složitě vyťukávat na dálkovém ovladači, otevřete v launcheru na televizi **Nastavení → QR kód**. Kód na obrazovce naskenujte fotoaparátem v mobilu, do otevřeného políčka vložte zkopírovaný klíč a uložte ho.

---

## 4. Odinstalace a návrat k původnímu prostředí

Protože původní systémový launcher zůstal po celou dobu zapnutý, návrat zpět je otázkou několika kliknutí bez jakéhokoliv rizika:

1. Otevřete v televizoru systémové **Nastavení → Aplikace → Zobrazit všechny aplikace**.
2. Najděte v seznamu **GlassTV**, otevřete jej a zvolte **Odinstalovat** → **OK**.
3. Stiskněte tlačítko **Zpět** na ovladači – televizor se okamžitě vrátí do svého původního prostředí. *(Volitelně můžete v Možnostech pro vývojáře opět vypnout ladění.)*

---

## 5. Soukromí a zabezpečení

▸ **Lokální přenos přes QR kód:** Webové rozhraní běží pouze dočasně ve vaší domácí Wi-Fi síti po dobu otevření dialogu a je chráněno jednorázovým bezpečnostním klíčem relace.  
▸ **Data zůstávají v TV:** Všechny uložené klíče, tokeny i vlastní tapety jsou uloženy výhradně lokálně v paměti vašeho zařízení.

---

## 6. O projektu

Glass TV Launcher vznikl z osobní záliby a zvědavosti, jak fungují aplikace pro Android TV – s cílem ověřit, zda dokáže člověk bez předchozích znalostí programování vytvořit s pomocí umělé inteligence a dostatku času plně funkční a vizuálně atraktivní prostředí. Celá aplikace byla navržena od úplného základu podle vlastní představivosti a zkušeností s různými operačními systémy (především Apple tvOS), bez použití jakýchkoli hotových šablon.

Pokud byste měli jakékoliv nápady na vylepšení, narazili na chybu nebo se jen chtěli podělit o dojmy z používání, budu rád, když mi napíšete na YouTube nebo zde na GitHub
