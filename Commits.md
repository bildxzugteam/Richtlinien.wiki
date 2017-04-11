[TOC levels=1-4 markdown bullet formatted hierarchy]: # "# Inhaltsverzeichnis"

# Inhaltsverzeichnis
- [Commitnachricht](#commitnachricht)
    - [TYPE](#type)
    - [TITEL](#titel)
    - [INHALT](#inhalt)
    - [FOOTER](#footer)
    - [Beispiel](#beispiel)

## Commitnachricht
Gute Commit Nachrichten erfüllen mindestens 3 wichtige Funktionen:
*  Erleichtern den Review Prozess
*  Ermöglicht bessere Release Nachricht
*  Hilft zukünftige Lehrlinge und Mitarbeitern zu verstehen was genau im
   Code geändert wurde oder was für ein Feature hinzugefügt wurde

```
<TYPE>: <TITEL>
<LEERE LINE>
<INHALT>
<LEERE LINE>
<FOOTER>
```

### TYPE

* FEAT: Neue Feature/Funktion
* FIX: Bugfix
* DOCS: Dokumentationsänderungen
* STYLE: Formatierungsänderungen
* PERF: Performanceänderungen

### TITEL

Der Titel beinhaltet eine klare definition der Änderungen:

* Befehlsform in Präsens: "ändere" nicht "geändered" oder "änderen"
* Kleinschreibung
* Kein Punkt am Ende

### INHALT

* Befehlsform in Präsens
* Begründung der Änderung

### FOOTER

* Optional für externe Github accounts
* Für Interne Github Accounts muss der Vor und Nachname angegeben werden

z.B: Max Mustermann

### Beispiel

```
FEATURE: zeige login-nachricht an

Dem Benutzer wird eine login-nachricht beim erfolgreichen login angezeigt.


Max Mustermann
```

