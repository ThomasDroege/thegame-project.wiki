**Bisher:**
- pro Dorf werden Resourcen-Einkommen aufsummiert mit einem Wert dargestellt
- dieser Wert wird genutzt, um die momentanen Resourcen zu berechnen: Wert einer Resource zum Zeitpunkt X + Einkommen_Res * vergangengene Zeit seit Zeitpunkt X

**Perspektivisch:**
- Einnahmen werden aufsummiert aus verschiedenen Zeilen/Tabellen? 
- Bsp. für Nahrung: Sobald es ein Event gibt, welches Einfluss auf Nahrungseinkommen hat, schaue in Tabelle buildings auf welchem Level mill ist, Schaue auf welchem Level +Food Forschung ist und mache ein Update in Tabelle resources für resource_income und aktualisiere update_time. "Problem" ist, dass in bei die Level der Resourcegebäude gezogen werden, der Ertrag pro Level aber aus der Environment Datei kommt (welche deckungsgleich im Frontend sowie Backend liegt)

Einarbeitung in Formcentric für 
Migrationsprojekt: Webform  zu Formcentric