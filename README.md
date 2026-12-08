# RQGen — Wieloplatformowe środowisko IDE dla języków HDL (Verilog / SystemVerilog / VHDL)

**RQGen** to wieloplatformowe (Linux, Windows, macOS) środowisko programistyczno-sprzętowe (EDA) przeznaczone do projektowania, parametryzacji, symulacji oraz syntezy układów cyfrowych w językach **Verilog**, **SystemVerilog** i **VHDL**.

Aplikacja łączy wygodę nowoczesnego IDE z architekturą wielookienkową inspirowaną programem FreeCAD, spinając w jednym miejscu otwarty łańcuch narzędzi **FPGA** oraz **ASIC**, wbudowany **RISC-V ISA Explorer** oraz wizualną konfigurację projektów bez konieczności ręcznej edycji plików konfiguracyjnych.

---

## 1. Główne założenia funkcjonalne

* **Wieloplatformowość (Linux / Windows / macOS):**
  Natywny interfejs graficzny oparty na .NET 10 i Avalonia UI oraz warstwa abstrakcji procesów (`IProcessRunner`) obsługująca zarówno lokalne instalacje narzędzi (np. OSS CAD Suite), jak i środowiska uruchomieniowe WSL2 na Windowsie.
* **Pełna obsługa Verilog, SystemVerilog i VHDL (w tym projektów mieszanych):**
  Zarządzanie plikami `.v`, `.sv` oraz `.vhd`/`.vhdl` w ramach jednej sesji projektu, z automatycznym doborem kompilatora i analizatora składni pod dany język.
* **Wizualna konfiguracja „Zero-Config” (UI $\rightarrow$ `rqgen.project.json`):**
  Nowe projekty startują z gotowym zestawem domyślnych ustawień. Wszystkie opcje projektowe, parametry generatorów i flagi narzędzi konfigurowane są za pomocą kontrolek w interfejsie graficznym, a stan zapisywany jest w czystym, przyjaznym dla systemów kontroli wersji pliku `rqgen.project.json`.
* **Generatory kodu i automatyzacja boilerplate'u:**
  Automatyczne generowanie powtarzalnych struktur RTL w wybranym języku docelowym (Verilog lub VHDL) na podstawie wspólnego modelu obiektowego:
  * automatów skończonych (FSM) z wybranym kodowaniem stanów (`Binary`, `One-Hot`, `Gray`),
  * banków rejestrów sterujących (CSR) wraz z odpowiadającymi im plikami nagłówkowymi C (`*.h`),
  * wrapperów standardowych magistral (`AXI4-Lite`, `Wishbone`, `Avalon`),
  * modułów integrujących `top_level` oraz szkieletów testbenchy weryfikacyjnych.
* **Wbudowany RISC-V ISA Explorer:**
  Niezależne narzędzie umożliwiające przeglądanie standardowych rozszerzeń (`RV32I`/`RV64I`, `M`, `A`, `F`, `D`, `C`, `B`, `V`, `Zkn`), interaktywne dekodowanie i kodowanie 32-bitowych słów instrukcji (podgląd pól `opcode`, `rd`, `funct3`, `rs1`, `rs2`, `funct7`) oraz generowanie szkieletów dekoderów instrukcji w HDL.
* **Zintegrowany przepływ narzędzi EDA (FPGA & ASIC):**
  1. **Linting i analiza na żywo:** sprawdzanie składni i ostrzeżeń przez `Verilator` oraz `GHDL`.
  2. **Symulacja funkcjonalna:** uruchamianie testbenchy przy użyciu `Icarus Verilog` / `Verilator` oraz `GHDL` z eksportem przebiegów czasowych (`.vcd` / `.fst`).
  3. **Synteza logiczna (`Yosys` + `ghdl-yosys-plugin`):** estymacja zużycia zasobów (LUT, FF, bramki) oraz generowanie schematów bramkowych (`.svg`).
  4. **Implementacja fizyczna:** obsługa przepływów **FPGA** (`nextpnr`) oraz **ASIC** (`OpenLane` / PDK `sky130`) z wizualizacją metryk ($f_{\max}$, powierzchnia, WNS/TNS).
* **Wbudowany licznik czasu projektu (`ProjectTimerService`):**
  Śledzenie aktywnego czasu pracy nad projektem z wykrywaniem bezczynności użytkownika i trwałym zapisem w `rqgen.project.json`.
* **Ciągła optymalizacja PPA (*Power – Performance – Area*) [Planowane v2]:**
  Interaktywny trójkąt barycentryczny w UI pozwalający płynnie ustalać wagi między zużyciem mocy, częstotliwością maksymalną ($f_{\max}$) a powierzchnią układu, tłumaczone automatycznie na flagi syntezy (`abc`), styl kodowania FSM oraz mechanizmy *clock gating*.

---

## 2. Architektura oprogramowania

Projekt jest rozwijany w języku **C#** na platformie **.NET 10** z wykorzystaniem biblioteki graficznej **Avalonia UI** oraz wzorca **MVVM** (`CommunityToolkit.Mvvm`).

### Podział odpowiedzialności (Clean Architecture)

| Warstwa | Projekt | Odpowiedzialność |
| :--- | :--- | :--- |
| **Logika domenowa** | `RQGen.Core` | Model projektu HDL, baza instrukcji RISC-V ISA, emitery kodu Verilog/VHDL, serializacja `rqgen.project.json`, abstrakcja procesów wieloplatformowych (`IProcessRunner`), kontener sesji (`ProjectSession`) oraz serwis zliczania czasu (`ProjectTimerService`). Zero zależności od UI. |
| **Warstwa prezentacji** | `RQGen.UI` | Okna i własne kontrolki Avalonia UI (AXAML), ViewModele, style wizualne oraz serwisy zarządzające cyklem życia okien (`IWindowService`). |

### Wzorzec wielookienkowy „Project Hub” (inspirowany FreeCAD)

Zamiast jednego przeładowanego okna z dziesiątkami zakładek, interfejs dzieli się na:
1. **Główne okno centralne (`ProjectHubWindow`):** wyświetla dokumentację `README.md` aktywnego projektu, licznik czasu pracy, zbiorcze metryki z ostatnich przebiegów EDA oraz panel uruchamiania narzędzi.
2. **Niezależne okna satelitarne:** dedykowane okna dla poszczególnych zadań (Edytor HDL, Konfigurator projektu / Generator modułów, RISC-V ISA Explorer, Symulator, Podgląd schematu Yosys), umożliwiające wygodną pracę wielomonitorową.

### Kontrakt zarządzania oknami (`IWindowService`)

Komunikacja między logiką ekranów a oknami systemu operacyjnego jest odseparowana przez interfejs `IWindowService` oparty na trzech założeniach:
* **Podejście generyczne (*ViewModel-First*):** okna są otwierane na podstawie typu `ViewModelu` (`OpenToolWindow<TViewModel>`), bez wiązania logiki z konkretnymi klasami `Window`.
* **Wiele instancji równolegle:** możliwość otwarcia kilku okien tego samego narzędzia jednocześnie (np. dwóch edytorów plików lub porównania wyników syntezy różnych wariantów architektury).
* **Jawny kontekst sesji:** każde otwierane okno otrzymuje referencję do współdzielonego obiektu `ProjectSession`, dzięki czemu zmiany parametrów w UI natychmiast aktualizują model i plik `rqgen.project.json`.

---

## 3. System wizualny i paleta kolorów

Interfejs zaprojektowano w ciemnym motywie (*Obsidian & Royal Violet*) zoptymalizowanym pod kątem długiej pracy z kodem HDL i schematami logicznymi:

| Rola w interfejsie | Klucz zasobu (`App.axaml`) | Kolor HEX | Przeznaczenie |
| :--- | :--- | :--- | :--- |
| **Tło główne** | `AppBackgroundBrush` | `#0E0D14` | Głęboki obsydian eliminujący efekt halacji na ekranie. |
| **Tło paneli i kart** | `PanelBackgroundBrush` | `#161421` | Wydzielenie sekcji `README.md`, metryk i przycisków. |
| **Obramowania** | `SubtleBorderBrush` | `#2A253D` | Subtelne krawędzie kart i separatorów. |
| **Główny akcent** | `AccentBrush` | `#7D3499` | Główne przyciski akcji, aktywne przełączniki i wyróżnienia. |
| **Akcent danych** | `AccentDataBrush` | `#2DD4BF` | Wartości metryk sprzętowych ($f_{\max}$, LUT, powierzchnia) i stoper. |
| **Status: Sukces** | `PassedSignal` | `#34D399` | Zaliczone testy symulacji, aktywna sesja stopera. |
| **Status: Ostrzeżenie** | `WarningSignal` | `#FBBF24` | Ostrzeżenia kompilatora/syntezy, wstrzymany stoper. |
| **Status: Błąd** | `ErrorSignal` | `#F87171` | Błędy składni HDL lub naruszenia czasowe. |

---

## 4. Struktura solucji

```text
RQGen/
├── RQGen.Core/
│   ├── Models/          # Definicje projektu HDL, konfiguracji JSON i metryk EDA
│   ├── Isa/             # Baza instrukcji RISC-V oraz dekoder/enkoder słów rozkazów
│   ├── Generators/      # Emitery kodu Verilog / SystemVerilog oraz VHDL (FSM, CSR, Top)
│   ├── Session/         # ProjectSession oraz ProjectTimerService
│   └── Toolchain/       # Wieloplatformowe adaptery (GHDL, iverilog, Verilator, Yosys, nextpnr, OpenLane)
│
└── RQGen.UI/
    ├── Services/        # Kontrakt IWindowService i implementacja WindowService
    ├── Controls/        # Własne kontrolki (np. trójkąt PPA, wizualizator pól bitowych ISA)
    ├── ViewModels/      # ProjectHubViewModel oraz ViewModele okien satelitarnych
    ├── Views/           # MainWindow (Project Hub) oraz okna narzędziowe (.axaml)
    └── styles/          # Globalne style kontrolek (default.axaml)
```

---

## 5. Plan rozwoju (Roadmap)

- [x] Definicja architektury wielookienkowej i podział warstw `Core` / `UI`
- [x] System designu i paleta kolorów w `App.axaml` oraz `styles/default.axaml`
- [ ] Implementacja generycznego serwisu okien `IWindowService` / `WindowService`
- [ ] Budowa głównego okna `ProjectHubWindow` z renderowaniem `README.md` (`Markdown.Avalonia`)
- [ ] Implementacja `ProjectSession` (serializacja `rqgen.project.json`) oraz `ProjectTimerService`
- [ ] Moduł **RISC-V ISA Explorer** (dekoder pól bitowych + przegląd rozszerzeń)
- [ ] Warstwa abstrakcji języka HDL (`Verilog` / `VHDL`) i generatory podstawowych bloków
- [ ] Wieloplatformowy `IProcessRunner` i integracja potoku `GHDL` / `iverilog` $\rightarrow$ `Yosys`
- [ ] **[v2]** Interaktywny trójkąt optymalizacji PPA (*Power – Performance – Area*)