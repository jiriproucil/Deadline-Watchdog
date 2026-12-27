# Deadline Watchdog

[English](#guide-en) · [Česky](#guide-cs)

<a name="guide-en"></a>

## English

When does your car insurance expire? How long until the next vehicle inspection? Deadline Watchdog keeps track of IDs, contracts, insurance policies and warranties. You can keep a copy of each document with its expiry date and set several reminders.

The app opens in your browser and runs on your own computer. You can manage deadlines without an account or an internet connection.

![Overview of documents grouped by time left before expiry](assets/en/overview.png)

*See which documents have expired and which ones need renewing soon.*

### Download and run

Extract the entire [Windows x64 ZIP](https://github.com/jiriproucil/Deadline-Watchdog/releases/latest/download/Deadline-Watchdog-Windows-x64.zip) to a writable folder and run `DeadlineWatchdog.exe`. Python and pypdf are included. Keep the console open while you use the app. Press Ctrl+C to stop it. Back up the `data` folder before updating.

You may download, install and use the released program free of charge for personal and professional purposes, including commercial work. This permission excludes modification and redistribution. All other rights are reserved. Third-party components retain their own licenses.

### Run from source

1. Install [Python](https://www.python.org/downloads/) 3.9 or later. On Windows, select **Add python.exe to PATH** in the installer.
2. In the application repository, choose **Code → Download ZIP**. Extract the archive to a writable folder and open the folder containing `watchdog.py`.
3. Follow the instructions for your system. On macOS and Linux, run the command in a terminal in that folder.

| System | How to start |
| --- | --- |
| Windows | Double-click `start.bat`. |
| macOS | `bash start.command` |
| Linux | `bash start.sh` |

Your browser opens a local page, usually `http://127.0.0.1:8765/`. If it doesn't open, copy the address from the terminal. Keep the terminal open while you work. To stop the app, press `Ctrl+C` in that window.

Under **Settings → Language**, choose **English**. For numeric dates, choose **Month first** or **Day first** to match your documents, then click **Save settings**.

### Set your first reminder

1. Choose **Add → Add without a file**. Enter a **Title** such as “Vehicle inspection” and choose a category.
2. Enter the **Expiry date** shown on your document. In **Remind me in advance**, type `30, 7, 1` for reminders 30 days, a week and a day before the deadline.
3. Click **Save**. Open **Overview** to see your new entry and how many days are left.
4. Under **Export → Desktop notifications**, click **Send a test notification**. Once it appears, select **Turn on automatic reminders**.

Windows and macOS check your deadlines every day at 9 am and when you sign in. Linux checks when you sign in to your desktop and uses `notify-send` for notifications. Once reminders are enabled, you can close the app.

**For reminders on your phone**, choose **Export → Download calendar (.ics)** and import the file into your calendar. Repeat the export and import after changing your deadlines.

### Read a date from a document

Open **Add**, choose a file up to 40 MB and wait for the results. If the scan does not start automatically, click **Read document**. Check the suggested expiry date against the original. If the app found several dates, click the right one or enter it by hand. Click **Save** to keep the document with the entry.

![Checking the expiry date of a home insurance policy before saving](assets/en/review.png)

*When does the home insurance policy expire? The date `03/04/2027` can mean March 4 or April 3. Choose the date that matches the insurer’s date format.*

The **Add** page shows which formats the app can read on your computer. Only some formats need extra tools for automatic date extraction.

| Document type | What you need |
| --- | --- |
| DOCX, ODT and plain text | Python alone. |
| PDF with selectable text | Poppler’s `pdftotext` or the `pypdf` Python library. |
| Photos and scans | Tesseract with `eng` language data for English or `ces` for Czech. |
| Scanned PDF | Tesseract and Poppler’s `pdftoppm`. |

### Renewals and backups

- **Next period.** For recurring deadlines, set **Repeats**. Once you renew the contract, open its details and click **Renew for the next period**. Reminders now follow the new expiry date.
- **Ended contract.** Choose **Move to archive** to keep the files and exclude the entry from reminders and future calendar exports.
- **Backup.** By default, the app stores your data in the `data` folder next to the program. Choose **Export → Download backup (.zip)** to save the database and attachments to another drive. For regular backups, open **Settings → Automatic backup**.

---

<a name="guide-cs"></a>

## Česky

Kdy končí pojištění auta a kolik času zbývá do příští STK? Deadline Watchdog hlídá platnost dokladů, smluv, pojistek i záruk. U každého termínu můžete mít uložený příslušný dokument a nastavit si několik připomínek.

Aplikace se otevírá v prohlížeči a pracuje přímo na vašem počítači. K vedení přehledu nepotřebujete účet ani připojení k internetu.

![Přehled dokumentů rozdělených podle zbývající doby platnosti](assets/cs/overview.png)

*V přehledu hned poznáte, co už vypršelo a co bude brzy potřeba obnovit.*

### Stažení a spuštění

Rozbalte celý [ZIP pro Windows x64](https://github.com/jiriproucil/Deadline-Watchdog/releases/latest/download/Deadline-Watchdog-Windows-x64.zip) do zapisovatelné složky a spusťte `DeadlineWatchdog.exe`. Python i pypdf jsou součástí balíčku. Během práce nechte konzoli otevřenou. Program ukončíte stiskem Ctrl+C. Před aktualizací zálohujte složku `data`.

Vydaný program si můžete zdarma stáhnout, nainstalovat a používat pro osobní i pracovní účely včetně komerční práce. Povolení nezahrnuje úpravy ani další šíření programu. Ostatní práva zůstávají vyhrazena. Pro součásti třetích stran platí jejich vlastní licence.

### Spuštění ze zdrojů

1. Nainstalujte [Python](https://www.python.org/downloads/) 3.9 nebo novější. Ve Windows při instalaci zaškrtněte **Add python.exe to PATH**.
2. V repozitáři programu zvolte **Code → Download ZIP**. Archiv rozbalte do složky, do které můžete zapisovat. Otevřete složku se souborem `watchdog.py`.
3. Spusťte aplikaci podle tabulky. Příkazy pro macOS a Linux zadejte v terminálu v této složce.

| Systém | Spuštění |
| --- | --- |
| Windows | Poklepejte na `start.bat`. |
| macOS | `bash start.command` |
| Linux | `bash start.sh` |

V prohlížeči se otevře místní stránka, obvykle `http://127.0.0.1:8765/`. Když se neotevře, zkopírujte adresu z terminálu. Okno terminálu nechte během práce otevřené. Aplikaci ukončíte stiskem `Ctrl+C` v tomto okně.

**Češtinu** zapnete v **Settings → Language → Čeština**. Pro české dokumenty zvolte také **Day first** a klikněte na **Save settings**.

### První termín za pár minut

1. Otevřete **Přidat → Přidat bez souboru**. Do pole **Název** napište třeba „STK auta“ a vyberte kategorii.
2. Do pole **Konec platnosti** zadejte datum z dokladu. Do **Upozornit předem** napište `30, 7, 1`. Připomínky tak nastavíte na 30 dní, týden a den před vypršením platnosti.
3. Klikněte na **Uložit**. V **Přehledu** najdete nový záznam i počet zbývajících dní.
4. V části **Export → Upozornění na ploše** klikněte na **Poslat zkušební oznámení**. Jakmile se zobrazí, zvolte **Zapnout automatická upozornění**.

Ve Windows a macOS probíhá kontrola každý den v 9:00 a při přihlášení. V Linuxu probíhá při přihlášení do grafického prostředí a k oznámením používá `notify-send`. Po nastavení může být aplikace zavřená.

**Pro připomínky v telefonu** zvolte **Export → Stáhnout kalendář (.ics)** a importujte soubor do svého kalendáře. Po změně termínů export a import zopakujte.

### Jak získat datum z dokumentu

V části **Přidat** vyberte soubor do 40 MB. Pokud se načítání nespustí samo, klikněte na **Přečíst dokument**. Porovnejte navržený konec platnosti s předlohou. Jestli program našel více dat, můžete správné datum vybrat kliknutím nebo ho zadat ručně. Po potvrzení tlačítkem **Uložit** se k záznamu připojí i soubor.

![Kontrola konce platnosti pojištění domácnosti před uložením](assets/cs/review.png)

*Kdy končí pojištění domácnosti? Zápis `03/04/2027` může znamenat 3. dubna i 4. března. Vyberte datum podle toho, jak pojišťovna zapisuje den a měsíc.*

Stránka **Přidat** ukazuje, které formáty umí program na vašem počítači přečíst. Další nástroje potřebujete jen k automatickému čtení některých souborů.

| Typ dokumentu | Co je potřeba |
| --- | --- |
| DOCX, ODT a prostý text | Stačí Python. |
| PDF s označitelným textem | `pdftotext` z balíku Poppler nebo knihovna `pypdf` pro Python. |
| Fotografie a skeny | Tesseract s jazykovými daty `ces` pro češtinu nebo `eng` pro angličtinu. |
| Naskenované PDF | Tesseract a `pdftoppm` z balíku Poppler. |

### Obnova platnosti a zálohy

- **Další období.** U pravidelných termínů nastavte **Opakuje se**. Až smlouvu skutečně obnovíte, otevřete její detail a klikněte na **Prodloužit o další období**. Připomínky se začnou počítat od nového data.
- **Ukončená smlouva.** Volba **Přesunout do archivu** zachová soubory a vyřadí záznam z upozornění i dalších exportů kalendáře.
- **Záloha.** Data se ve výchozím nastavení ukládají do složky `data` vedle aplikace. V nabídce **Export → Stáhnout zálohu (.zip)** získáte databázi včetně příloh. Uložte ji na jiný disk. Pravidelné zálohy nastavíte v **Nastavení → Automatická záloha**.

[↑ English](#guide-en) · [↑ Česky](#guide-cs)

---

jiriproucil <j.proucil@gmail.com>
