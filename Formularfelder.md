### Legende

[Name des Feldes] | [Datentyp] | [Ergänzungen oder Dropdown-Felder((d) = default)]


***


### Zu Beginn

**KundenID**

**Kundenart** | Dropdown(enum) | [Privatkunde, Geschäftskunde(d)]

**Name** | String

**Vorname** | String | Leer, wenn Geschäftskunde

**Postleitzahl** | long

**Stadt** | String

**Land** | String

**E-Mail Adresse** | String

**Anfrage** | String

**Eingangsdatum** | date

**-> Alle obenstehenden Felder sollen im ganzen Prozess angezeigt werden**


***


### Auftragsdatenprüfung

**Auftragsdaten vollständig** | Dropdown | [Ja, Nein(d)] |Wird nur in diesem Subprozess angezeigt


***


### Umsetzbarkeitsprüfung

**Auftrag technisch umsetzbar** | Dropdown | [Ja, Eingeschränkt, Nein(d)]

**Auftrag personell umsetzbar** | Dropdown | [Ja, Nein(d)]

**-> Alle obenstehenden Felder sollen bis einschließlich zur Angebotsgenehmigung gezeigt werden**



***


### Angebotserstellung

> Hier ist die Frage, wie man die Artikel konkret anzeigen möchte, also ob man das in einem Feld macht oder für (Artikelname, Artikelpreis, Artikelmenge und Artikelbeschreibung) extra Felder macht.

**AngebotsID**

**Artikelname** | String

**Artikelmenge** | Long

**Artikelpreis(€)** | Long

**Artikelbeschreibung** | Long

**Angebotspreis(€)** | Long

**Angebotspreis abzgl. Rabatt(€)** | Long


***


### Angebotsgenehmigung

**Genehmigung Bereichsleiter** | Dropdown | [Ja, Nein(d), Eskalation an Vorstand]

**Genehmigung Vorstand** | Dropdown | [Ja, Nein(d)]


***


### Roboterbau

**Abschlusstermin vereinbart** | Dropdown | [Ja, Nein(d)] | Bei Rückrollen der Transaktion autom. setzen auf "Termin abgesagt"
