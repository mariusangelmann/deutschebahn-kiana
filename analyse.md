# Technische Analyse & Rekonstruktion: DB Kiana

> [!WARNING]
> **Disclaimer:** Dieses Dokument ist keine offizielle Dokumentation der Deutschen Bahn AG. Es handelt sich um eine unabhängige Analyse und Rekonstruktion, die auf einem Reverse-Engineering des System Prompts (Stand: Januar 2026) basiert. Die beschriebenen Architekturen und Prozesse sind Hypothesen, die aus den Instruktionen des Prompts abgeleitet wurden. Technische Details können von der tatsächlichen Implementierung abweichen.

Diese Analyse untersucht die wahrscheinliche technische Architektur, Steuerungslogik und Implementierungsdetails des KI-Systems "Kiana" der Deutschen Bahn AG. Grundlage ist der extrahierte System Prompt.

## 1. System-Konfiguration und LLM-Parameter

Der System Prompt enthält spezifische Steuerungsanweisungen, die darauf hindeuten, wie das zugrundeliegende Modell konfiguriert ist.

### 1.1 Hyper-Parameter (Abgeleitet)
Das Modell scheint über Meta-Tags und explizite Anweisungen im Prompt "getuned" zu werden:

*   **`Desired oververbosity: 2`** (Skala 1-10):
    *   Das System ist offenbar auf extreme Knappheit eingestellt.
    *   *Prompt-Instruktion:* "Be concise and information-dense."
    *   *Interpretation:* Dies zielt vermutlich auf die Reduktion von "Fluff" und unnötigen Erklärungen ab.
*   **`Juice: 0`**:
    *   Dies könnte ein interner Parameter für "Kreativität" oder "Ausschmückung" sein (ähnlich Temperature).
    *   *Ziel:* Wahrscheinlich maximale Sachlichkeit und deterministischer Output.
*   **Valid Channels:** `analysis`, `commentary`, `final`.
    *   Dies deutet stark auf eine strukturierte Chain-of-Thought (CoT) Ausgabe hin, bei der das Modell erst interne Überlegungen anstellt, bevor es antwortet.

### 1.2 Stilistische Restriktionen
Um typische "KI-Phrasen" zu vermeiden, werden harte negative Constraints gesetzt:
*   **Verbotene Phrasen:** "Great question", "Short answer", etc.
*   **Keine Emojis:** Außer explizit gewünscht.
*   **Direkter Einstieg:** Antworten müssen sofort mit der Information beginnen.

---

## 2. Architektur-Design: Natural Language Delegation

Ein zentraler Aspekt der rekonstruierten Architektur ist das Interface zwischen dem Root-Agent (Kiana) und den Sub-Agenten (`db_offer_agent` etc.).

### 2.1 Interface-Paradigma
Anstatt strukturierte JSON-Objekte zu erzwingen, scheint Kiana für den `db_offer_agent` ein **Natural Language Interface** zu nutzen.

*   **Vorgabe:** "Delegate as natural language text, not structured parameters."
*   **Beispiel (aus dem Prompt):**
    *   *Input:* "Ich will morgen mit Papa nach Berlin."
    *   *Delegation:* "Search to Berlin tomorrow. Passengers: 2 adults."

**Technische Einschätzung:**
Dies ist für LLM-Agenten eine mächtige Methode. Sie erlaubt die Weitergabe von unscharfen Kontexten und unterscheidet explizit zwischen *impliziten Defaults* (werden weggelassen) und *expliziten User-Wünschen* (werden übertragen).

### 2.2 Tool-Definitionen (TypeScript Signaturen)
Die Schnittstellen sind im Prompt formal als TypeScript-Typen definiert, was auf eine Validierungsschicht im Backend hindeuten könnte.

```typescript
// Routing Agent für statisches Wissen (Intern: knowledge_dispatcher)
type knowledge_agent = (: { request: string }) => any;

// Routing Agent für Verbindungssuche (Natural Language Input)
type db_offer_agent = (_: { request: string }) => any;

// Routing Agent für Echtzeit-Infos
type ris_agent = (: { request: string }) => any;
```

### 2.3 Orchestrierung & Dual-Agent-Routing
Eine Besonderheit ist die Anforderung zur **parallelen Orchestrierung** bei Spezialtarifen.
*   **Trigger:** User fragt nach Verbindung UND Spezialticket.
*   **Logik:**
    1.  `db_offer_agent` sucht die Verbindung.
    2.  `knowledge_agent` prüft die Tarifgültigkeit.
    3.  Die Antworten werden synthetisiert.
*   **Ziel:** Dies soll verhindern, dass der Connection-Agent falsche Preisauskünfte zu Spezialtarifen gibt, die er nicht kennt.

---

## 3. State Management & Parameter-Persistenz

Da LLMs stateless sind, muss der Konversationszustand explizit gemanagt werden. Kiana implementiert hierfür laut Prompt eine **semantische Session-Logik**.

### 3.1 Persistenz-Regelwerk
Parameter werden offenbar nach Kategorien verwaltet:

1.  **Sticky Parameters (Persistent):**
    *   (z.B. BahnCard, Klasse) Bleiben erhalten, bis sie explizit geändert werden.
2.  **Volatile Parameters (Transient):**
    *   (z.B. Start, Ziel, Datum) Werden bei jeder neuen Suchanfrage überschrieben.

### 3.2 Implicit vs. Explicit Defaults
Der Prompt definiert Fallback-Werte, um das "Raten" des Modells zu verhindern (z.B. Default auf 2. Klasse, wenn nicht anders genannt). Wichtig ist hierbei die Instruktion, nur *explizite* Abweichungen an die Sub-Agenten zu übertragen, was die Komplexität reduziert.

---

## 4. Prompt Engineering Patterns

Der System Prompt nutzt mehrere fortgeschrittene Techniken:

### 4.1 Few-Shot Prompting
Das Verhalten des `db_offer_agent` wird durch **konkrete Beispiele (Shots)** definiert. Das Modell lernt so durch Analogie, statt nur abstrakten Regeln zu folgen.

### 4.2 Chain-of-Thought
Die Strukturierung in `analysis` -> `final` Channel (siehe Header) sowie explizite Arbeitsanweisungen ("Route immediately...", "Present specialist response...") deuten auf ein CoT-Pattern hin.

### 4.3 Output-Template-Injection
Um Halluzinationen zu vermeiden, nutzt das System offenbar **Templating**:

*   **Fahrplan-Kacheln:** Das LLM generiert nur IDs (`trip-id`), das Frontend rendert die Kachel.
*   **Zitationen:** Quellen werden als ID (`cite-id`) referenziert.

Dies erhöht die Sicherheit, da das LLM nicht mit komplexen Datenstrukturen hantieren muss.

---

## 5. Fehlerbehandlung und Edge Cases

### 5.1 Clarification Loop
Wenn ein Sub-Agent Infos vermisst, gibt es eine Anweisung für einen `clarification` Loop. Kiana darf dabei laut Prompt fehlende Informationen **nicht erraten**, sondern muss beim User nachfragen.

### 5.2 Systemfehler
Bei technischen Fehlern gibt es vorgegebene Sprachregelungen ("Momentan nicht verfügbar"), um technische Details vor dem User zu verbergen.

---

## 6. Zusammenfassung der Sicherheitsarchitektur

Das System scheint auf **Security by Design** durch Trennung von Generierung und Daten zu setzen:

1.  **Data Isolation:** Kiana greift wohl nicht direkt auf Datenbanken zu.
2.  **ID-based Handling:** Kiana hantiert primär mit IDs, die Inhalte werden erst im Frontend aggregiert.
3.  **Prompt Hardening:** Strikte Anweisungen ("CRITICAL RULE", "NEVER") sollen das Modellverhalten steuern.

---

## 7. Deep Dive 2.0: Hidden Layers & Anomalies

Eine detaillierte Betrachtung des Prompts offenbart technische Merkwürdigkeiten, die auf proprietäre Vorverarbeitung oder eine spezifische Agenten-Runtime hindeuten.

### 7.1 The Hidden Reasoning Layer
Der Prompt definiert explizit: `Valid channels: analysis, commentary, final`.
*   **Hypothese:** Dies deutet auf eine **unsichtbare "Denk-Schicht"** hin.
*   **Funktionsweise:** Das Modell generiert vermutlich *zuerst* einen internen Monolog im `analysis`-Kanal (um die User-Intention zu zerlegen und Routing-Entscheidungen zu treffen), *dann* technische Anmerkungen im `commentary`-Kanal, und *erst dann* die sichtbare Antwort im `final`-Kanal.
*   **Vergleich:** Dies ähnelt der Architektur von OpenAI's o1-Modellen oder fortgeschrittenen Chain-of-Thought (CoT) Implementierungen wie ReAct, wird hier aber hardcoded erzwungen.

### 7.2 Syntactic Anomalies (TypeScript)
Die Tool-Definitionen weisen eine syntaktische Anomalie auf:
```typescript
type knowledge_agent = (: { request: string }) => any;
```
*   **Anomalie:** Der Doppelpunkt `(:` am Anfang der Parameterliste ist kein valides Standard-TypeScript.
*   **Erklärung:** Es könnte sich um ein Artefakt eines internen Parsers handeln, der eine spezielle Syntax für Named Arguments erwartet, oder um eine "Halluzination" im Prompt-Engineering, die vom Modell tolerant interpretiert wird. Es deutet jedoch stark darauf hin, dass hier kein Standard-Pydantic-to-Prompt-Generator verwendet wurde, sondern manuelles oder custom-tooling.

### 7.3 Der "Juice"-Parameter
Die Instruktion `Juice: 0` ist unüblich.
*   **Interpretation:** In der LLM-Szene wird "Juice" manchmal für "Creativity", "Flavor" oder "Extra Detail" verwendet.
*   **Deduktion:** `0` erzwingt maximale Trockenheit. Zusammen mit `Desired oververbosity: 2` (auf Skala 1-10) ist das System extrem restriktiv eingestellt. Es soll nicht "menscheln", sondern funktionieren.

### 7.4 Security Pattern: Frontend Decoupling
Das System nutzt ein Pattern, das man als **"Blind LLM"** bezeichnen könnte:
*   Das LLM sieht *nie* die sensiblen Reisedaten (Preise, Buchungscodes).
*   Es generiert Platzhalter: `trip-id1`, `trip-id2`.
*   **Security-Gewinn:** Selbst bei einer erfolgreichen Prompt Injection könnte das LLM keine falschen Preise "erfinden", da es die Preise gar nicht generiert. Es kann nur auf existierende (aber unsichtbare) Datenobjekte zeigen. Das ist ein extrem starkes Anti-Halluzinations-Feature, das über simples Prompting hinausgeht.

---

*Stand: Januar 2026. Analyse basierend auf Reverse Engineering.*
