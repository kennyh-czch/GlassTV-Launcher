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
▸ **Doporučený hardware:** Minimálně **2 GB RAM** (ověřeno na *Xiaomi Mi Box S*, *Chromecast with Google TV*, *Google TV Streamer*, *Nvidia Shield TV* a chytrých TV značek Sony, Philips, TCL či Hisense s Android/Google TV).  
▸ **Nepodporováno:** Samsung (Tizen), LG (webOS) a necertifikované krabičky s klasickým mobilním Androidem (AOSP).

---

> **⚠️ Upozornění**  
> **GlassTV** je poskytován zcela zdarma „tak jak je“ (*as-is*), bez jakýchkoliv záruk na bezchybnou funkčnost na všech zařízeních. Instalaci aplikace, zapnutí režimu pro vývojáře i nastavení služby usnadnění přístupu provádíte **výhradně na vlastní odpovědnost**. Autor nenese odpovědnost za případné potíže se systémem, ztrátu dat ani jiné škody vzniklé používáním nebo nesprávným nastavením aplikace. Projekt není oficiálním produktem společnosti Google ani žádného výrobce televizorů.

---

## 1. Stažení a instalace (bez počítače a bez flashky)

Abyste nemuseli zjišťovat, jakou verzi systému váš televizor nebo box používá, stačí použít dvě bezplatné aplikace přímo z obchodu **Google Play**. Původní systémové prostředí zůstává zapnuté, takže vám **bude dál bez omezení fungovat Chromecast**.

1. **Stažení instalačního balíčku:**  
   ▸ Nainstalujte si z obchodu Google Play aplikaci **Downloader** (od *AFTVnews*).  
   ▸ Otevřete ji, do adresního řádku zadejte zkrácený kód **`DOPLŇ_SVŮJ_KÓD`** *(nebo přímý odkaz na `GlassTV.apk` ze sekce Releases)* a potvrďte **Go**.  
   ▸ Jakmile se soubor stáhne, klikněte na **Hotovo** *(pokud používáte starší Android TV 9–12, můžete kliknout rovnou na **Instalovat** a přeskočit krok 2)*.

2. **Povolení instalace pro novější Android TV / Google TV 13 a 14+:**  
   ▸ Otevřete v televizi **Nastavení → Předvolby zařízení** *(nebo **Systém**)* → **O zařízení** a 7× rychle klikněte na **Číslo sestavení**, dokud se nezobrazí *„Nyní jste vývojářem!“*.  
   ▸ Vraťte se o krok zpět, otevřete **Možnosti pro vývojáře** a zapněte **Ladění přes USB** *(případně **Bezdrátové ladění** / **Ladění přes síť**)*.  
   ▸ Z obchodu Google Play nainstalujte aplikaci **ADB TV: App Manager**, otevřete ji a na obrazovce potvrďte povolení ladění (*Vždy povolit* → **OK**).  
   ▸ V aplikaci **ADB TV** přejděte na **Instalovat** (*Install*), vyberte ze složky `Download` stažený soubor **`GlassTV.apk`** a nainstalujte jej. *(Pokud jste aplikaci předtím nainstalovali běžným správcem souborů, nejdříve ji v Nastavení → Aplikace odinstalujte.)*

---

## 2. Nastavení jako výchozí obrazovky (tlačítko Domů)

1. Spusťte **GlassTV** ze seznamu aplikací a otevřete **Nastavení** (ikonka ozubeného kolečka vpravo nahoře).
2. Sjeďte úplně dolů do sekce **SYSTÉM → Výchozí launcher** a klikněte na **Nastavit**.
3. V systémové nabídce *Usnadnění přístupu* vyberte **GlassTV Launcher** a přepněte přepínač na **Zapnuto**.
4. Stiskněte tlačítko **Domů (domeček)** na dálkovém ovladači – od této chvíle se bude automaticky otevírat **GlassTV**.

*(Poznámka pro Android TV / Google TV 14: Systém po úplném restartu zařízení ze zásuvky z bezpečnostních důvodů vypíná služby usnadnění přístupu všem launcherům třetích stran. Po tvrdém restartu boxu stačí přepínač v bodě 3 znovu zapnout.)*

---

## 3. Získání bezplatného klíče Gemini API *(volitelné)*

Základní vyhledávání filmů, seriálů a trailerů funguje ihned po instalaci. Pro plnou funkčnost AI asistenta, odpovědí z webu a hlasového ovládání chytré domácnosti stačí vložit bezplatný API klíč (tzv. *Free tier*):

1. Otevřete na telefonu nebo počítači stránku **aistudio.google.com** a přihlaste se svým běžným Google účtem.
2. V menu zvolte položku **Get API key** a klikněte na tlačítko **Create API key**.
3. Vygenerovaný kód zkopírujte, otevřete v launcheru **Nastavení → QR kód**, naskenujte jej telefonem a klíč pohodlně vložte z mobilu.

---

## 4. Soukromí a zabezpečení

▸ **Lokální přenos přes QR kód:** Webové rozhraní běží pouze dočasně ve vaší domácí Wi-Fi síti po dobu otevření dialogu a je chráněno jednorázovým bezpečnostním klíčem relace.  
▸ **Data zůstávají v TV:** Všechny uložené klíče, tokeny i vlastní tapety jsou uloženy výhradně lokálně v paměti vašeho zařízení.

---

## 5. O projektu

Glass TV Launcher vznikl z osobní záliby a zvědavosti, jak fungují aplikace pro Android TV – s cílem ověřit, zda dokáže člověk bez předchozích znalostí programování vytvořit s pomocí umělé inteligence a dostatku času plně funkční a vizuálně atraktivní prostředí. Celá aplikace byla navržena od úplného základu podle vlastní představivosti a zkušeností s různými operačními systémy (především Apple tvOS), bez použití jakýchkoli hotových šablon.

Pokud byste měli jakékoliv nápady na vylepšení, narazili na chybu nebo se jen chtěli podělit o dojmy z používání, budu rád, když mi napíšete na YouTube nebo zde na GitHub
