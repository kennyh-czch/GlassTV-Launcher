# GlassTV - Android Launcher

<img width="1311" height="728" alt="image" src="https://github.com/user-attachments/assets/4870503f-f93f-4df3-a30c-6f87535bcce6" />




**Podporovaná zařízení a požadavky:** Chytré televizory a multimediální boxy se systémem **Android TV** a **Google TV** (rozhraní *Leanback*, zobrazení na šířku). Plně přizpůsobeno pro ovládání dálkovým ovladačem (bez nutnosti dotykové obrazovky), s podporou hlasového vyhledávání i připojení k internetu.

---

## 1. Příprava televizoru (Aktivace režimu pro vývojáře)
Aby bylo možné později nastavit nový launcher jako hlavní obrazovku, musíte v televizoru nejprve zapnout skryté možnosti pro vývojáře:

1. Otevřete v televizoru **Nastavení** (ikonka ozubeného kolečka) a přejděte do sekce **Předvolby zařízení** (u některých televizorů **Systém**) → **O zařízení** (nebo **Informace**).
2. Sjeďte úplně dolů na položku **Číslo sestavení** (případně *Verze jádra OS Android TV*).
3. Mačkejte na ni prostředním tlačítkem (**OK**) na dálkovém ovladači **7× rychle za sebou**, dokud se na obrazovce neobjeví hláška *„Nyní jste vývojářem!“*.
4. Vraťte se o jeden krok zpět do **Předvolby zařízení** (nebo **Systém**), otevřete nově zobrazenou nabídku **Možnosti pro vývojáře** a zapněte **Ladění přes USB** (případně také **Ladění přes síť / bezdrátové ladění**, pokud jej televizor nabízí).

---

## 2. Instalace a nastavení jako výchozí obrazovky
1. Stáhněte instalační balíček `.apk` do televizoru a nainstalujte jej pomocí výchozího správce souborů nebo libovolného instalátoru z obchodu Google Play *(pokud vás systém vyzve, povolte v nastavení instalaci aplikací z neznámých zdrojů)*.
2. Po dokončení instalace se **Glass TV Launcher** zobrazí v nabídce jako běžná aplikace.

> **POZOR – DŮLEŽITÉ UPOZORNĚNÍ!!!**
> **Nový launcher si NEJPRVE důkladně vyzkoušejte spuštěním z nabídky aplikací!!! Původní systémový launcher zakažte AŽ VE CHVÍLI, kdy si ověříte, že vám Glass TV Launcher na vašem televizoru plně vyhovuje a funguje bez problémů!!! Pokud byste původní prostředí zakázali dříve, mohli byste zůstat bez domovské obrazovky!**

3. Jakmile jste s launcherem spokojeni a chcete jej nastavit natrvalo, stáhněte si z obchodu Google Play aplikaci **ADB TV: App Manager** (případně *Launcher Manager*).
4. Při prvním spuštění aplikace **ADB TV** potvrďte na obrazovce televizoru dotaz na povolení ladění (*Vždy povolit* → **OK**).
5. V seznamu aplikací najděte a **zakažte** původní systémový launcher:
   * **Zařízení se systémem Google TV:** `com.google.android.apps.tv.launcherx`
   * **Zařízení se systémem Android TV:** `com.google.android.tvlauncher`
6. Stiskněte tlačítko **Domů (domeček)** na ovladači – systém automaticky nastaví **Glass TV Launcher** jako výchozí domovskou obrazovku. *(Původní launcher se tím z televizoru nesmaže, pouze se uspí; kdykoli jej můžete v aplikaci ADB TV jedním kliknutím znovu povolit.)*

---

## 3. Získání bezplatného klíče Gemini API
Pro plnou funkčnost chytrého vyhledávání a filmových přehledů je zapotřebí bezplatný API klíč (tzv. *Free tier*):

1. Otevřete na telefonu nebo počítači stránku **aistudio.google.com** a přihlaste se svým běžným Google účtem.
2. V menu zvolte položku **Get API key** a klikněte na tlačítko **Create API key**.
3. Vygenerovaný kód zkopírujte a **bezpečně si jej uložte** (například do poznámek v telefonu), abyste jej mohli snadno vložit do nastavení launcheru.

---

## 4. První nastavení a hlavní funkce
* **Úprava ikon na ploše:** Dlaždice aplikací na domovské obrazovce můžete libovolně přesouvat a seřadit podle svých preferencí.
* **Rychlé nastavení přes QR kód:** V sekci *Nastavení vzhledu* otevřete konfiguraci pomocí QR kódu a naskenujte jej fotoaparátem v telefonu. V otevřeném formuláři stačí vložit váš **Gemini API klíč** (případně doplnit údaje k Home Assistantu) a nastavení uložit.
* **Home Assistant (volitelné):** Propojení s chytrou domácností není povinné. Pokud integraci vypnete, ovládání domácnosti se automaticky skryje i z ovládacího centra (*Control Center*).
* **Vlastní tapety:** Kromě přednastavených kategorií můžete nahrát až **5 vlastních fotografií**, které následně naleznete v kategorii *Vlastní*. Launcher podporuje také automatickou rotaci tapet v intervalu **1 minuty**.
* **Počasí:** Aktuální předpověď si můžete nastavit výběrem z připravených předvoleb, nebo zadáním vlastního názvu města.
* **Chytrý vyhledávač:** Vyhledávací lišta v horní části plochy zobrazuje podrobné informace o filmech a seriálech, odpovídá na obecné dotazy (stejně jako asistent Gemini) a při aktivním propojení s Home Assistantem umožňuje také ovládat chytrou domácnost.

---

## 5. O projektu
Glass TV Launcher vznikl z osobní záliby a zvědavosti, jak fungují aplikace pro Android TV – s cílem ověřit, zda dokáže člověk bez předchozích znalostí programování vytvořit s pomocí umělé inteligence a dostatku času plně funkční a vizuálně atraktivní prostředí. Celá aplikace byla navržena od úplného základu podle vlastní představivosti a zkušeností s různými operačními systémy (především Apple tvOS), bez použití jakýchkoli hotových šablon.
