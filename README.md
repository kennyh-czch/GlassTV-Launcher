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

Čistá domovská obrazovka bez reklam a vnucených doporučení. Průsvitné skleněné karty, jemné rozmazání pozadí a okamžitá odezva.

**📱 Pohodlné nastavení z mobilu přes QR kód**

Žádné zdlouhavé vyťukávání dlouhých tokenů na televizním ovladači. Stačí naskenovat QR kód telefonem a přes jednoduchou webovou stránku v domácí Wi-Fi jedním klepnutím nahrát vlastní tapety nebo uložit klíče pro Gemini a Home Assistant.

**🖼️ Online tapety, oblíbené a přizpůsobení plochy**

▸ **Hlasové i textové hledání tapet:** Procházení online kolekcí, vyhledávání tapet na libovolné téma, ukládání do **Oblíbených** a automatické střídání tapet každou minutu.  
▸ **Vlastní tapety z telefonu:** Nahrání vlastních fotek z galerie mobilu přímo na pozadí televize s automatickou optimalizací rozlišení.  
▸ **Barevné motivy:** Vestavěné minimalistické barevné přechody.  
▸ **Úprava aplikací na ploše:** Připnutí a seřazení nejpoužívanějších aplikací a skrytí nechtěných systémových položek s možností kdykoli je obnovit.

**🏠 Integrace Home Assistant *(volitelné)***

▸ Přehledová karta domácnosti se souhrnem aktivních světel, otevřených dveří, běžících zařízení a teplot v bytě *(pokud integraci nepoužíváte, karta se automaticky skryje)*.  
▸ Ovládání světel (zapnutí/vypnutí, jas, RGB barvy), zásuvek, vysavače nebo scén hlasem i textem.

**⛅ Počasí bez nutnosti registrace**

Přehledný widget počasí s rychlou volbou měst nebo zadáním vlastní obce – funguje okamžitě bez API klíče.

---

## 📱 Kompatibilita a požadavky

▸ **Systém:** Android TV 9.0 – 14+ / Google TV *(rozhraní Leanback, zobrazení na šířku)*.  
▸ **Doporučený hardware:** Minimálně **2 GB RAM** (ověřeno na *Xiaomi Mi Box S*, *Chromecast Google TV*, *nVidia Shield*).  
▸ **Nepodporováno:** Samsung (Tizen), LG (webOS) a necertifikované krabičky s klasickým mobilním Androidem (AOSP).

---

> **⚠️ Upozornění**  
> **GlassTV** je poskytován zcela zdarma „tak jak je“ (*as-is*), bez jakýchkoliv záruk na bezchybnou funkčnost na všech zařízeních. Instalaci aplikace, zapnutí režimu pro vývojáře i nastavení služby usnadnění přístupu provádíte **výhradně na vlastní odpovědnost**. Autor nenese odpovědnost za případné potíže se systémem, ztrátu dat ani jiné škody vzniklé používáním nebo nesprávným nastavením aplikace. Projekt není oficiálním produktem společnosti Google ani žádného výrobce televizorů.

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
   ▸ V levém panelu aplikace **ADB TV** vyberte **Instalovat aplikaci** *(Install)* a zvolte možnost **Instalovat z jiného zařízení** *(Install from another device)*.  
   ▸ Na obrazovce televizoru se zobrazí webová adresa ve tvaru **`adb.li/tvi`** a **párovací kód**.  
   ▸ Otevřete tuto adresu v internetovém prohlížeči na svém mobilu, tabletu nebo počítači, zadejte párovací kód z televize, v řádku pro výběr souboru vyberte stažený `.apk` balíček a odešlete jej k instalaci. *(Pokud jste aplikaci předtím zkoušeli nainstalovat přes běžný správce souborů, nejdříve ji v Nastavení TV odinstalujte.)*

---

## 2. Nastavení jako výchozí obrazovky (tlačítko Domů)

1. Spusťte **GlassTV** ze seznamu aplikací, otevřete **boční panel** a sjeďte úplně dolů na položku **Vzhled TV** *(ikonka ozubeného kolečka vpravo nahoře vede do systémového nastavení televizoru)*.
2. V otevřeném nastavení sjeďte úplně dolů a klikněte na tlačítko **Nastavit** *(u volby Výchozí launcher)*.
3. V otevřené systémové nabídce sjeďte úplně dolů na položku **GlassTV Launcher**, přepněte přepínač na **Zapnuto** a potvrďte **OK**.
4. Stiskněte tlačítko **Domů (domeček)** na dálkovém ovladači – od této chvíle se bude automaticky otevírat **GlassTV**.

▸ **Ruční cesta *(pokud tlačítko v nastavení GlassTV na vaší TV nereaguje)*:**  
Otevřete v televizoru přímo systémové **Nastavení → Přístupnost** *(u některých televizorů **Systém → Usnadnění přístupu**)*, sjeďte úplně dolů na **GlassTV Launcher**, zapněte přepínač a potvrďte **OK**.

*(Poznámka pro Android TV / Google TV 14: Systém po úplném restartu zařízení ze zásuvky z bezpečnostních důvodů vypíná služby usnadnění přístupu všem launcherům třetích stran. Po tvrdém restartu boxu stačí přepínač v bodě 3 znovu zapnout.)*

---

## 3. Odinstalace a návrat k původnímu prostředí

Protože původní systémový launcher zůstal po celou dobu zapnutý, návrat zpět je otázkou několika kliknutí bez jakéhokoliv rizika:

1. Otevřete v televizoru systémové **Nastavení → Aplikace → Zobrazit všechny aplikace**.
2. Najděte v seznamu **GlassTV**, otevřete jej a zvolte **Odinstalovat** → **OK**.
3. Stiskněte tlačítko **Domů (domeček)** na ovladači – televizor se okamžitě vrátí do svého původního prostředí. *(Volitelně můžete v Možnostech pro vývojáře opět vypnout ladění.)*

---

## 4. Získání bezplatného klíče Gemini API *(volitelné)*

Základní vyhledávání filmů, seriálů a trailerů funguje ihned po instalaci. Pro plnou funkčnost AI asistenta, odpovědí z webu a hlasového ovládání chytré domácnosti stačí vložit bezplatný API klíč (tzv. *Free tier*):

1. Otevřete na telefonu nebo počítači stránku **aistudio.google.com** a přihlaste se svým běžným Google účtem.
2. V menu zvolte položku **Get API key** a klikněte na tlačítko **Create API key**.
3. Vygenerovaný kód zkopírujte, otevřete v launcheru **Nastavení → QR kód**, naskenujte jej telefonem a klíč pohodlně vložte z mobilu.

---

## 5. Soukromí a zabezpečení

▸ **Lokální přenos přes QR kód:** Webové rozhraní běží pouze dočasně ve vaší domácí Wi-Fi síti po dobu otevření dialogu a je chráněno jednorázovým bezpečnostním klíčem relace.  
▸ **Data zůstávají v TV:** Všechny uložené klíče, tokeny i vlastní tapety jsou uloženy výhradně lokálně v paměti vašeho zařízení.

---

## 6. O projektu

Glass TV Launcher vznikl z osobní záliby a zvědavosti, jak fungují aplikace pro Android TV – s cílem ověřit, zda dokáže člověk bez předchozích znalostí programování vytvořit s pomocí umělé inteligence a dostatku času plně funkční a vizuálně atraktivní prostředí. Celá aplikace byla navržena od úplného základu podle vlastní představivosti a zkušeností s různými operačními systémy (především Apple tvOS), bez použití jakýchkoli hotových šablon.

Pokud byste měli jakékoliv nápady na vylepšení, narazili na chybu nebo se jen chtěli podělit o dojmy z používání, budu rád, když mi napíšete na YouTube nebo zde na GitHub
