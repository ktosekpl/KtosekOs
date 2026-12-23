First English information then Polish

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

English

Title: KtosekOs (v1.1) – Windows 11 26H2+ | Gaming & Privacy Optimized

Hi everyone! I am sharing my NTLite preset called KtosekOs (v1.1), based on Windows 11 26H2 (x64, Polish version — works for both clean ISO installation and image
deployment via DISM).

The main goal of the system is maximum stability combined with high performance:
the OS shouldn't cause issues with any software — games and everyday apps should work flawlessly, as I didn't remove critical system components.
(Note: Virtual Machine Platform is disabled and WSL is removed — if you need in-OS virtualization, you have to enable/reinstall them manually).

📥 How to apply the preset (Important!):
 1. Download the official Polish (if u want to just load the XML and apply) Windows 11 x64 (Multi-edition) ISO from Microsoft:
 2. https://www.microsoft.com/software-download/windows11
 3. Download NTLite 2026.11+ from: https://ntlite.com
 4. In NTLite, load the Windows 11 Pro for Workstations edition (the preset was created on it and automatically copies changes to Home and Pro as well, while
 5. removing unused editions).
  • Tip: If NTLite reports a missing KB5043080 file in your local cache under the "Updates" tab, you can uncheck/remove it or download it via the built-in Updates
    Downloader.
 7. Ventoy may not work (I restored the classic Windows Setup) — use Rufus (https://rufus.ie), a VM, or Dual Boot. Hardware requirements (TPM 2.0, Secure Boot,
 8. RAM) remain enabled.

🚀 Main changes:

 🎮 Gaming & Performance:
  • Disabled CPU-slowing security features: VBS (Core Isolation) and Spectre/Meltdown mitigations (FeatureSettingsOverride=3).
  • Disabled automatic BitLocker drive encryption (no SSD performance drops).
  • Enabled GPU scheduling, optimizations for windowed games, GlobalTimerResolutionRequests, and DirectPlay / Legacy Components for older games (FSE optimizations
    remain active).
  • Disabled Reserved Storage, Hibernation, Fast Startup, the SysMain (Superfetch) service, and ReadyBoost.
  • Added the "Ultimate Performance" power plan as an option in Control Panel (may be unavailable on Modern Standby laptops due to system limitations).
  • Enabled NTFS long file paths (>260 characters) and unlimited local account password expiration.
  • After installation, you will find Ktosko-Instalator.bat (a winget app installer) and a Control Panel (GodMode) folder on your Desktop.

 🔒 Privacy, System & Appearance:
  • Disabled telemetry, geolocation service, error reporting, and unnecessary background event logs (core system logs and BSOD crash dumps still work).
  • Disabled Copilot and AI features (Recall, Click to Do, AI in Notepad, AI agent in Settings).
  • Blocked OS ads, Spotlight, Search/Start Menu suggestions, and automatic app downloads (Candy Crush, TikTok, etc.).
  • Blocked OneDrive sync, settings backup, and disabled Edge background processes (Startup Boost and Background Mode).
  • Disabled SmartScreen, Smart App Control, and SpyNet filters (Windows Defender core remains active).
  • Classic Windows 10 context menu (with the "Take Ownership" option), dark theme, accent color on window title bars/borders, and disabled unnecessary menu
    animations.
  • UI & Explorer improvements:
   File Explorer opens to "This PC", shows file extensions and hidden files, hides Gallery, and disables the Recycle Bin move confirmation.
   On the taskbar, Search was changed to an icon, Task View/Chat were hidden, and "End Task" was added to the right-click menu.
   Clipboard history (Win+V) and Print Screen Snipping are enabled, and Sticky Keys pop-ups are disabled.

 ⚙️ Installation, Boot & Updates:
  • Editions & Setup: Restored the classic Windows Setup. The preset removes 7 redundant variants (N, Education, etc.) and keeps 3 editions: Home, Pro, and Pro
    for Workstations
    (Setup lets you choose the edition manually, though if the PC has an OEM key stored in BIOS, it may pick it automatically).
  • Local Account: Setup bypasses the Microsoft account sign-in requirement. You can log into an MS account normally later.
  • Boot & UAC: Verbose startup status messages enabled, classic text-based F8 boot menu, and custom text boot screen `sosboot.exe`
    (instead of the Windows logo and spinning circle, it displays the OS version, UEFI/BIOS mode, date/time/uptime, Secure Boot/DSE/TestSign/HVCI status, CPU,
    motherboard/BIOS, RAM, disks, loaded kernel modules and drivers with load order and size in KB, plus an optional 5-second pause via any key).
  • Permissions: UAC prompts on administrator accounts are suppressed (silent elevation; UAC core stays active for Store apps), and PowerShell policy is set to
    `Unrestricted`.
  • Updates: Disabled P2P (Delivery Optimization), automatic Microsoft Store app updates, and automatic background Windows Updates
    (on Home edition, the OS may still force them sometimes; you can still check for updates manually in Settings).

📦 What was kept, and what is gone?
 • Removed/Disabled apps & AI/speech features: Widgets, Click to Do, Teams, Outlook for Windows, Clipchamp, Weather, News, Solitaire, Sticky Notes, Power
   Automate, To Do, Dev Home,
   Family Safety, M365 Copilot, Paint, Calculator, Camera, Sound Recorder, Phone Link, Game DVR, Game Speech Window, Get Help, Feedback Hub, Narrator (Quickstart),
   Take a Test, Eye Control, Live Captions, Voice Access, Text-to-Speech (TTS), Steps Recorder.
 • Removed/Disabled system components & languages: 83 foreign language packs and IMEs (Polish and English remain), Polish features (handwriting, OCR, TTS), WSL,
   Remote Desktop client
   (`mstsc`), Internet Explorer feature, OneSync, App-V, UE-V, BranchCache, Work Folders client, IIS, MultiPoint, Windows To Go, ADAM, SimpleTCP, and selected
   background services
   (`MapsBroker`, `OneSyncSvc`, `PenService`, `PhoneSvc`, `WebClient`/WebDAV, `WMPNetworkSvc`, etc.).
 • Printing: Local and network printing should work normally, though some printing features are disabled.
 • Kept everything else: Windows Defender (without SmartScreen, Smart App Control, and SpyNet), Microsoft Store, Xbox / PC Game Pass, Bluetooth, Wi-Fi, SMB
   network file sharing, etc.
   (MS Store apps can easily be downloaded back, while features like WSL, RDP client, language packs, or OCR/TTS can be restored in Windows Settings).

⚠️ Notes & Recommendations:
 • Before installing on your main drive, I recommend testing the system on a Virtual Machine (VM) or a separate drive (Dual Boot).
 • Due to hibernation being disabled, if the battery drains to 0%, ur device will shut down instead of hibernating (saving your open work).
 • If no product key is used, personalization options in Settings may require Windows activation or manual configuration.

My Discord server: https://discord.gg/RXsE3XfGzD (Polish language only — topics: Windows + KtosekOs + Minecraft)

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

Polski

Tytuł: KtosekOs (v1.1) – Windows 11 26H2+ | Gaming & Privacy Optimized

Cześć wam! Udostępniam wam preset NTLite o nazwie KtosekOs (v1.1), bazujący na Windows 11 26H2 (x64, polski — działa przy czystej instalacji z ISO i przy wdrożeniu obrazu przez DISM).

Głównym założeniem systemu jest maksymalna stabilność połączona z wysoką wydajnością:
system nie powinien sprawiać problemów z żadnym oprogramowaniem — gry i codzienne aplikacje powinny działać bez zarzutu, ponieważ nie usuwałem krytycznych
komponentów systemu.
(Uwaga: funkcja Virtual Machine Platform jest wyłączona, a WSL usunięty — jeśli potrzebujesz wirtualizacji w systemie, musisz je ręcznie włączyć/doinstalować).

📥 Jak zaaplikować preset (Ważne!):
 1. Pobierz oficjalny, polski obraz ISO Windows 11 x64 (Multi-edition) ze strony Microsoftu: https://www.microsoft.com/software-download/windows11
 2. Pobierz NTLite 2026.11+ ze strony: https://ntlite.com
 3. W NTLite załaduj edycję Windows 11 Pro for Workstations (preset był tworzony na niej i automatycznie kopiuje zmiany również na Home i Pro, usuwając pozostałe
 4. edycje).
  • Wskazówka: jeśli w zakładce „Aktualizacje” NTLite zgłosi brak pliku KB5043080 w lokalnym cache, możesz go odznaczyć/usunąć lub pobrać przez wbudowany
    downloader aktualizacji.
 6. Ventoy może nie działać (przywróciłem klasyczny instalator) — użyj Rufusa (https://rufus.ie), Vm lub Dual Boota. Wymagania sprzętowe (TPM 2.0, Secure Boot,
 7. RAM) pozostają włączone.

🚀 Najważniejsze zmiany:

 🎮 Gaming i Wydajność:
  • Wyłączone zabezpieczenia spowalniające procesor: VBS (Izolacja rdzenia) oraz mitigacje Spectre/Meltdown (FeatureSettingsOverride=3).
  • Wyłączone automatyczne szyfrowanie dysków BitLocker (brak spadków wydajności SSD).
  • Włączone planowanie GPU, optymalizacje gier w oknie, GlobalTimerResolutionRequests oraz DirectPlay / Legacy Components dla starszych gier (optymalizacje FSE
    pozostają aktywne).
  • Wyłączona pamięć zarezerwowana, hibernacja, Szybkie uruchamianie (Fast Startup), usługa SysMain (Superfetch) oraz ReadyBoost.
  • Dodatkowy plan zasilania „Najwyższa wydajność” skopiowany do wyboru w Panelu sterowania (na laptopach z Modern Standby może być niedostępny przez ograniczenia
    systemu).
  • Włączone długie ścieżki plików NTFS (>260 znaków) oraz nielimitowany czas ważności hasła konta lokalnego.
  • Na pulpicie po instalacji znajdziesz Ktosko-Instalator.bat (instalator aplikacji przez winget) i folder Panel Sterowania (GodMode).

 🔒 Prywatność, System i Wygląd:
  • Wyłączona telemetria, usługa geolokalizacji, raportowanie błędów oraz zbędne dzienniki zdarzeń w tle (logi systemowe oraz zrzuty awarii BSOD nadal działają).
  • Wyłączony Copilot oraz funkcje AI (Recall, Click to Do, AI w Notatniku, agent AI w Ustawieniach).
  • Zablokowane reklamy w systemie, Spotlight, sugestie w wyszukiwarce/Menu Start i automatyczne pobieranie aplikacji (Candy Crush, TikTok itp.).
  • Zablokowana synchronizacja OneDrive, kopia zapasowa ustawień oraz wyłączone procesy Edge w tle (Startup Boost i Background Mode).
  • Wyłączone filtry SmartScreen, Smart App Control i SpyNet (rdzeń Windows Defendera pozostaje aktywny).
  • Klasyczne menu kontekstowe z Windows 10 (z opcją „Przejmij na własność”), ciemny motyw, kolor wiodący na paskach okien oraz wyłączone zbędne animacje menu.
  • Usprawnienia UI i Eksploratora:
    Eksplorator otwiera się w „Ten komputer” pokazuje rozszerzenia plików i ukryte pliki, ukrywa Galerię oraz wyłącza potwierdzenie przenoszenia do Kosza.
    Na pasku zadań zmieniono wyszukiwarkę na ikonę, ukryto Widok zadań/Czat i dodano „Zakończ zadanie” pod PPM.
    Włączona historia schowka (Win+V), wycinanie pod Print Screen i wyłączone wyskakujące okno Klawiszy trwałych.

 ⚙️ Instalacja, Rozruch i Aktualizacje:
  • Edycje i instalator: Przywrócony klasyczny instalator. Preset usuwa 7 zbędnych wariantów (N, Education itp.) i zostawia 3 edycje: Home, Pro oraz Pro for
    Workstations
    (instalator pozwala wybrać edycję ręcznie, ale jeśli komputer ma klucz OEM zapisany w BIOS-ie, możliwe że dobierze ją automatycznie).
  • Konto lokalne: Instalator omija wymóg logowania kontem Microsoft. Później można normalnie zalogować się na konto MS.
  • Rozruch (Boot) i UAC: Włączone szczegółowe komunikaty statusu (verbose status), klasyczne tekstowe menu rozruchu F8 oraz autorski tekstowy ekran startowy
    `sosboot.exe`
    (wyświetla wersję systemu, procesory, pamięć, ładowane sterowniki `.sys`, UEFI/BIOS, datę/godzinę/uptime, stan Secure Boot/DSE/HVCI, płytę/BIOS, dyski, moduły
    jądra z kolejnością i rozmiarem w KB oraz opcjonalną 5-sekundową pauzę dowolnym klawiszem zamiast logo Windows i kółka ładowania).
  • Uprawnienia: Monity UAC na koncie administratora są wyciszone (ciche podnoszenie uprawnień, rdzeń UAC działa dla aplikacji Store), a PowerShell ma ustawioną
    politykę `Unrestricted`.
  • Aktualizacje: Wyłączone P2P (Optymalizacja dostarczania), automatyczne aktualizacje aplikacji w Microsoft Store oraz automatyczne pobieranie aktualizacji
    Windows w tle
    (w edycji Home system może je czasem wymusić; w Ustawieniach nadal można sprawdzać aktualizacje ręcznie).

📦 Co zostało w systemie, a co zniknęło?
 • Usunięte/Wyłączone aplikacje i funkcje AI/mowy: Widżety, Click to Do, Teams, Outlook for Windows, Clipchamp, Pogoda, News, Solitaire, Sticky Notes, Power
   Automate, To Do, Dev Home,
   Family Safety, M365 Copilot, Paint, Kalkulator, Aparat, Rejestrator dźwięku, Łącze z telefonem, Game DVR, Game Speech Window, Uzyskaj pomoc, Centrum opinii,
   Narrator (Szybki start),
   Wypełnij test, Sterowanie wzrokiem, Napisy na żywo, Dostęp głosowy, Zamiana tekstu na mowę (TTS), Rejestrator kroków.
 • Usunięte/Wyłączone składniki systemowe i języki: 83 obce pakiety językowe i edytory IME (zostaje polski i angielski), funkcje PL (pismo odręczne, OCR, TTS),
   WSL, klient Pulpitu zdalnego
   (`mstsc`), funkcja Internet Explorer, OneSync, App-V, UE-V, BranchCache, Klient folderów roboczych, IIS, MultiPoint, Windows To Go, ADAM, SimpleTCP oraz
   wybrane usługi w tle
   (`MapsBroker`, `OneSyncSvc`, `PenService`, `PhoneSvc`, `WebClient`/WebDAV, `WMPNetworkSvc` itp.).
 • Drukowanie: Drukowanie lokalne i sieciowe powinno działać normalnie, ale w Funkcjach systemu wyłączono kilka funkcji drukowania.
 • Zostało wszystko inne: Windows Defender (bez SmartScreen, Smart App Control i SpyNet), Microsoft Store, Xbox / PC Game Pass, Bluetooth, Wi-Fi, udostępnianie
   plików SMB w sieci itd.
   (Aplikacje ze Sklepu MS można łatwo pobrać z powrotem, natomiast funkcje takie jak WSL, klient RDP, pakiety językowe czy OCR/TTS przywraca się w Ustawieniach
   systemu Windows).

⚠️ Uwagi i zalecenia:
 • Przed wgraniem na główny dysk zalecam przetestowanie systemu na maszynie wirtualnej (VM) lub na osobnym dysku (Dual Boot).
 • Z uwagi na wyłączoną hibernację, po rozładowaniu baterii do zera twoje urządzenie wyłączy się zamiast zahibernować (zapisać otwartą pracę).
 • Jeśli nie używa się klucza aktywacyjnego, opcje personalizacji w Ustawieniach mogą wymagać aktywacji Windowsa lub ręcznego ustawienia.

Mój serwer discord https://discord.gg/RXsE3XfGzD (tylko język polski — tematyka: Windows + KtosekOs + Minecraft)
