# Azure Funktionen

Azure Funktionen sind die Funktionen, die ohne weitere Konfigurationen geschrieben werden können und auch ohne diese Funktionieren

Um eine neue Azure Funktion zu erstellen gibt man in Powershell folgenden command ein:

func new 
(dann Template auswählen z.B. HttpTrigger)
(dann Name auswählen z.B. HelloWorld)

anschließend erhält man eine Datei die FunktionsName.ts heißt.
Diese kann man mit dem auszuführenden Code beschreiben. 
Gegebenfalls müssen noch Abhängigkeiten installiert werden (z.B. npm install azure/functions || npm install azure/cosmos).