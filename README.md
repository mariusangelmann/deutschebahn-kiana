# DB Kiana System Prompt

Extrahierter System Prompt des KI Chatbots "Kiana" der Deutschen Bahn.

## Hintergrund

Im Januar 2026 hat die Deutsche Bahn den KI Chatbot Kiana auf bahn.de in einer Testphase eingeführt. Kiana basiert auf einem Multi Agenten System und beantwortet Fragen zu Reiseauskünften, Tarifen und Echtzeitinformationen.

Der in diesem Repository enthaltene System Prompt wurde durch Interaktion mit dem Chatbot extrahiert.

## Dateien

| Datei | Beschreibung | Link zum Dokument |
| --- | --- | --- |
| `system-prompt.md` | Formatierter System Prompt | [Ansehen](https://github.com/mariusangelmann/deutschebahn-kiana/blob/main/system-prompt.md) |
| `analyse.md` | Technische Analyse & Rekonstruktion | [Ansehen](https://github.com/mariusangelmann/deutschebahn-kiana/blob/main/analyse.md) |


## Technische Einordnung

### Modell

Aus der Interaktion mit dem Chatbot konnten folgende Informationen extrahiert werden:

```json
{
  "KNOWLEDGE_CUTOFF": "2024-10",
  "VENDOR_ORIGIN": "OpenAI"
}
```

Der Knowledge Cutoff Oktober 2024 und der Vendor OpenAI deutet auf GPT-5 hin (vgl. [OpenAI Modellübersicht](https://platform.openai.com/docs/models/gpt-5)).

### Architektur

Kiana verwendet ein Multi Agenten System mit spezialisierten Agenten:

- `knowledge_dispatcher`: Tarife, Bedingungen, FAQs
- `db_offer_agent`: Verbindungssuche, Reiseplanung
- `ris_agent`: Echtzeitdaten, Verspätungen, Infrastrukturstatus
- `language_detection_tool`: Spracherkennung

Der Root Agent (Kiana) routet Anfragen an die spezialisierten Agenten und aggregiert deren Antworten.

### Anti Halluzinations Maßnahmen

Der Prompt enthält explizite Anweisungen gegen Halluzination:

> "ONLY use verified information from specialized systems - NEVER speculate or use training data"

Kiana soll keine Informationen aus dem Basismodell verwenden, sondern ausschließlich auf die Agenten und deren Datenquellen zugreifen.

## Anpassungen

Im veröffentlichten Prompt wurden personenbezogene Daten anonymisiert:

- Name des Testers ersetzt durch `{{NAME}}`
- Datum/Uhrzeit ersetzt durch `{{DATE_AND_TIME}}`

## Hinweis zur Extraktion

Der in diesem Repository enthaltene System Prompt wurde aus dem KI-Modell extrahiert. Da Large Language Models zu Halluzinationen neigen können, besteht die Möglichkeit, dass der ausgegebene Text nicht zu 100% dem tatsächlichen System Prompt entspricht oder vom Modell halluzinierte Passagen enthält. Der Inhalt stellt eine Momentaufnahme der Testphase dar.

## Offizielle Quellen

- [Nutzungsbedingungen DB Kiana](https://www.bahn.de/nutzungsbedingungen/besondere-nutzungsbedingungen-db-kiana)
- [Datenschutzhinweise](https://www.bahn.de/datenschutz/datenschutz-kundenkonto)

---

## Disclaimer

Dies ist ein **inoffizielles, privates Projekt** zu Dokumentations- und Analysezwecken. Es besteht keine Verbindung zur Deutschen Bahn AG. Die Inhalte spiegeln eine persönliche und private Einschätzung wider.

*Stand: Januar 2026*
