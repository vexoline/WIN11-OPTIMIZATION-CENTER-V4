<div align="center">

# Windows 11 Optimization Center V.41 (4.1)

**English:** [English README](README.md) · **Polski:** [README po polsku](README_PL.md)

**Polski:** Centrum sterowania WinUI 3 dla systemu Windows 11 i zestaw narzędzi PowerShell do zarządzania zasilaniem USB oraz konfiguracji kart sieciowych Intel Wi-Fi 6E AX210 i Realtek RTL8125 2.5GbE.

[![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows&logoColor=white)](#requirements)
[![WinUI 3](https://img.shields.io/badge/GUI-WinUI%203-6B4FBB)](#winui-3-app)
[![Languages](https://img.shields.io/badge/J%C4%99zyki-English%20%2F%20Polski-107C10)](#features)
[![Architecture](https://img.shields.io/badge/Architektura-x64-6A5ACD)](#requirements)
[![License](https://img.shields.io/badge/Licencja-GPL--3.0-2EA44F)](LICENSE)

<p>
  <a href="https://github.com/vexoline/windows-11-optimization-center/releases/latest">
    <img alt="Pobierz aplikację WinUI 3 V.41 x64" src="https://img.shields.io/badge/Pobierz-V.41%20x64-107C10?style=for-the-badge&logo=windows&logoColor=white">
  </a>
  <a href="https://github.com/vexoline/windows-11-optimization-center/releases">
    <img alt="Zobacz informacje o wydaniach" src="https://img.shields.io/badge/Zobacz-Informacje%20o%20wydaniach-0078D4?style=for-the-badge&logo=github&logoColor=white">
  </a>
  <a href="WIN11_SET_ADV_DEV_OPT_NET_USB_PWR_V4b.ps1">
    <img alt="Otwórz skrypt PowerShell" src="https://img.shields.io/badge/Otw%C3%B3rz-Skrypt%20PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white">
  </a>
</p>

**Wykrywaj karty. Wybierz profil. Śledź postęp na żywo.**

</div>

---

<a id="features"></a>
## ✨ W skrócie

| ⚡ Aplikacja WinUI 3 | 🛠️ PowerShell | 🌐 English + Polski |
|---|---|---|
| Natywny interfejs Windows z wykrywaniem kart, profilami, statusem na żywo i dziennikami. | Bezpośredni dostęp do skryptu konfigurującego USB i sieć. | Aplikacja uruchamia się po angielsku; język polski można wybrać w selektorze języka. |

Przenośna aplikacja x64 jest publikowana jako **samodzielne archiwum ZIP**. Rozpakuj je i uruchom `Win11OptimizationCenter.exe`; osobna instalacja .NET nie jest wymagana.

<a id="winui-3-app"></a>
## 🚀 Aplikacja WinUI 3

Panel umożliwia sprawdzanie fizycznych kart sieciowych i wybór sposobu zastosowania obsługiwanych ustawień. Zawiera:

- listę kart z liczbą wykrytych i podłączonych kart;
- selektor języka angielskiego/polskiego oraz opisy profili aktualizowane po dokonaniu wyboru;
- okno Informacje z wersją aplikacji, autorem oraz odnośnikami do GitHub i poczty e-mail;
- status operacji i przewijany panel bieżących komunikatów;
- ukryte okno PowerShell; postęp jest wyświetlany w aplikacji, a monit UAC pozostaje widoczny;
- obsługę jasnego, ciemnego i wysokiego kontrastu;
- dzienniki zapisywane w `%LOCALAPPDATA%\Win11OptimizationCenter\Log`.

### Wybór profilu

| Profil | Działanie |
|---|---|
| **Standard** | Stosuje obsługiwane ustawienia zasilania USB i sieci oraz dostępne opcje sterowników. |
| **Diagnostic** | Stosuje ustawienia profilu Standard i zapisuje szczegółowy dziennik operacji. |
| **Test** | Symuluje operację bez zmiany ustawień systemu. |
| **Custom** | Ogranicza zmiany sieciowe do wybranej karty. Ustawienia zasilania USB są nadal przetwarzane. |

### Pobieranie i uruchamianie

1. Otwórz [najnowsze wydanie](https://github.com/vexoline/windows-11-optimization-center/releases/latest) i pobierz `Win11OptimizationCenter-v41-x64.zip`.
2. Rozpakuj całe archiwum do folderu i uruchom z niego `Win11OptimizationCenter.exe`. Pozostaw pliki pomocnicze obok programu.
3. Wybierz kartę i profil, a następnie zapoznaj się z opisem profilu.
4. Wybierz **Apply** i zaakceptuj monit UAC systemu Windows tylko wtedy, gdy chcesz wprowadzić zmiany.

## ⚙️ Obsługiwane ustawienia

Skrypt wyłącza funkcję USB Selective Suspend dla zasilania sieciowego i bateryjnego w aktywnym planie zasilania. Wyłącza także opcję zarządzania energią dla wykrytych koncentratorów USB. Zarządzanie energią kart sieciowych jest osobnym ustawieniem — może obejmować wszystkie karty albo, w profilu Custom, tylko wybraną kartę.

| Zakres / karta | Przykładowe ustawienia |
|---|---|
| **USB** | USB Selective Suspend (zasilanie sieciowe/bateryjne); zarządzanie energią dla wykrytych koncentratorów USB. |
| **Karty sieciowe** | Zarządzanie energią kart sieciowych w systemie Windows; globalnie albo dla wybranej karty. |
| **Intel Wi-Fi 6E AX210 160 MHz** | Zarządzanie energią urządzenia wyłączone; MIMO Power Save = No SMPS; Transmit Power = Highest; Roaming Aggressiveness = Lowest; Throughput Booster = Enabled; U-APSD = Disabled. |
| **Realtek RTL8125 2.5GbE** | EEE / Green Ethernet / Gigabit Lite i Interrupt Moderation = Disabled; Power Saving Mode = Disabled; RX/TX Buffers = 4096; wybudzanie po wyłączeniu (Wake-on-LAN, magic packet i pattern match) = Disabled; WOL shutdown link speed = Not Speed Down; EEE Max Support Speed i Speed & Duplex = 2.5 Gbps Full Duplex; Priority & VLAN = Priority Enabled. |

Właściwości sterownika są zmieniane tylko wtedy, gdy zainstalowany sterownik udostępnia pasującą opcję. Skrypt obsługuje wymienione warianty AX210 i RTL8125; nie oznacza to obsługi wszystkich kart Intel Wi-Fi ani Realtek Ethernet.

## 🧰 Szybki start PowerShell

Uruchom skrypt w podwyższonej sesji PowerShell:

```powershell
.\WIN11_SET_ADV_DEV_OPT_NET_USB_PWR_V4b.ps1
```

Skrypt nie zmienia zasad wykonywania. Jeśli organizacja ogranicza uruchamianie skryptów, stosuj się do jej zasad zamiast osłabiać zabezpieczenia systemowe.

## 🧑‍💻 Budowanie ze źródeł

Projekt WinUI 3 korzysta z .NET 10, Windows App SDK i CommunityToolkit.Mvvm. W katalogu głównym repozytorium uruchom:

```powershell
winapp run .\Win11OptimizationCenter\Win11OptimizationCenter.csproj --arch x64 --debug-output
```

Aby utworzyć przenośne, samodzielne archiwum ZIP:

```powershell
.\Win11OptimizationCenter\Publish-Portable.ps1 -CreateZip -SelfContained
```

Opublikowana samodzielna wersja zawiera środowisko uruchomieniowe. Mniejszy pakiet niesamodzielny wymaga .NET 10 Desktop Runtime i Windows App SDK Runtime.

## 🛡️ Bezpieczeństwo i zgodność

- Zapisz swoją pracę przed zastosowaniem ustawień systemowych.
- Rozważ utworzenie punktu przywracania systemu Windows.
- Zmiany mogą wpływać na czas pracy baterii, roaming, opóźnienia lub zgodność urządzeń; poprawa wydajności nie jest gwarantowana.
- Sprawdź wybraną kartę i profil oraz przeczytaj komunikaty po zastosowaniu ustawień.
- Opcje sterowników nie są dostępne na każdym urządzeniu.

## 📦 Pliki projektu i wydania

| Element | Opis |
|---|---|
| [`Win11OptimizationCenter/`](Win11OptimizationCenter/) | Źródła aplikacji WinUI 3, zasoby i skrypt publikowania wersji przenośnej. |
| [`WIN11_SET_ADV_DEV_OPT_NET_USB_PWR_V4b.ps1`](WIN11_SET_ADV_DEV_OPT_NET_USB_PWR_V4b.ps1) | Samodzielny skrypt optymalizacyjny PowerShell. |
| [`Win11OptimizationCenter-v41-x64.zip`](https://github.com/vexoline/windows-11-optimization-center/releases/download/winui-en-pl-2026-12-17-v41/Win11OptimizationCenter-v41-x64.zip) | Aktualne samodzielne wydanie x64 V.41 (4.1). Rozpakuj całe archiwum i uruchom `Win11OptimizationCenter.exe`; program wymaga dołączonych plików środowiska uruchomieniowego i plików pomocniczych. |
| [`SHA256SUMS.txt`](https://github.com/vexoline/windows-11-optimization-center/releases/download/winui-en-pl-2026-12-17-v41/SHA256SUMS.txt) | Suma kontrolna SHA-256 archiwum ZIP. |
| [Wszystkie wydania](https://github.com/vexoline/windows-11-optimization-center/releases) | Poprzednie wersje i informacje o wydaniach. |
| [`LICENSE`](LICENSE) | GNU General Public License v3.0. |

<a id="requirements"></a>
## 📋 Wymagania

- Windows 11, 64-bit (x64) dla opublikowanej aplikacji graficznej.
- Zgoda administratora w monicie UAC, aby zastosować ustawienia systemowe.
- .NET 10 SDK i WinApp CLI do budowania i uruchamiania projektu źródłowego.

---

<div align="center">

### ⚡ Konfiguruj rozsądnie. Zachowaj kontrolę nad każdą zmianą.

**Windows 11 · WinUI 3 · PowerShell · English / Polski**

[![Pobierz aplikację](https://img.shields.io/badge/Pobierz%20aplikacj%C4%99-V.41%20x64-107C10?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/vexoline/windows-11-optimization-center/releases/latest)

</div>
