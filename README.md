# 🖥️ JASM: CISC Interpreter

JASM (JSON Assembly) ist ein vollständig im Browser laufender, hochkomplexer CISC-Emulator. Anstatt sich mit trivialen, flachen Assembler-Befehlen wie `MOV EAX, 1` zufriedenzugeben, bringt JASM tief verschachtelte Abstraktionskonzepte auf die Hardware-Ebene.

Der Instruktionssatz basiert auf strikt typisierten, tief verschachtelten JSON-Abstract-Syntax-Trees (AST). JASM ist geschwätzig, umständlich, aber architektonisch absolut kompromisslos.

## ✨ Features

* **Vollwertige IA-32 Register Bank:** Unterstützung für 32-Bit (EAX), 16-Bit (AX) und 8-Bit (AH, AL) Teilregister.
* **CISC Adressierungsmodi:** Memory-to-Memory Operationen und komplexe Adressierung (`Base + Index * Scale + Displacement`) in einem einzigen Befehl.
* **Data & Text Segments:** Deklaration von Konstanten und Memory-Variablen mit automatischer Speicherallokation und Symbol-Table-Auflösung.
* **Memory-Mapped VGA Display:** Ein 320x200 8-Bit (3-3-2 RGB) Bildschirm, hart gemappt auf Speicheradresse `0x0A0000`.
* **Turbo-Execution & UI-Debugger:** Führt tausende Operationen pro Frame aus. Beinhaltet Live-Inspektion von RAM (16 MB), Stack, Registern und EFLAGS.
* **Meta Assertions:** Jeder Befehl kann Unit-Tests in seinen Metadaten enthalten, die bei Fehlschlag eine "Kernel Panic" auslösen.
* **KI-Compiler (powered by Gemini):** Formuliere dein Programm in natürlicher Sprache, und die KI generiert den hochkomplexen JASM-AST für dich.

## 🧠 Die JASM Philosophie: Warum einfach, wenn es auch komplex geht?

Ein einfaches Inkrementieren eines Registers sieht in JASM nicht so aus: `INC ECX`
Es sieht so aus:

```json
{
  "class": "ARITHMETIC_LOGIC_UNIT",
  "opcode": "ADD",
  "update_flags": true,
  "operands": [
    {
      "role": "DESTINATION_AND_SOURCE_1",
      "type": "REGISTER",
      "value": "ECX"
    },
    {
      "role": "SOURCE_2",
      "type": "IMMEDIATE",
      "value": 1
    }
  ],
  "meta": {
    "comment": "Strukturierte Inkrementierung",
    "assertions": [
      { "type": "FLAG_STATE", "flag": "ZF", "expected_value": false }
    ]
  }
}
```

## Beispiel-Programm

```json
{
  "data_segment": [
    {
      "identifier": "VAR_A",
      "type": "MEMORY_VARIABLE",
      "allocation_size": "DWORD",
      "initial_value": 10
    },
    {
      "identifier": "VAR_B",
      "type": "MEMORY_VARIABLE",
      "allocation_size": "DWORD",
      "initial_value": 32
    },
    {
      "identifier": "RESULT",
      "type": "MEMORY_VARIABLE",
      "allocation_size": "DWORD",
      "initial_value": 0
    }
  ],
  "text_segment": [
    {
      "class": "DATA_TRANSFER",
      "opcode": "MOVE",
      "operands": [
        { "role": "DESTINATION", "type": "REGISTER", "value": "EAX" },
        { "role": "SOURCE", "type": "SYMBOL_REFERENCE", "value": "VAR_A" }
      ],
      "meta": { "comment": "Lade den Wert von VAR_A (10) in das EAX Register" }
    },
    {
      "class": "ARITHMETIC_LOGIC_UNIT",
      "opcode": "ADD",
      "update_flags": true,
      "operands": [
        { "role": "DESTINATION_AND_SOURCE_1", "type": "REGISTER", "value": "EAX" },
        { "role": "SOURCE_2", "type": "SYMBOL_REFERENCE", "value": "VAR_B" }
      ],
      "meta": { "comment": "Addiere VAR_B (32) auf EAX" }
    },
    {
      "class": "DATA_TRANSFER",
      "opcode": "MOVE",
      "operands": [
        { "role": "DESTINATION", "type": "SYMBOL_REFERENCE", "value": "RESULT" },
        { "role": "SOURCE", "type": "REGISTER", "value": "EAX" }
      ],
      "meta": { "comment": "Speichere das Endergebnis aus EAX im RAM unter RESULT ab" }
    },
    {
      "class": "SYSTEM_CONTROL",
      "opcode": "HALT_EXECUTION",
      "meta": { "comment": "Befehlsausführung geordnet beenden" }
    }
  ]
}
```

## 📚 Befehlsreferenz (Instruction Set)

JASM kategorisiert Instruktionen strikt nach simulierten Hardware-Komponenten (`class`). Jede Komponente besitzt dedizierte Operationen (`opcode`).

### DATA_TRANSFER
* **`MOVE`**: Transferiert Daten zwischen Registern, Konstanten oder Speichermedien unter strenger Berücksichtigung der komplexen Adressierungsmodi.

### ARITHMETIC_LOGIC_UNIT (ALU)
* **`ADD` / `SUBTRACT`**: Addiert oder subtrahiert `SOURCE_2` zu/von `DESTINATION_AND_SOURCE_1`. Erfordert optional das Flag `"update_flags": true`.
* **`COMPARE`**: Subtrahiert `OPERAND_2` von `OPERAND_1`, verwirft das numerische Ergebnis, aktualisiert aber garantiert die `EFLAGS` (Statusregister).

### BITWISE_LOGIC
* **`AND` / `OR` / `XOR`**: Führt bitweise logische Verknüpfungen durch.
* **`SHIFT_LEFT` / `SHIFT_RIGHT`**: Verschiebt Bits des Zieloperanden in die entsprechende Richtung.

### BLOCK_TRANSFER
* **`STORE_STRING`**: Schreibt den Wert aus dem Akkumulator (`EAX`, `AX` oder `AL`) in den von `EDI` referenzierten Speicher und passt `EDI` entsprechend dem Direction-Flag an.
  * *Erweitertes Feature:* Kombinierbar mit dem Prefix `"REPEAT_WHILE_NOT_ZERO"` für ultra-kompakte Single-Instruction-Loops basierend auf dem `ECX`-Register.

### BRANCH_UNIT
* **`DECREMENT_AND_BRANCH_IF_NOT_ZERO`**: Ein klassischer CISC-Befehl. Dekrementiert implizit das `ECX`-Register und erzwingt einen Jump zu `TARGET_ADDRESS`, sofern `ECX` noch nicht den Null-Zustand erreicht hat.

### SUBROUTINE_UNIT
* **`CALL_PROCEDURE`**: Sichert den aktuellen Instruction Pointer (`EIP`) auf dem Stack (`ESP-4`) und transferiert den Kontrollfluss zur Zieladresse.
* **`RETURN_FROM_PROCEDURE`**: Restauriert den `EIP` vom Stack und nimmt die Ausführung direkt nach dem ursprünglichen Call-Befehl wieder auf.

### SYSTEM_CONTROL
* **`HALT_EXECUTION`**: Terminiert die Execution Engine sauber und friert den Systemzustand ein.
* **`SET_DIRECTION_FLAG` / `CLEAR_DIRECTION_FLAG`**: Setzt `DF=1` (Pointer dekrementieren) oder `DF=0` (Pointer inkrementieren) für zukünftige String- und Block-Operationen.

## 🚀 Installation & Nutzung

Das Projekt kommt komplett ohne Build-Tools, NPM-Abhängigkeiten oder Server-Backends aus (Vanilla Web-Technologien + Reines CSS).

1. **Repository klonen:**
   ` ` `bash
   git clone https://github.com/dein-username/jasm-interpreter.git
   ` ` `

2. **Ausführen:**
   Öffne einfach die `jasm_interpreter.html` in einem modernen Webbrowser.

3. **KI-Features aktivieren (Optional):**
   Um die Gemini-gestützte Code-Generierung und Code-Erklärung nutzen zu können, musst du deinen Google Gemini API-Key im JavaScript-Code eintragen:
   ` ` `javascript
   // In der jasm_interpreter.html (Zeile ca. 680)
   const apiKey = "DEIN_GEMINI_API_KEY_HIER";
   ` ` `

## 🎮 Architektur-Spezifikationen

### Speicher (16 MB)
* `0x000000 - 0x000FFF`: System / Reserved
* `0x001000 - 0x09FFFF`: `.data` Segment (Auto-Allokation für Variablen)
* `0x0A0000 - 0x0AF9FF`: VGA Video RAM (64.000 Bytes)
* `0x0AFA00 - 0x0FFEFE`: Frei verfügbarer Heap
* `0x0FFFFF`: Stack Base (wächst nach unten, `ESP` Initialwert)

### Grafik (VGA)
* **Auflösung:** 320x200 Pixel
* **Farbtiefe:** 8-Bit Index. Die Farbpalette nutzt ein klassisches 3-3-2 RGB Format (3 Bits Rot, 3 Bits Grün, 2 Bits Blau).

## 🛠️ Mitwirken (Contributing)

Du möchtest JASM noch komplexer machen? Neue Adressierungsmodi hinzufügen? Das JSON-Schema um weitere Pflichtfelder erweitern? Pull Requests sind herzlich willkommen!

1. Forke das Projekt
2. Erstelle deinen Feature Branch (`git checkout -b feature/ExtremKomplexesFeature`)
3. Committe deine Änderungen (`git commit -m 'Add: Unnötig komplexes Feature'`)
4. Pushe den Branch (`git push origin feature/ExtremKomplexesFeature`)
5. Öffne einen Pull Request

## 📄 Lizenz

Dieses Projekt ist unter der MIT-Lizenz lizenziert - siehe die [LICENSE](LICENSE) Datei für Details.
