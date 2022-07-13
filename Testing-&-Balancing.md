## Testplanung
![Testplan](https://user-images.githubusercontent.com/100098226/178142379-39c5dca9-ba90-4e01-9500-29a108c9bd2c.png)
## Fragebögen
Art Style Fragebogen mit Auswertung: 
[Art Style Ergebnisse.docx](https://github.com/infomediadesign/projektarbeit-ii-team-1/files/9095091/Art.Style.Ergebnisse.docx)

Level Aufbau Fragebogen mit Auswertung:
[Level 1 Ergebnisse.docx](https://github.com/infomediadesign/projektarbeit-ii-team-1/files/9095099/Level.1.Ergebnisse.docx)

## Test Flow Diagramme
### Game Path
![Game Path](https://user-images.githubusercontent.com/100098226/178141351-17eecb14-8a0d-4e6b-b0d9-e82729e57813.PNG)
### Steuerung
![Steuerung](https://user-images.githubusercontent.com/100098226/178141355-a346a3fa-0fd2-4258-9501-9ed32905da23.PNG)
### Augmentation
![Augmentation](https://user-images.githubusercontent.com/100098226/178141358-e2042ccb-54d8-41e8-8b84-d47e3409bf91.PNG)
### Waffen
![Weapons](https://user-images.githubusercontent.com/100098226/178141363-d06e0940-bd0a-4572-a1eb-f5df727e8e27.PNG)
### Items
![Items simpel](https://user-images.githubusercontent.com/100098226/178141366-26b97ca7-3c7c-4d63-a7ce-804fa664bd0d.PNG)
![Items detailliert](https://user-images.githubusercontent.com/100098226/178141368-950017c5-91af-4141-ae97-241478125e4a.PNG)
### UI und Einstellungen
![UI und Einstellungen](https://user-images.githubusercontent.com/100348179/178763187-205b14b9-b52b-4713-9d55-9c2e85b34107.png)
### Inventar
![Inventar](https://user-images.githubusercontent.com/100348179/178499859-2cba70b8-7976-4139-8008-f67a44ad7181.png)
### Kampfsystem
![Kampfsystem](https://user-images.githubusercontent.com/100348179/178525828-0f9abb72-cafe-45f1-9cfd-a27cb3ba2313.png)
### Game Path von Tutorial Level bis Rooftop Level
![Game Path Komplett](https://user-images.githubusercontent.com/100348179/178769127-a961048e-bc69-4699-ac85-1f477dc74db4.png)
### Kampf
![Flow Diagramm Kampf allgemein](https://user-images.githubusercontent.com/100098226/178141473-0dbe511d-274d-4a78-924a-ded4ec2289c1.png)




Ausgangssituation für den Test: der Spieler ist am Leben
Wenn der Spieler mit einem Gegner interagiert, soll er noch die Möglichkeit haben zu fliehen, bevor er sich auf einen Kampf einlässt. Von hier aus existieren nur noch zwei Möglichkeiten: Der Spieler gewinnt den Kampf oder er verliert und fliegt auf.
### Offense Mechanik
![Offense Mechanik Flow Diagramm](https://user-images.githubusercontent.com/100098226/178141475-9b8817ea-cc4e-4488-8dbf-c369ab8b2bde.png)

Nachdem sich der Spieler für einen Kampf mit dem Gegner entschieden hat, statt zu fliehen, wird in den Fightscreen gewechselt. Hier beginnt nun der Kampf. Der Spieler darf als erster angreifen und hat dabei eine Auswahl zwischen verschiedenen Angriffen, von denen er eine wählen kann. Alternativ kann sich der Spieler auch zunächst ein Item aus seinem Inventar aussuchen. Dies kann entweder Heal für sich selber oder ein weiteres Objekt sein, mit dem der Gegner angegriffen werden kann. Da der Griff ins Inventar als zusätzliche Bonusaktion gewertet wird, kann der Spieler anschließend noch mit einer normalen Attacke angreifen. Anschließend sollte sich der HP Wert des Gegners gemäß des Angriffs ändern. Nun ist der Gegner an der Reihe. Test zu Ende
### Offenseberechnung Player
![Offensberechnung Player](https://user-images.githubusercontent.com/100098226/178141478-1b6a74d7-88c6-4a56-9579-60ef244705a8.png)

Der Test beginnt ab dem Punkt, an dem der Spieler im Kampf vor der Wahl steht, welche Attacke er gleich ausführen möchte oder ob er ein Item aus dem Inventar nutzen möchte. Dort steht ihm die Wahl zwischen einer Bombe, die den Gegner für eine Runde aussetzen lässt („stunned“), Heal oder eine zusätzliche Attacke, die dem Gegner Schaden einbringt. Nachdem der Spieler nun ein Item eingesetzt hat, ist ihm noch eine Attacke offen. Die Attacke kann der Spieler auch auswählen, wenn er sich gegen ein Item entschieden hat. Er hat eine Wahl zwischen maximal vier Attacken, die unterschiedlich viel Schaden machen. Jede Attacke hat pro Kampf eine festgelegte Einsatz-Anzahl. Somit muss sich der Spieler seine Angriffe und ihre Kombinationen gut überlegen. Nach der Attacke ändert sich der HP Wert des Gegners gemäß des Angriffs auf ihn. Jetzt ist der Gegner mit seiner Attacke an der Reihe.
### Offenseberechnung Enemie
![Offensberechnung Enemie](https://user-images.githubusercontent.com/100098226/178141480-6f5d373c-01f0-4afd-98b4-9ded6584a848.png)

Der Angriff des Gegners besteht immer nur aus einer einer Attacke aus einer Auswahl von insgesamt drei Attacken. Diese laufen in einer zuvor bestimmten Reihenfolge ab. Wenn der Gegner nun eine Attacke auf den Spieler ausgeübt hat, erhält dieser den Schadenswert des Angriffs abzüglich seines eigenen Verteidigungswertes. Dieser Verteidigungswert wird vom Grad der Augmentation bestimmt. Je mehr Augmentationen der Spieler an sich trägt, desto höher wird seine Verteidigung.
Beispiel: Angriff = 20		Verteidigung: 8 		Schaden: Angriff – Verteidigung = 20 – 8 = 12
Anschließend darf der Spieler den Gegner angreifen. Dieser rundenbasierte Kampf läuft so lange weiter, bis entweder der Spieler oder der NPC kein Leben mehr und somit verloren hat.
## Test Trees
### Options
![Options](https://user-images.githubusercontent.com/100098226/178312362-049ef659-61d7-4848-9114-3abb8a9ea3ff.PNG)

### User Interface
![User Interface](https://user-images.githubusercontent.com/100098226/178312388-216b3ba9-6774-48ac-a303-864e3decbcfb.PNG)

### Game Path
![Game Path](https://user-images.githubusercontent.com/100098226/178312966-67e513b4-d722-400f-8742-21912f174d85.PNG)

### Player
![Player](https://user-images.githubusercontent.com/100098226/178312919-06758113-276d-4471-8b70-6cf463df2b0b.PNG)

### buyable Things
![buyable things](https://user-images.githubusercontent.com/100098226/178312431-1d379f33-7a57-48aa-80d1-7f48301a1ab7.PNG)

### Battle
![battle](https://user-images.githubusercontent.com/100098226/178312452-355aa196-04a5-490a-95d4-7e90da543358.PNG)

## Kombinatorische Test-Tabellen
### Game Options - paarweise kombinatorische Tabelle
![Options Paar-Tabelle](https://user-images.githubusercontent.com/100098226/178141665-61a0bce8-9796-41a6-9f08-d6787cc7774c.PNG)

