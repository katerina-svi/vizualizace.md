# 📊 KOMPLETNÍ VIZUALIZACE PROCESU
## Automatizovaný finanční plán - všechny pohledy

---

## 🌍 POHLED 1: CELKOVÝ SYSTÉM (Big Picture)

```mermaid
graph TB
    subgraph "🎯 TY (Finanční poradce)"
        A[1. Stáhneš vzorovou tabulku]
        B[2. Nahraješ na Google Drive]
        C[3. Nastavíš Apps Script]
        D[4. Nakonfiguruješ triggery]
        E[5. Upravíš pro klienta]
    end
    
    subgraph "🤖 AUTOMATIZACE"
        F[⏰ Denně 8-9h:<br/>Kontrola deadlinů]
        G[📧 Email notifikace<br/>7 dní před termínem]
        H[📊 1. den měsíce 9-10h:<br/>Měsíční report]
    end
    
    subgraph "👥 KLIENT"
        I[📧 Dostává notifikace]
        J[📊 Dostává měsíční reporty]
        K[👀 Má přístup k tabulce]
    end
    
    subgraph "📋 TABULKA (živá data)"
        L[Dashboard - přehled]
        M[Úkoly - task management]
        N[Finanční data]
        O[Přehled majetku]
    end
    
    A --> B --> C --> D --> E
    E --> L & M & N & O
    
    M --> F
    F --> G
    L & M & N & O --> H
    
    G --> I
    H --> J
    E --> K
    
    style A fill:#e1f5ff
    style B fill:#e1f5ff
    style C fill:#e1f5ff
    style D fill:#e1f5ff
    style E fill:#e1f5ff
    style F fill:#fff3cd
    style G fill:#fff3cd
    style H fill:#fff3cd
    style I fill:#d4edda
    style J fill:#d4edda
    style K fill:#d4edda
    style L fill:#f8d7da
    style M fill:#f8d7da
    style N fill:#f8d7da
    style O fill:#f8d7da
```

---

## 🚀 POHLED 2: INSTALACE A NASTAVENÍ (Step-by-step)

```mermaid
graph TD
    START[📥 START: Máš 3 soubory]
    
    subgraph "KROK 1: Google Drive"
        A1[Otevři Google Drive]
        A2[Klikni: Nový → Nahrát soubor]
        A3[Vyber: Financni_plan_vzor.xlsx]
        A4[Otevři nahraný soubor]
        A5[Soubor → Uložit jako Google Sheets]
        A6[✅ Máš .gsheet tabulku]
    end
    
    subgraph "KROK 2: Apps Script"
        B1[V tabulce: Rozšíření → Apps Script]
        B2[Smaž výchozí kód]
        B3[Otevři: GoogleAppsScript_Financni_plan.js]
        B4[Zkopíruj CELÝ obsah]
        B5[Vlož do Apps Script editoru]
        B6{Změnil jsi<br/>email adresy<br/>v CONFIG?}
        B7[⚠️ ZMĚŇ TEĎ!<br/>CLIENT_EMAIL<br/>ADVISOR_EMAIL]
        B8[💾 Uložit - Ctrl+S]
        B9[✅ Script je připravený]
    end
    
    subgraph "KROK 3: Triggery"
        C1[Klikni na ikonu ⏰ budíku vlevo]
        C2[+ Add Trigger]
        
        C3[TRIGGER 1:<br/>Function: checkDeadlinesAndNotify<br/>Time: Day timer, 8am-9am]
        C4[Save]
        
        C5[+ Add Trigger znovu]
        C6[TRIGGER 2:<br/>Function: sendMonthlyReport<br/>Time: Month timer, day 1, 9am-10am]
        C7[Save]
        
        C8[✅ Triggery aktivní]
    end
    
    subgraph "KROK 4: Autorizace"
        D1{Vyskočilo:<br/>Review Permissions?}
        D2[Klikni: Review Permissions]
        D3[Vyber svůj Google účet]
        D4[Klikni: Advanced]
        D5[Go to projekt unsafe]
        D6[Allow - Povolit vše]
        D7[✅ Oprávnění udělena]
    end
    
    subgraph "KROK 5: Test"
        E1[Vyber funkci: testNotifications]
        E2[Klikni: ▶️ Run]
        E3{Email<br/>dorazil?}
        E4[🔴 PROBLÉM:<br/>Zkontroluj spam<br/>Zkontroluj CONFIG]
        E5[✅ Notifikace fungují]
        
        E6[Vyber funkci: testMonthlyReport]
        E7[Klikni: ▶️ Run]
        E8{Email<br/>dorazil?}
        E9[🔴 PROBLÉM:<br/>Zkontroluj Execution log]
        E10[✅ Report funguje]
    end
    
    DONE[🎉 HOTOVO!<br/>Systém je funkční]
    
    START --> A1
    A1 --> A2 --> A3 --> A4 --> A5 --> A6
    A6 --> B1
    B1 --> B2 --> B3 --> B4 --> B5 --> B6
    B6 -->|NE| B7 --> B8
    B6 -->|ANO| B8
    B8 --> B9
    B9 --> C1
    C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7 --> C8
    C8 --> D1
    D1 -->|ANO| D2
    D1 -->|NE| D7
    D2 --> D3 --> D4 --> D5 --> D6 --> D7
    D7 --> E1
    E1 --> E2 --> E3
    E3 -->|NE| E4 --> E1
    E3 -->|ANO| E5
    E5 --> E6 --> E7 --> E8
    E8 -->|NE| E9 --> E6
    E8 -->|ANO| E10
    E10 --> DONE
    
    style START fill:#4285f4,color:#fff
    style DONE fill:#0f9d58,color:#fff
    style B6 fill:#fbbc04
    style B7 fill:#ea4335,color:#fff
    style D1 fill:#fbbc04
    style E3 fill:#fbbc04
    style E4 fill:#ea4335,color:#fff
    style E8 fill:#fbbc04
    style E9 fill:#ea4335,color:#fff
```

---

## 📋 POHLED 3: ARCHITEKTURA TABULKY (Propojení dat)

```mermaid
graph LR
    subgraph "📊 DASHBOARD - Hlavní přehled"
        D1[Finanční zdraví]
        D2[Úkoly - přehled]
        D3[Kritické termíny]
    end
    
    subgraph "✅ ÚKOLY - Task management"
        U1[Sloupec A-N:<br/>14 sloupců]
        U2[Vzorce:<br/>G=F-TODAY<br/>N=IF urgentnost]
        U3[Dropdowny:<br/>Kategorie, Priorita<br/>Status, Odpovědná osoba]
        U4[Podmíněné formátování:<br/>Barevné řádky]
    end
    
    subgraph "💰 FINANČNÍ DATA"
        F1[Měsíční cash flow:<br/>B10-B14]
        F2[Cíle:<br/>Řádky 19-22]
        F3[Produkty:<br/>Řádky 27-31]
        F4[Dluhy:<br/>Řádky 37-38, G50-G51]
    end
    
    subgraph "🏦 PŘEHLED MAJETKU"
        M1[Jednotlivé položky:<br/>C5-C11]
        M2[Finanční rezerva:<br/>C5]
        M3[CELKEM:<br/>C13=SUM]
    end
    
    U1 --> U2 --> U3 --> U4
    
    U1 -.Čte data.-> D2
    U1 -.Čte data.-> D3
    
    F1 -.Čte.-> D1
    F4 -.Čte.-> D1
    M3 -.Čte.-> D1
    M2 -.Čte.-> D1
    
    F1 --> F2 --> F3 --> F4
    M1 --> M2 --> M3
    
    D1 -.Vzorce:<br/>=B6-B7<br/>=B11-B12-B13.-> F1
    D1 -.Vzorec:<br/>=SUM C5:C20.-> M3
    D1 -.Vzorec:<br/>=SUM G50:G55.-> F4
    
    D2 -.COUNTIFS:<br/>status, deadline.-> U1
    D3 -.QUERY:<br/>filtr deadline.-> U1
    
    style D1 fill:#4285f4,color:#fff
    style D2 fill:#4285f4,color:#fff
    style D3 fill:#4285f4,color:#fff
    style U1 fill:#0f9d58,color:#fff
    style F1 fill:#f4b400
    style M3 fill:#db4437,color:#fff
```

---

## ⏰ POHLED 4: AUTOMATICKÉ PROCESY - Denní notifikace

```mermaid
sequenceDiagram
    participant T as ⏰ Trigger<br/>(8-9h denně)
    participant S as 🤖 Apps Script
    participant Sheet as 📊 List Úkoly
    participant Email as 📧 Email systém
    participant K as 👤 Klient
    participant P as 👔 Poradce
    
    Note over T: Každý den<br/>v 8-9 hodin
    
    T->>S: Spustí funkci<br/>checkDeadlinesAndNotify()
    
    S->>Sheet: Načti všechny řádky<br/>(kromě hlavičky)
    Sheet-->>S: Data všech úkolů
    
    Note over S: Pro každý řádek:<br/>Kontrola podmínek
    
    rect rgb(255, 243, 205)
        Note over S: PODMÍNKY PRO EMAIL:
        Note over S: 1. Status ≠ "Hotovo" ≠ "Zrušeno"
        Note over S: 2. Dní do deadline ≤ 7
        Note over S: 3. Dní do deadline ≥ 0
        Note over S: 4. Email poslán = FALSE
    end
    
    alt Podmínky splněny
        S->>S: Generuj HTML email<br/>(urgentnost, barvy, detaily)
        
        alt Odpovědná osoba = "Klient" nebo "Společně"
            S->>Email: Pošli email klientovi
            Email->>K: 📧 Notifikace:<br/>🔴/🟠 Urgentní úkol
            K-->>Email: ✅ Doručeno
        end
        
        S->>Email: Pošli email poradci<br/>(vždy kopie)
        Email->>P: 📧 [KOPIE] Notifikace
        P-->>Email: ✅ Doručeno
        
        S->>Sheet: Zaškrtni checkbox<br/>"Email poslán" (sloupec M)
        Sheet-->>S: ✅ Aktualizováno
        
        Note over S: ✅ Email poslán<br/>a zaznamenán
    else Podmínky nesplněny
        Note over S: ⏭️ Přeskoč tento úkol
    end
    
    Note over T,P: Proces se opakuje<br/>pro další úkoly
    
    S-->>T: ✅ Dokončeno<br/>Posláno X notifikací
    
    Note over T: Další spuštění:<br/>Zítra 8-9h
```

---

## 📊 POHLED 5: AUTOMATICKÉ PROCESY - Měsíční report

```mermaid
sequenceDiagram
    participant T as 📅 Trigger<br/>(1. den měsíce)
    participant S as 🤖 Apps Script
    participant SU as 📋 List Úkoly
    participant SF as 💰 List Finanční data
    participant SM as 🏦 List Přehled majetku
    participant Email as 📧 Email systém
    participant K as 👤 Klient
    participant P as 👔 Poradce
    
    Note over T: 1. den měsíce<br/>v 9-10 hodin
    
    T->>S: Spustí funkci<br/>sendMonthlyReport()
    
    rect rgb(232, 245, 233)
        Note over S,SM: FÁZE 1: Sběr dat
        
        S->>SU: Načti všechny úkoly
        SU-->>S: Data úkolů
        
        S->>S: Vypočti statistiky:<br/>• Celkem / Aktivní / Dokončené<br/>• Urgentní / Po deadlinu<br/>• Dokončené tento měsíc<br/>• Nadcházející deadliny
        
        S->>SF: Načti finanční data<br/>(B10-B13, G37-G38)
        SF-->>S: Cash flow, dluhy
        
        S->>SM: Načti majetek<br/>(C5, C13)
        SM-->>S: Rezerva, celkem majetek
        
        S->>S: Vypočti:<br/>• Čistá hodnota<br/>• Status rezervy<br/>• Cash flow status
    end
    
    rect rgb(255, 243, 205)
        Note over S: FÁZE 2: Generování reportu
        
        S->>S: Vytvoř HTML verzi:<br/>• Hlavička s měsícem<br/>• Tabulky fin. zdraví<br/>• Statistiky s progress bar<br/>• Seznam úkolů<br/>• Barevné zvýraznění
        
        S->>S: Vytvoř plain text verzi:<br/>(fallback pro emailové klienty<br/>bez HTML podpory)
    end
    
    rect rgb(255, 235, 238)
        Note over S,P: FÁZE 3: Odeslání
        
        S->>Email: Předmět:<br/>"📊 Měsíční report - [měsíc]"
        
        S->>Email: Pošli klientovi
        Email->>K: 📊 Komplexní report:<br/>💰 Finanční zdraví<br/>📋 Úkoly<br/>📅 Nadcházející termíny
        K-->>Email: ✅ Doručeno
        
        S->>Email: Pošli poradci (kopie)
        Email->>P: 📊 [KOPIE] Report
        P-->>Email: ✅ Doručeno
    end
    
    S-->>T: ✅ Report odeslán
    
    Note over T: Další spuštění:<br/>1. den příštího měsíce
```

---

## 👤 POHLED 6: UŽIVATELSKÝ WORKFLOW (Jak s tím pracuješ)

```mermaid
graph TD
    START[🎯 Začínáš pracovat<br/>s klientem]
    
    subgraph "📝 PŘÍPRAVA"
        A1[Udělej kopii tabulky<br/>na Google Drive]
        A2[Přejmenuj:<br/>FP_JmenoKlienta_2025]
        A3[Sdílej s klientem<br/>právo View/Edit]
    end
    
    subgraph "📊 AKTUALIZACE DAT"
        B1[List: Finanční data]
        B2[Změň: Jméno klienta řádek 4]
        B3[Vyplň: Příjmy B10]
        B4[Vyplň: Výdaje B11-B12]
        B5[Vyplň: Cíle řádky 19-22]
        B6[Vyplň: Produkty 27-31]
        B7[Vyplň: Dluhy 37-38]
        
        B8[List: Přehled majetku]
        B9[Aktualizuj hodnoty C5-C11]
        B10[Součet C13 se<br/>přepočítá SÁM]
    end
    
    subgraph "✅ PRÁCE S ÚKOLY"
        C1[List: Úkoly]
        
        C2{Co chceš<br/>udělat?}
        
        C3[PŘIDAT úkol:<br/>Nový řádek]
        C4[Vyplň:<br/>ID, Název, Kategorie dropdown<br/>Priorita dropdown, Status<br/>Deadline, Odpovědná osoba<br/>Kontakt, Datum vytvoření]
        C5[Sloupce G a N<br/>se vyplní AUTOMATICKY!]
        
        C6[ZMĚNIT status:<br/>Klikni na sloupec E]
        C7[Vyber nový status<br/>z dropdownu]
        C8{Status =<br/>Hotovo?}
        C9[Vyplň Datum<br/>dokončení K]
        
        C10[POSLAT EMAIL ZNOVU:<br/>Odškrtni checkbox M]
        C11[Při dalším triggeru<br/>se pošle znovu]
    end
    
    subgraph "📊 KONTROLA"
        D1[List: Dashboard]
        D2[Zkontroluj:<br/>Finanční zdraví]
        D3[Zkontroluj:<br/>Počty úkolů]
        D4[Zkontroluj:<br/>Kritické termíny]
        D5[Vše se aktualizuje<br/>AUTOMATICKY!]
    end
    
    subgraph "📧 AUTOMATIKA"
        E1[Každý den 8-9h:<br/>Script kontroluje deadliny]
        E2[7 dní před:<br/>Email klientovi + tobě]
        E3[1. den měsíce:<br/>Měsíční report]
    end
    
    DONE[🎉 MÁTE SYSTÉM!<br/>Dashboard živý<br/>Emaily automatické]
    
    START --> A1 --> A2 --> A3
    A3 --> B1
    B1 --> B2 --> B3 --> B4 --> B5 --> B6 --> B7
    B7 --> B8 --> B9 --> B10
    B10 --> C1 --> C2
    
    C2 -->|Přidat| C3 --> C4 --> C5
    C2 -->|Změnit| C6 --> C7 --> C8
    C8 -->|ANO| C9
    C8 -->|NE| D1
    C9 --> D1
    C2 -->|Email znovu| C10 --> C11
    
    C5 --> D1
    C11 --> D1
    
    D1 --> D2 --> D3 --> D4 --> D5
    D5 --> E1 --> E2 --> E3
    E3 --> DONE
    
    style START fill:#4285f4,color:#fff
    style DONE fill:#0f9d58,color:#fff
    style C2 fill:#fbbc04
    style C8 fill:#fbbc04
    style D5 fill:#ea4335,color:#fff
    style E1 fill:#9c27b0,color:#fff
    style E2 fill:#9c27b0,color:#fff
    style E3 fill:#9c27b0,color:#fff
```

---

## 🔄 POHLED 7: ŽIVOTNÍ CYKLUS ÚKOLU (Od vzniku po dokončení)

```mermaid
stateDiagram-v2
    [*] --> Nový: Vytvoření úkolu
    
    Nový --> VŘešení: Začal jsi pracovat
    VŘešení --> ČekáNaKlienta: Potřebuješ info od klienta
    VŘešení --> ČekáNaTřetíStranu: Čekáš na banku/pojišťovnu
    ČekáNaKlienta --> VŘešení: Klient dodal info
    ČekáNaTřetíStranu --> VŘešení: Třetí strana odpověděla
    
    VŘešení --> Hotovo: Úkol dokončen ✅
    Nový --> Zrušeno: Již není aktuální ❌
    VŘešení --> Zrušeno: Zrušil jsi úkol ❌
    
    Hotovo --> [*]
    Zrušeno --> [*]
    
    note right of Nový
        📧 Email: NE
        Zobrazí se v Dashboard
        Spočítá se do "Aktivní"
    end note
    
    note right of VŘešení
        📧 Email: Pokud deadline ≤ 7 dní
        Zobrazí se jako "V řešení"
        Alert podle zbývajících dní:
        • 🟢 >30 dní
        • 🟡 8-30 dní
        • 🟠 1-7 dní
        • 🔴 Po deadlinu
    end note
    
    note right of ČekáNaKlienta
        📧 Email: Pokud deadline ≤ 7 dní
        Email se pošle klientovi
    end note
    
    note right of Hotovo
        ✅ Nezobrazí se v aktivních
        ✅ Spočítá se do "Dokončeno"
        ✅ Zobrazí se v měsíčním reportu
        ✅ Už se neposílají emaily
        Vyplní se datum dokončení
    end note
    
    note right of Zrušeno
        ❌ Nezobrazí se v aktivních
        ❌ Nezapočítá se do statistik
        ❌ Už se neposílají emaily
    end note
```

---

## 📧 POHLED 8: STRUKTURA EMAILU - Notifikace

```mermaid
graph TD
    subgraph "📧 EMAIL NOTIFIKACE"
        E1[HLAVIČKA - Barevná]
        E1A[🔴 URGENTNÍ ≤3 dny - červená]
        E1B[🟠 DŮLEŽITÉ 4-7 dní - oranžová]
        E1C[🔵 PŘIPOMÍNKA >7 dní - modrá]
        
        E2[OBSAH - Detaily úkolu]
        E2A[Název úkolu - tučně, barevně]
        E2B[Tabulka s daty:<br/>• Kategorie<br/>• Deadline tučně<br/>• Zbývá: X dní<br/>• Odpovědná osoba<br/>• Kontakt pokud vyplněn]
        
        E3[TEXT]
        E3A[Prosíme o dokončení...]
        E3B[V případě dotazů...]
        
        E4[FOOTER - Šedý]
        E4A[Tento email byl generován<br/>automaticky...]
        E4B[Pro zobrazení otevřete<br/>Google Sheets...]
    end
    
    E1 --> E1A & E1B & E1C
    E1A & E1B & E1C --> E2
    E2 --> E2A --> E2B --> E3
    E3 --> E3A --> E3B --> E4
    E4 --> E4A --> E4B
    
    style E1 fill:#4285f4,color:#fff
    style E1A fill:#ea4335,color:#fff
    style E1B fill:#fbbc04
    style E1C fill:#4285f4,color:#fff
    style E2A fill:#f4b400
    style E4 fill:#e8eaed
```

---

## 📊 POHLED 9: STRUKTURA EMAILU - Měsíční report

```mermaid
graph TD
    subgraph "📊 MĚSÍČNÍ REPORT EMAIL"
        R1[HLAVIČKA - Modrá]
        R1A[📊 Měsíční report]
        R1B[listopad 2025]
        
        R2[SEKCE 1: Finanční zdraví 💰]
        R2A[Tabulka:<br/>Majetek / Dluhy / Čistá hodnota]
        R2B[Tabulka:<br/>Příjmy / Výdaje / Volné prostředky]
        R2C[Tabulka:<br/>Finanční rezerva / Status]
        R2D[Barevné označení:<br/>🟢 OK / 🔴 Nedostatečné]
        
        R3[SEKCE 2: Úkoly - statistiky 📋]
        R3A[3 barevné boxy:<br/>Dokončeno zelený<br/>V řešení oranžový<br/>Urgentní červený]
        R3B[Progress bar:<br/>Míra dokončení X%]
        R3C[⚠️ Upozornění pokud po deadlinu]
        
        R4[SEKCE 3: Nadcházející 30 dní 📅]
        R4A[Seznam úkolů s deadliny:<br/>• Název<br/>• Datum<br/>• Zbývá dní<br/>• Odpovědná osoba]
        
        R5[SEKCE 4: Dokončeno tento měsíc ✅]
        R5A[Seznam dokončených:<br/>• Název<br/>• Kategorie]
        
        R6[FOOTER - Šedý]
        R6A[Tento report byl generován...]
    end
    
    R1 --> R1A --> R1B
    R1B --> R2
    R2 --> R2A --> R2B --> R2C --> R2D
    R2D --> R3
    R3 --> R3A --> R3B --> R3C
    R3C --> R4 --> R4A
    R4A --> R5 --> R5A
    R5A --> R6 --> R6A
    
    style R1 fill:#4285f4,color:#fff
    style R2 fill:#d4edda
    style R3 fill:#fff3cd
    style R4 fill:#cce5ff
    style R5 fill:#d4edda
    style R6 fill:#e8eaed
```

---

## 🎯 POHLED 10: ROZHODOVACÍ STROM - Kdy se email pošle?

```mermaid
graph TD
    START[🤖 Script kontroluje úkol]
    
    Q1{Status =<br/>Hotovo nebo<br/>Zrušeno?}
    Q2{Deadline<br/>vyplněn?}
    Q3{Dní do deadline<br/>je číslo?}
    Q4{Dní ≤ 7?}
    Q5{Dní ≥ 0?}
    Q6{Email poslán<br/>checkbox = TRUE?}
    
    SEND[✅ POŠLI EMAIL]
    
    SEND1[Generuj HTML a text]
    SEND2{Odpovědná<br/>osoba?}
    SEND3[Pošli KLIENTOVI]
    SEND4[Pošli PORADCI vždy]
    SEND5[Zaškrtni checkbox<br/>Email poslán]
    
    SKIP[⏭️ PŘESKOČ<br/>nepošle se email]
    
    START --> Q1
    Q1 -->|ANO| SKIP
    Q1 -->|NE| Q2
    Q2 -->|NE| SKIP
    Q2 -->|ANO| Q3
    Q3 -->|NE| SKIP
    Q3 -->|ANO| Q4
    Q4 -->|NE| SKIP
    Q4 -->|ANO| Q5
    Q5 -->|NE| SKIP
    Q5 -->|ANO| Q6
    Q6 -->|ANO| SKIP
    Q6 -->|NE| SEND
    
    SEND --> SEND1 --> SEND2
    SEND2 -->|Klient nebo<br/>Společně| SEND3
    SEND2 --> SEND4
    SEND3 --> SEND4
    SEND4 --> SEND5
    
    style START fill:#4285f4,color:#fff
    style SEND fill:#0f9d58,color:#fff
    style SKIP fill:#9e9e9e,color:#fff
    style Q1 fill:#fbbc04
    style Q2 fill:#fbbc04
    style Q3 fill:#fbbc04
    style Q4 fill:#fbbc04
    style Q5 fill:#fbbc04
    style Q6 fill:#fbbc04
    style SEND2 fill:#fbbc04
    style SEND5 fill:#0f9d58,color:#fff
```

---

## 🔧 POHLED 11: CO SE DĚJE V POZADÍ (Technical flow)

```mermaid
graph TB
    subgraph "⏰ GOOGLE TRIGGERY"
        T1[Denní trigger 8-9h]
        T2[Měsíční trigger 1. den]
    end
    
    subgraph "🤖 APPS SCRIPT ENGINE"
        S1[checkDeadlinesAndNotify]
        S2[sendMonthlyReport]
        S3[calculateMonthlyStats]
        S4[getFinanceData]
        S5[generateHTML]
        S6[sendEmail via MailApp]
    end
    
    subgraph "📊 GOOGLE SHEETS API"
        G1[getSheetByName]
        G2[getDataRange]
        G3[getValues]
        G4[setValue]
        G5[getRange]
    end
    
    subgraph "📧 GMAIL API"
        M1[MailApp.sendEmail]
        M2[HTML rendering]
        M3[Doručení]
    end
    
    subgraph "📋 DATA V TABULCE"
        D1[List Úkoly]
        D2[List Finanční data]
        D3[List Přehled majetku]
        D4[List Dashboard]
    end
    
    T1 --> S1
    T2 --> S2
    
    S1 --> G1 --> G2 --> G3
    G3 --> D1
    D1 --> S1
    S1 --> S5 --> S6
    
    S2 --> S3 --> G1
    S2 --> S4 --> G5
    G5 --> D2 & D3
    D2 & D3 --> S4
    S4 --> S2
    S2 --> S5
    S6 --> M1 --> M2 --> M3
    
    S1 --> G4 --> D1
    
    D1 & D2 & D3 -.Vzorce.-> D4
    
    style T1 fill:#fbbc04
    style T2 fill:#fbbc04
    style S1 fill:#4285f4,color:#fff
    style S2 fill:#4285f4,color:#fff
    style M3 fill:#0f9d58,color:#fff
```

---

## ⚡ POHLED 12: RYCHLÝ PŘEHLED - Co funguje automaticky?

```mermaid
mindmap
  root((🤖 AUTOMATIZACE))
    DENNĚ 8-9h
      Kontrola všech úkolů
      Filtr deadline ≤ 7 dní
      Email klientovi
      Email poradci
      Zaškrtnutí checkbox
    1. DEN MĚSÍCE
      Sběr dat z listů
      Výpočet statistik
      Generování reportu
      Email klientovi
      Email poradci
    VZORCE V TABULCE
      Dní do deadline
      Alert status
      Celková bilance
      Volné prostředky
      Status rezervy
      Počty úkolů
    PODMÍNĚNÉ FORMÁTOVÁNÍ
      Barevné řádky podle statusu
      Zvýraznění podle deadline
      Zelená = Hotovo
      Červená = Po deadlinu
```

---

## 🎨 POHLED 13: BAREVNÉ KÓDOVÁNÍ (Design system)

```mermaid
graph LR
    subgraph "🎨 BARVY V SYSTÉMU"
        C1[🔴 ČERVENÁ<br/>ea4335]
        C1A[Urgentní ≤3 dny]
        C1B[Po deadlinu]
        C1C[Nedostatečná rezerva]
        C1D[Negativní cash flow]
        
        C2[🟠 ORANŽOVÁ<br/>fbbc04]
        C2A[Důležité 4-7 dní]
        C2B[V řešení]
        
        C3[🟡 ŽLUTÁ<br/>f4b400]
        C3A[Brzy 8-30 dní]
        
        C4[🟢 ZELENÁ<br/>0f9d58]
        C4A[OK >30 dní]
        C4B[Hotovo]
        C4C[Rezerva OK]
        C4D[Pozitivní cash flow]
        
        C5[🔵 MODRÁ<br/>4285f4]
        C5A[Hlavičky tabulek]
        C5B[Nové úkoly]
        C5C[Info]
        
        C6[⚫ ŠEDÁ<br/>9e9e9e]
        C6A[Zrušeno]
        C6B[Footer]
    end
    
    C1 --> C1A & C1B & C1C & C1D
    C2 --> C2A & C2B
    C3 --> C3A
    C4 --> C4A & C4B & C4C & C4D
    C5 --> C5A & C5B & C5C
    C6 --> C6A & C6B
    
    style C1 fill:#ea4335,color:#fff
    style C1A fill:#ea4335,color:#fff
    style C1B fill:#ea4335,color:#fff
    style C1C fill:#ea4335,color:#fff
    style C1D fill:#ea4335,color:#fff
    
    style C2 fill:#fbbc04
    style C2A fill:#fbbc04
    style C2B fill:#fbbc04
    
    style C3 fill:#f4b400
    style C3A fill:#f4b400
    
    style C4 fill:#0f9d58,color:#fff
    style C4A fill:#0f9d58,color:#fff
    style C4B fill:#0f9d58,color:#fff
    style C4C fill:#0f9d58,color:#fff
    style C4D fill:#0f9d58,color:#fff
    
    style C5 fill:#4285f4,color:#fff
    style C5A fill:#4285f4,color:#fff
    style C5B fill:#4285f4,color:#fff
    style C5C fill:#4285f4,color:#fff
    
    style C6 fill:#9e9e9e,color:#fff
    style C6A fill:#9e9e9e,color:#fff
    style C6B fill:#9e9e9e,color:#fff
```

---

## 📝 TEXTOVÝ POPIS CELÉHO PROCESU

### 🎯 FÁZE 1: PŘÍPRAVA (Jednorázově)

**Co děláš:**
1. **Stáhneš** 3 soubory:
   - `Financni_plan_vzor_s_automatizaci.xlsx` (tabulka)
   - `GoogleAppsScript_Financni_plan.js` (kód)
   - `NAVOD_Instalace_a_nastaveni.md` (návod)

2. **Nahraješ** tabulku na Google Drive:
   - Nový → Nahrát soubor
   - Otevřeš → Soubor → Uložit jako Google Sheets
   - Teď máš .gsheet formát (živá tabulka)

3. **Nastavíš** Apps Script:
   - V tabulce: Rozšíření → Apps Script
   - Smažeš výchozí kód
   - Zkopíruješ celý obsah .js souboru
   - **KRITICKÉ:** Změníš email adresy v CONFIG na začátku
   - Uložíš (Ctrl+S)

4. **Vytvoříš** 2 triggery (automatické časovače):
   - Ikona ⏰ budíku vlevo → + Add Trigger
   
   **Trigger 1 - Denní kontrola:**
   - Function: `checkDeadlinesAndNotify`
   - Event: Time-driven → Day timer → 8am-9am
   
   **Trigger 2 - Měsíční report:**
   - Function: `sendMonthlyReport`
   - Event: Time-driven → Month timer → Day 1 → 9am-10am

5. **Autorizuješ** script:
   - Review Permissions → Vyber účet → Advanced → Allow
   - Povolíš přístup k Sheets a odesílání emailů

6. **Otestuješ**:
   - Spustíš `testNotifications` → zkontroluj email
   - Spustíš `testMonthlyReport` → zkontroluj email
   - Pokud dorazily, FUNGUJE TO! 🎉

**Časová náročnost:** 15-20 minut  
**Četnost:** Jednou, pak jen kopíruješ pro další klienty

---

### 🔄 FÁZE 2: PŘIZPŮSOBENÍ PRO KLIENTA (Při každém novém klientovi)

**Co děláš:**
1. **Vytvoříš kopii** tabulky:
   - File → Make a copy
   - Přejmenuješ: `FP_NovakJan_2025`
   - Sdílíš s klientem (View nebo Edit)

2. **Aktualizuješ základní data:**

   **List "Finanční data":**
   - Řádek 4: Jméno klienta
   - Řádek 5: Tvoje jméno
   - Řádek 10-13: Příjmy a výdaje (měsíční částky)
   - Řádky 19-22: Finanční cíle (rezerva, bydlení, důchod...)
   - Řádky 27-31: Produkty (pojištění, penzijní fondy...)
   - Řádky 37-38: Dluhy (hypotéka, úvěry)

   **List "Přehled majetku":**
   - Řádky 5-11: Aktualizuj hodnoty jednotlivých položek
   - Řádek 13: Součet se přepočítá AUTOMATICKY

3. **Přidáš úkoly pro klienta:**

   **List "Úkoly":**
   - Nový řádek na konci
   - Vyplníš:
     - **ID:** Další číslo v pořadí (9, 10, 11...)
     - **Název:** "Refinancování hypotéky" (akční, stručný)
     - **Kategorie:** Vyber z dropdownu (Hypotéka)
     - **Priorita:** Vyber z dropdownu (Vysoká)
     - **Status:** "Nové"
     - **Deadline:** Zadej datum (15.12.2025)
     - **Odpovědná osoba:** Vyber dropdown (Poradce)
     - **Hlavní kontakt:** "Ing. Novák, 777 123 456"
     - **Datum vytvoření:** Dnešní datum
     - **Poznámky:** "Konec fixace za 4 měsíce"
   
   - Sloupce **G (Dní do deadline)** a **N (Alert)** se vyplní **AUTOMATICKY!**

4. **Zkontroluj Dashboard:**
   - List "Dashboard" se automaticky aktualizuje
   - Vidíš finanční zdraví klienta
   - Vidíš přehled úkolů
   - Vidíš kritické termíny

**Časová náročnost:** 20-30 minut  
**Četnost:** Při každém novém klientovi

---

### ⏰ FÁZE 3: AUTOMATICKÝ BĚH (Každý den bez tvé účasti)

**Co se děje AUTOMATICKY:**

#### **Každý den v 8-9 hodin ráno:**

1. **Trigger se spustí** (Google časovač)

2. **Script se probudí:**
   - Otevře list "Úkoly"
   - Načte všechny řádky (kromě hlavičky)

3. **Pro každý úkol zkontroluje 6 podmínek:**
   - ❌ Status ≠ "Hotovo"?
   - ❌ Status ≠ "Zrušeno"?
   - ✅ Deadline vyplněn?
   - ✅ Dní do deadline je číslo?
   - ✅ Dní do deadline ≤ 7?
   - ✅ Dní do deadline ≥ 0?
   - ❌ Email poslán = FALSE?

4. **Pokud VŠECHNY podmínky splněny:**
   
   a) **Určí urgentnost:**
      - 🔴 ≤3 dní → URGENTNÍ (červená)
      - 🟠 4-7 dní → DŮLEŽITÉ (oranžová)
   
   b) **Vygeneruje krásný HTML email:**
      - Barevná hlavička podle urgentnosti
      - Tabulka s detaily úkolu
      - Všechny relevantní údaje
   
   c) **Rozhodne komu poslat:**
      - Pokud odpovědná osoba = "Klient" NEBO "Společně"
        → Pošle klientovi
      - VŽDY pošle poradci (jako kopii)
   
   d) **Odešle emaily přes Gmail API**
   
   e) **Zaškrtne checkbox "Email poslán"** v tabulce
      - Příště už nepošle znovu (pokud ho neodškrtneš)

5. **Zalogguje výsledek:**
   - "✓ Email poslán pro úkol: Refinancování hypotéky"
   - "Odesláno celkem: 3 notifikace"

6. **Uspí se** až do zítřka 8-9h

**Příklad:**
- Dnes je 8.12.2025
- Úkol "Refinancování hypotéky" má deadline 15.12.2025
- Zbývá 7 dní
- ✅ Pošle se email s 🟠 DŮLEŽITÉ
- V tabulce se zaškrtne checkbox
- Zítra už se nepošle (checkbox = TRUE)

---

#### **1. den měsíce v 9-10 hodin:**

1. **Trigger se spustí** (měsíční časovač)

2. **Script začne sbírat data:**
   
   **Z listu "Úkoly":**
   - Projde všechny řádky
   - Spočítá:
     - Celkem úkolů (bez zrušených)
     - Aktivní úkoly (status ≠ Hotovo/Zrušeno)
     - Dokončené úkoly (status = Hotovo)
     - V řešení (status = V řešení)
     - Urgentní (deadline ≤ 7 dní)
     - Po deadlinu (deadline < 0 a status ≠ Hotovo)
   
   - Vytvoří seznamy:
     - Dokončené TENTO měsíc (datum dokončení ≥ 1. den)
     - Nadcházející deadliny (deadline ≤ 30 dní)

   **Z listu "Finanční data":**
   - B10: Příjmy
   - B11: Výdaje provozní
   - B12: Výdaje finanční produkty
   - Vypočítá: Volné prostředky = B10 - B11 - B12
   - G37-G38: Dluhy

   **Z listu "Přehled majetku":**
   - C5: Finanční rezerva
   - C13: Celkem majetek

3. **Vypočítá metriky:**
   - Čistá hodnota = Majetek - Dluhy
   - Doporučená rezerva = (Výdaje) × 4
   - Status rezervy = OK / Nedostatečná
   - Cash flow status = Pozitivní / Negativní
   - Míra dokončení = (Dokončené / Celkem) × 100%

4. **Vygeneruje krásný HTML report:**
   
   **Struktura:**
   - 📊 Hlavička: "Měsíční report - listopad 2025"
   
   - 💰 **Finanční zdraví:**
     - 3 tabulky s finančními daty
     - Barevné zvýraznění (zelená OK, červená problém)
   
   - 📋 **Úkoly - statistiky:**
     - 3 barevné boxy (dokončeno, v řešení, urgentní)
     - Progress bar s % dokončení
     - ⚠️ Upozornění pokud jsou úkoly po deadlinu
   
   - 📅 **Nadcházející deadliny (30 dní):**
     - Seznam max 5 nejbližších úkolů
     - Každý s datem, zbývajícími dny, odpovědnou osobou
   
   - ✅ **Dokončeno tento měsíc:**
     - Seznam všech dokončených úkolů
     - S kategorií
   
   - Footer: "Tento report byl vygenerován automaticky..."

5. **Odešle emaily:**
   - Předmět: "📊 Měsíční report - Finanční plán - listopad 2025"
   - Pošle klientovi (CLIENT_EMAIL)
   - Pošle poradci jako kopii (ADVISOR_EMAIL)

6. **Zalogguje:**
   - "✓ Měsíční report úspěšně odeslán"

7. **Uspí se** až do 1. dne příštího měsíce

---

### 👤 FÁZE 4: BĚŽNÁ PRÁCE (Když pracuješ s klientem)

**Co děláš průběžně:**

#### **Přidávání nových úkolů:**
1. Otevřeš list "Úkoly"
2. Klikneš na první prázdný řádek
3. Vyplníš všechny potřebné údaje (viz Fáze 2)
4. Sloupce G a N se vyplní samy
5. Uložíš (Ctrl+S není potřeba, ukládá se automaticky)
6. **Hotovo!** → Při dalším spuštění triggeru se zkontroluje

#### **Změna statusu úkolu:**
1. Najdeš úkol v listu "Úkoly"
2. Klikneš na sloupec E (Status)
3. Z dropdownu vyber nový status:
   - "V řešení" - začal jsi na tom pracovat
   - "Čeká na klienta" - klient musí něco dodat
   - "Hotovo" - úkol dokončen ✅
   - "Zrušeno" - už není aktuální
4. Pokud dáš "Hotovo":
   - Vyplň **sloupec K** (Datum dokončení) = dnešní datum
5. **Hotovo!** → Úkol se přestane zobrazovat jako aktivní

#### **Resetování notifikace:**
- Pokud chceš poslat email znovu (např. změnil se deadline):
  1. Najdi úkol
  2. Odškrtni checkbox **sloupec M** (Email poslán)
  3. Při dalším spuštění triggeru se pošle znovu

#### **Kontrola Dashboardu:**
1. Otevřeš list "Dashboard"
2. Vidíš **živá data**:
   - Finanční zdraví aktualizováno podle dat v ostatních listech
   - Počty úkolů přepočítané v reálném čase
   - Kritické termíny filtrované automaticky
3. **Nic nemusíš měnit** - vše se aktualizuje samo!

#### **Aktualizace finančních dat:**
- Když se změní situace klienta:
  1. List "Finanční data" → aktualizuj částky
  2. List "Přehled majetku" → aktualizuj hodnoty
  3. Dashboard se přepočítá **OKAMŽITĚ**

---

### 📧 FÁZE 5: CO DOSTÁVÁ KLIENT (Automaticky)

#### **Denní notifikace (pokud má deadline ≤ 7 dní):**

**Dostane krásný email:**
```
Od: tvuj.email@example.com
Předmět: 🟠 Připomínka: Refinancování hypotéky (deadline 15.12.2025)

[Oranžová hlavička]
🟠 DŮLEŽITÉ
Připomínka úkolu z finančního plánu

Dobrý den,

tímto Vás upozorňujeme na nadcházející deadline úkolu:

┌─────────────────────────────────────────┐
│ Refinancování hypotéky - srovnání nabídek │
│                                           │
│ Kategorie:         Hypotéka              │
│ Deadline:          15.12.2025            │
│ Zbývá:             5 dní                 │
│ Odpovědná osoba:   Poradce               │
│ Kontakt:           Ing. Novák, 777 123 456│
└─────────────────────────────────────────┘

Prosíme o dokončení úkolu do stanoveného termínu.
```

#### **Měsíční report (1. den měsíce):**

**Dostane komplexní přehled:**
```
Od: tvuj.email@example.com
Předmět: 📊 Měsíční report - Finanční plán - prosinec 2025

[Modrá hlavička]
📊 MĚSÍČNÍ REPORT
prosinec 2025

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💰 FINANČNÍ ZDRAVÍ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Celkový majetek:       7 945 000 Kč
Celkové dluhy:        2 650 000 Kč
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Čistá hodnota:        5 295 000 Kč 🟢
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Měsíční příjmy:         85 000 Kč
Měsíční výdaje:         70 000 Kč
Volné prostředky:       15 000 Kč 🟢

Finanční rezerva:      120 000 Kč / 280 000 Kč
Status:                🔴 Nedostatečná

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 ÚKOLY - STATISTIKY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

┌─────────┬─────────┬──────────┐
│    8    │    3    │    2     │
│ Dokončeno│ V řešení│ Urgentní │
└─────────┴─────────┴──────────┘

Míra dokončení: 73% ████████░░

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📅 NADCHÁZEJÍCÍ DEADLINY (30 DNÍ)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

• Refinancování hypotéky - 15.12.2025 (5 dní) - Poradce
• Vyplnit dotazník ŽP - 20.12.2025 (10 dní) - Klient
• Navýšit DPS - 31.12.2025 (21 dní) - Společně

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ DOKONČENO TENTO MĚSÍC
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

• Ukončení stavebního spoření (Investice)
• Kontrola pojistných smluv (Pojištění)
```

---

### 🔄 ŽIVOTNÍ CYKLUS JEDNOHO ÚKOLU (Příklad)

**Den 1 (1.12.2025):** 📝
- Vytvoříš úkol "Refinancování hypotéky"
- Deadline: 15.12.2025 (za 14 dní)
- Status: "Nové"
- Dashboard: +1 aktivní úkol

**Den 8 (8.12.2025):** ⏰
- Zbývá 7 dní → **TRIGGER!**
- Script pošle email klientovi + tobě
- Checkbox "Email poslán" = TRUE
- Email: 🟠 DŮLEŽITÉ

**Den 9 (9.12.2025):** 🔄
- Změníš status na "V řešení"
- Dashboard: +1 v řešení, -1 nové

**Den 10 (10.12.2025):** ⏰
- Zbývá 5 dní (≤ 7)
- ALE checkbox = TRUE
- → Email se NEPOŠLE (už byl poslán)

**Den 12 (12.12.2025):** 📧
- Změnil se deadline na 20.12.2025
- Odškrtneš checkbox "Email poslán"
- Příští den se pošle znovu

**Den 14 (14.12.2025):** ✅
- Úkol dokončen!
- Status: "Hotovo"
- Datum dokončení: 14.12.2025
- Dashboard: -1 aktivní, +1 dokončeno

**Den 15 (15.12.2025):** 📊
- Úkol se nezobrazuje v aktivních
- Zobrazí se v seznamu dokončených
- Započítá se do % dokončení

**1.1.2026:** 📊
- Měsíční report
- Úkol je v sekci "✅ Dokončeno v prosinci"

---

## ✨ KLÍČOVÉ VÝHODY SYSTÉMU

### Pro tebe (poradce):
✅ **Žádná manuální práce** - vše automatické
✅ **Přehled** - Dashboard ukazuje vše na jednom místě
✅ **Profesionalita** - krásné HTML emaily
✅ **Škálovatelnost** - kopíruješ pro více klientů
✅ **Ušetřený čas** - 2-3 hodiny měsíčně na klienta

### Pro klienta:
✅ **Včasné připomínky** - nezapomene na deadliny
✅ **Transparentnost** - vidí všechno v tabulce
✅ **Pravidelný přehled** - měsíční report
✅ **Profesionalita** - vnímá tvou hodnotu
✅ **Klid v hlavě** - ví co je potřeba udělat

### Technické:
✅ **Spolehlivé** - Google infrastruktura
✅ **Bezpečné** - žádné citlivé data v kódu
✅ **Udržovatelné** - jasná struktura kódu
✅ **Rozšiřitelné** - snadno přidáš nové funkce
✅ **Zdarma** - žádné náklady na provoz

---

## 🎉 ZÁVĚR

Vytvořil jsem ti **kompletní automatizovaný systém**, který:

1. **Sleduje deadliny** a posílá notifikace 7 dní předem
2. **Generuje měsíční reporty** s finančním zdravím a úkoly
3. **Udržuje Dashboard** s živými daty
4. **Funguje 24/7** bez tvé účasti
5. **Vypadá profesionálně** - krásné HTML emaily

**Všechno je připravené:**
- ✅ Tabulka s 4 listy a vzorci
- ✅ Apps Script s kompletní automatizací
- ✅ Detailní návod na instalaci
- ✅ Tato vizualizace celého procesu

**Teď už jen:**
1. Nahraj tabulku na Google Drive (5 min)
2. Nastav Apps Script a triggery (10 min)
3. Otestuj (5 min)
4. Přizpůsob pro prvního klienta (20 min)

**A máš systém, který ti bude sloužit roky!** 🚀

---

*Vytvořil: Katerina | Listopad 2025*
