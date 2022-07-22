## 1. Testplanung
![Testplan](https://user-images.githubusercontent.com/100098226/179250486-c59ce1ee-8324-4045-9b24-85c5aa578a86.png)

## 2. Art Style 
(Leah Berner)
### 2.1 Art Style Fragebogen: 
Sway-Seite: https://sway.office.com/DS7maqaTKhBfFjfC?ref=Link

Fragebogen: https://forms.office.com/r/L9rA0hsEvL

Ergebnisse: [Art Style Ergebnisse.docx](https://github.com/infomediadesign/projektarbeit-ii-team-1/files/9095091/Art.Style.Ergebnisse.docx)

### 2.2 Auswertung
**Environment:**

Positiv:

* Die Tester waren weitgehend zufrieden mit der Optik der Tiles

Verbesserungsbedürftig:

* Die Farbgebung des Bodens sticht zu sehr ins Auge
* Die Perspektive vereinzelter Möbelstücke (z.B. DJ Pult) ist inkorrekt, da diese mehr in einer Seitenansicht statt Topdown gepixelt wurden

**Charaktere:**

Positiv:

* Die einzelnen Charaktere sind jeweils gut erkennbar und voneinander zu unterscheiden
* Sie heben sich vom Hintergrund ab, statt mit ihm durch die Farben zu verschmelzen

Verbesserungsbedürftig:

* Die Seitenansicht der Charaktere passt optisch weniger zur Frontansicht, da die Nase für diese Perspektive zu tief und der Haaransatz zu hoch sitzt
* Die Punk Frisur des männlichen Hauptcharakters sieht in der Seitenansicht perspektivisch nicht stimmig aus

**Animationen:**

Positiv:

* Der Walkcycle sowohl des männlichen als auch des weiblichen Spielercharakters wirken auf die Tester natürlich
* Die Idle-Animationen der Charaktere sind etwas zu eklatant, wurden jedoch noch als natürlich eingestuft
* Das Ziel / die Art  jeder Attacke ist erkennbar, ebenso wie die entsprechende Reaktion der angegriffenen Figur
* Alle Animationen werden als flüssige Bewegungen wahrgenommen

Verbesserungswürdig:

* Die Angriffs-Animationen wirken teilweise zu statisch, da sich beispielsweise nur der Arm mit der Waffe kurz zum Schuss nach vorne bewegt, der restliche Körper jedoch still bleibt
* Die Idle-Animationen könnten etwas dezenter gestaltet werden, da die Figuren aktuell etwas zu stark auf und ab wippen

-> Der Gesamteindruck zum Art Style ist weitgehend positiv mit wenigen Mängel, die noch verbessert werden sollten

## 3. Level 1 
(Leah Berner)
### 3.1 Level Aufbau Fragebogen:

Sway-Seite: https://sway.office.com/LQd6VvEHi2Z06ENm?ref=Link 

Fragebogen: https://forms.office.com/r/NpQ1s1vw8J 

Ergebnisse: [Level 1 Ergebnisse.docx](https://github.com/infomediadesign/projektarbeit-ii-team-1/files/9095099/Level.1.Ergebnisse.docx)

### 3.2 Auswertung
**Aufbau:**

Positiv:

* Der Weg des Spielers durch das Level ist intuitiv und die verschiedenen Räume sind klar erkennbar
* Die Level des Spiels in mehrere Club-Ebenen aufzuteilen statt einem größeren Dungeon, ist weitgehend als positiv bewertet worden

**NPCs:**

Positiv:

* Die Gegner werden auch als Gegner erkannt und ihre Anzahl im Level ist angemessen
* Die Anzahl der „Raumfüller-NPCs“, die weder angesprochen werden können noch eine dramaturgische Rolle spielen ist angemessen
* Es ist nicht irritierend, dass manche NPCs gleich aussehen

Verbesserungswürdig:

* Die Gegner könnten optisch mit einem neutralen NPC verwechselt werden, da beide viel rot am Körper tragen, lediglich die Haarfarbe ist unterschiedlich

**Collectibles:**

Positiv:

* Die einsammelbaren Kronkorken sind weder zu schwer noch zu leicht zu finden
* Die einsammelbare Pistole ist eher leicht zu finden, da sie essenziell für den Spielverlauf ist

Verbesserungswürdig:

* Die Collectibles (Code-Schnipsel für den Zugang zum VIP-Room) sind zu leicht zu finden

-> Das Level ist bei den Testern eher durchschnittlich angekommen. Es gab etwas Kritik mit einigen Verbesserungsvorschlägen, die den Spielspaß noch deutlich anheben würden.

### 3.2 Test Flow Diagramm - Game Path
![Game Path](https://user-images.githubusercontent.com/100098226/178141351-17eecb14-8a0d-4e6b-b0d9-e82729e57813.PNG)

Der Test beginnt nachdem der Spieler das Level betreten hat, kann er den zugänglichen Bereich zunächst erkunden. Manche NPCs dienen nur als Raumfüller, andere lassen sich ansprechen. Wenn der Spieler nun mit einem NPC interagiert, kann dieser ein normaler Club-Besucher oder ein Angestellter sein. Von ihnen erfährt der Spieler entweder Teile seiner Geschichte oder Informationen über den Club und der Gang. Zum anderen erfährt er auch von einem Puzzle, um in den VIP-Raum zu gelangen. Durch den Zugang zu diesem Raum kann der Spieler den Kampf gegen den Türsteher umgehen, um in das nächste Level zu gelangen. Wenn der Spieler den Barkeeper anspricht, kann er von ihm Items kaufen und wenn er den Dealer anspricht, kann er sich entweder Augmentationen oder Waffen-Upgrades kaufen. Ist der angesprochene NPC ein Gang-Mitglied, wir dieser gegen den Spieler kämpfen wollen. Wenn der Spieler dem Kampf zustimmt, jedoch verliert, wird seine Identität aufgedeckt. Anschließend wird sein gesamter Spielfortschritt bis zum ersten Level zurückgesetzt und er betritt erneut den Club mit einem anderen Körper. Wenn der Spieler den Kampf jedoch gewonnen hat, erhält dieser Belohnungen in Form von Geld und kann das Level weiter erkunden. Der Test endet, wenn der Spieler erfolgreich das erste Level angeschlossen hat.

### 3.3 Test Tree - Game Path
![Game Path](https://user-images.githubusercontent.com/100098226/178312966-67e513b4-d722-400f-8742-21912f174d85.PNG)

Der „normale“ Weg des Spielers durch das erste Level beginnt am Eingang des Clubs und endet mit dem Kampf gegen den Türsteher, um in das nächste Level zu gelangen. Wenn der Spieler den Kampf gegen der Türsteher umgehen möchte, kann er sich durch verschiedene Collectibles Zugang zu dem VIP-Raum verschaffen. Hier muss er lediglich gegen einen schwächeren Gegner kämpfen und kann anschließend direkt in das nächste Level gehen.

## 4.Items 
(Leah Berner)
### 4.1 Test Flow Diagramm 
![Items simpel](https://user-images.githubusercontent.com/100098226/178141366-26b97ca7-3c7c-4d63-a7ce-804fa664bd0d.PNG)
![Items detailliert](https://user-images.githubusercontent.com/100098226/178141368-950017c5-91af-4141-ae97-241478125e4a.PNG)

Der Test beginnt indem der Spieler keine Items besitzt. Wenn er genügend Geld hat, kann er sich beim Barkeeper Heal-Items, einen Frisbee und eine Discobombe kaufen. Falls nicht genug Geld vorhanden ist, muss es sich durch einen oder mehrere gewonnene Kämpfe besorgt werden. Der Test endet, wenn der Spieler erfolgreich mindestens ein Heal-Item (Getränk), einen Frisbee und eine Discobombe kaufen konnte und diese nun in seinem Inventar sichtbar sind.

### 4.2 Test Tree - buyable Things
![buyable things](https://user-images.githubusercontent.com/100098226/178312431-1d379f33-7a57-48aa-80d1-7f48301a1ab7.PNG)

Es existieren zwei verschiedene Shops. Im Item Shop lassen sich Heal-Items in Form von Getränken kaufen. Außerdem kann sich der Spieler hier für die Kämpfe Frisbees und Discobomben zulegen. Beides sind einmalige Angriffe. Der Frisbee gibt dem Gegner Schaden als zusätzlichen Angriff und die Bombe stunned den Gegner, sodass dieser für eine Runde nicht angreifen kann. Im Dealer-Shop lassen sich zwei unterschiedliche Dinge erwerben. Zum einen die Augmentationen und zum anderen kann sich hier der Spieler jede Waffe, die in seinem Besitz ist, einmal upgraden lassen, um den Schaden zu erhöhen. Darunter fällt die Punch-Gun, die Cork-Gun und die Laser-Gun.

### 4.3 Balancing - Kosten (Item-Shop)
(Leah Berner)
* Heal = 30 Cybucks
* Discobomb = 20 Cybucks
* Frisbee = 30 Cybucks

### 4.4 Balancing - Item Werte 
(Marko Lapadatovic)+(Leah Berner)
![Items](https://user-images.githubusercontent.com/100098226/180417930-d3769752-088d-4627-9f30-f0c914d8ead4.PNG)

## 5. Waffen 
(Leah Berner)
### 5.1 Test Flow Diagramm 
![Weapons](https://user-images.githubusercontent.com/100098226/178141363-d06e0940-bd0a-4572-a1eb-f5df727e8e27.PNG)

Der Test beginnt ab Level 1, wenn der Spieler weder eine Waffe noch Munition besitzt (Außer die „Punch-Gun“, die er bereits im Tutorial-Level erhalten hat). Hinter dem Bar-Tresen liegt die Cork-Gun, dessen Munition Kronkorken sind, die als Collectible im Spiel einsammelbar ist. Nun besitzt der Spieler die Punch-Gun, die keine Munition braucht und lediglich auf eine Anzahl an Attacken pro Kampf beschränkt ist. Außerdem besitzt er nun die Cork-Gun mit der Anzahl an Munition, die er im Level gefunden hat. Wenn er bereits die gesamte Munition in Kämpfen verbraucht hat, besitzt er zwar noch die Waffe, jedoch kann sie nicht mehr genutzt werden. Waffen können nicht gedroppt werden. Sind sie einmal im Inventar, bleiben sie dort, bis der Spieler stirbt. Im Rooftop-level erhält der Spieler noch zusätzlich die Laser-Gun. Diese hat ebenfalls wie die Punch-Gun keine Munition, lediglich eine beschränkte Attacken-Anzahl pro Fight.

### 5.2 Test Tree 
(Leah Berner)

Der Test Tree für die Waffen im Spiel werden unter 4. Items/ Test Tree - buyable Things aufgeführt.

### 5.3 Balancing - Damage Werte + Upgrade Kosten 
(Marko Lapadatovic)+(Leah Berner)
![Waffen](https://user-images.githubusercontent.com/100098226/180418027-d51aad5a-9f5e-4ada-b2df-0f1a9393332d.PNG)

**1 Upgrade = 50 Cybucks**

## 6.Augmentationen 
(Leah Berner)
### 6.1 Test Flow Diagramm 
(Leah Berner)

![Augmentation](https://user-images.githubusercontent.com/100098226/178141358-e2042ccb-54d8-41e8-8b84-d47e3409bf91.PNG)

Wenn der Spieler genug Geld besitzt, kann er sich beim Dealer eine oder gleich mehrere Augmentationen kaufen und somit seine Verteidigung in Kämpfen erhöhen. Wenn der Spieler nicht genug Geld besitzt, muss er gegen Gegner kämpfen und den Kampf gewinnen, um als Belohnung mehr Geld zu erhalten. Der Test endet, wenn der Spieler im Besitz von allen (sechs) kaufbaren Augmentationen ist und diese im Gameplay sichtbar und im Kampf funktionsfähig sind.

### 6.2 Test Tree 
(Leah Berner)

![Player](https://user-images.githubusercontent.com/100098226/178312919-06758113-276d-4471-8b70-6cf463df2b0b.PNG)

Die Spielerfigur „Reese Carver“ kann sowohl optisch als Man als auch als Frau auftreten. Beide Körper lassen sich gleichermaßen augmentieren, beginnend mit dem linken Arm und endend mit dem rechten Auge. Nach jedem verlorenen Kampf beginnt der Spieler in dem jeweils anderen Körper erneut und verliert alle bereits erworbenen Augmentationen.

### 6.3 Balancing - Defense Werte + Kosten 
(Marko Lapadatovic)+(Leah Berner)

![Augmentationen](https://user-images.githubusercontent.com/100098226/180418521-929312a4-2858-45eb-bb86-38427145d567.PNG)

**1 Augmentation = 90 Cybucks**

## 7. UI 
(Marko Lapadatovic)
### 7.1 UI Fragebogen:
Sway-Seite: https://sway.office.com/CUeX3ULMdT8QzwAg?ref=Link

Fragebogen: https://forms.office.com/r/Z100NWHJgQ

Ergebnisse: [UI Ergebnisse.pdf](https://github.com/infomediadesign/projektarbeit-ii-team-1/files/9167665/UI.Ergebnisse.pdf)

### 7.2 Auswertung

**Optik:**

Positiv:
* Die Tester waren weitgehen zufrieden mit der Optik des User Interfaces

Verbesserungsbedürftig:
* Die Farben des User Interfaces 

**Menüführung:**

Positiv:
* Die Tester waren sehr zufrieden mit dem Aufbau des User Interfaces und wie durch das Menü navigiert wird.

Verbesserungsbedürftig:
* Potenziell mehr Einstellungsmöglichkeiten, um das Spielerlebnis individueller zu konfigurieren

**Skill Tree:**

Positiv:
* Die Tester waren sehr zufrieden mit der Übersichtlichkeit der Skills und deren Anordnung

Verbesserungsbedürftig:
* Potenziell weitere Skills, die zum Setting passen oder dem Setting entsprechend hervorstehen

**Fight Screen:**

Positiv:
* Die Tester waren weitgehend zufrieden mit dem Fight Screen

Verbesserungsbedürftig:
* Die Farbwahl der UI Elemente anpassen und diverse Farbkombinationen testen

-> Der Gesamteindruck zum User Interface ist größtenteils positiv, jedoch gibt es Verbesserungsraum im Bereich der Farbgebung der UI Elemente 

### 7.3 Test Flow Diagramm - UI und Einstellungen 
(Marko Lapadatovic)
![UI und Einstellungen](https://user-images.githubusercontent.com/100348179/178763187-205b14b9-b52b-4713-9d55-9c2e85b34107.png)

Der Test beginnt mit dem Starten des Spiels, welcher unmittelbar zum Home-Screen führt. Von da aus ist der Spieler in der Lage, zu den Optionen zu navigieren, um dort die Lautstärke der Musik, der Soundeffekte (SFX) und die Helligkeit des Spiels auf einer Skala von 0 – 100 anzupassen. Ebenfalls kann der Vollbildmodus ein oder ausgeschaltet werden. Navigiert der Spieler zurück zum Home-Screen, kann er sich nun auch die Credits aufrufen, um sich die Namen der an der Entwicklung des Spiels beteiligten anzusehen. Verlässt der Spieler die Credits, landet er wieder auf dem Home-Screen, wo er auch eine Spielrunde starten kann. Im Spiel angekommen kann er auf weitere Interfaces zugreifen wie das Spielerinventar dem Spieler Skill Tree, dem Shop Screen durch Besuch bei einem Händler und dem Fight Screen, welcher erst durch einen initiierten Kampf zugänglich ist. Im Fight Screen kann nun auf die Angriffsmöglichkeiten zugegriffen werden, auf die Flucht Option und auf das Spielerinventar. Wird der Kampf gewonnen oder verloren, bringt den Spieler wieder zum Roaming Screen, von wo er dann zugriff auf das Spielmenü und somit auch wieder Zugriff auf die Einstellungen hat. Der Test endet, wenn der Spieler erfolgreich eine Einstellungen ändern konnte, einen Namen der beteiligten Entwickler nennen kann, ein Item im Spiel gekauft hat, einen Kampf bestritten hat und am Ende das Spiel über die "Exit"-Option verlässt.

### 7.4 Test Tree - User Interface 
(Leah Berner)
![User Interface](https://user-images.githubusercontent.com/100098226/178312388-216b3ba9-6774-48ac-a303-864e3decbcfb.PNG)

Die Kamera ist im Spiel auf den Spieler fokussiert. Dies sieht man im Game Screen, der sich stetig mit dem Spieler mitbewegt, welcher sich in der Mitte des Screens bewegt. In der oberen linken Ecke ist eine Anzeige sichtbar mit Informationen über die Geldmenge im Besitz des Spielers und das Level, in dem sich der Spieler gerade befindet. Der Battle Screen besteht aus einem Bild, in dem der Spieler und der Gegner eine feste Position besitzen. In den Ecken ist jeweils die Lebensanzeige zu sehen und am unteren Screen-Rand sind Buttens für die verschiedenen Attacken und dem Inventar, zwischen denen der Spieler wählen kann. Es existieren zwei verschiedene Shop Screens. In einem Shop lassen sich Items kaufen und in dem anderen Shop werden Augmentationen und Waffen-Upgrades verkauft. Der Skill Tree dient nur als Information für den Spieler, in dem er die Vorteile für jede Augmentation einsehen kann, unabhängig davon, ob diese bereits in seinem Besitz ist oder nicht.

### 7.5 Test Tree - Options 
(Leah Berner)
![Options](https://user-images.githubusercontent.com/100098226/178312362-049ef659-61d7-4848-9114-3abb8a9ea3ff.PNG)

In den Optionen lässt sich der Grad der Helligkeit und beim Sound die Lautstärke der Musik und der Soundeffekte einstellen. Außerdem kann der Spieler zwischen Fullscreen und dem Fenstermodus wählen.

### 7.6 paarweise kombinatorische Tabelle - Einstellungen 
(Marko Lapadatovic)
![Options Paar-Tabelle](https://user-images.githubusercontent.com/100098226/178141665-61a0bce8-9796-41a6-9f08-d6787cc7774c.PNG)

## 8. Tutorial-Level 
(Marko Lapadatovic)
### 8.1 Tutorial-Level Fragebogen:

## 9. Prototyp 
### 9.1 Test Flow Diagramm - Steuerung 
(Leah Berner)
![Steuerung](https://user-images.githubusercontent.com/100098226/178771850-ec815521-04f8-42ad-8d4c-3f1136d99656.PNG)

Der Test beginnt mit dem stehenden Spieler im Level. Mit W/A/S/D oder den Pfeiltasten kann sich der Spieler in alle Richtungen bewegen. Mit I kann der Spieler sein Inventar einsehen und mit C den Skill Tree. Mit E kann der Spieler sowohl mit NPCs interagieren als auch Collectibles einsammeln. Ebenfalls lassen sich Dialoge mit dem Wiederholten drücken von E überspringen. Außerdem wird der Spieler vor jedem Kampf gefragt, ob er kämpfen oder fliehen möchte. Hier kann er eine der Optionen auswählen und diese mit E bestätigen. Im Kampf kann der Spieler sowohl in seinem Inventar, also auch zwischen den verschiedenen Attacken mit W/A/S/D oder den Pfeiltasten navigieren und jeweils mit E bestätigen. Wenn der Spieler verliert, bestätigt er im Busted-Screen, dass er das Spiel von vorne beginnen wird mit Enter. Wenn der Spieler den Kampf gewonnen hat, muss er seinen Sieg im Victory-Screen ebenfalls mit Enter bestätigen, um wieder im Level zu landen. Mit ESC pausiert der Spieler das Spiel und gelangt in das Menü, in welchem er in den Einstellungen verschiedene Optionen ändern und diese Mit Enter bestätigen kann. Der Test endet, nachdem der Spieler alle Steuerungsmöglichkeiten in verschiedenen Spielsituationen getestet hat und wieder im Level steht. 

### 9.2 Test Flow Diagramm - Inventar 
(Marko Lapadatovic)
![Inventar](https://user-images.githubusercontent.com/100348179/178980522-f7334ac1-59c9-4a32-af90-29382cc73e9a.png)

Der Test beginnt, wenn der Spieler innerhalb des Spiels die „I“-Taste drückt und sein leeres Inventar damit öffnet. Das Inventar ist leer, weil der Spieler keine Munition aufgesammelt hat oder kein Item gekauft hat. Um Ersteres zu erlangen, muss er Munition im Level, in dem er sich befindet, finden und aufsammeln. Um Zweiteres zu erlangen, muss er sich zu einem Barkeeper NPC begeben und dort mit der In-Game-Währung „CyBucks“ ein Item kaufen. Der Test endet, wenn der Spieler Munition gefunden hat und ein Item erwerben konnte und mit der „ESC“-Taste das Inventar wieder verlässt.

### 9.3 Test Flow Diagramm - Game Path gesamtes Spiel 
(Marko Lapadatovic)
![Game Path Komplett](https://user-images.githubusercontent.com/100348179/178769127-a961048e-bc69-4699-ac85-1f477dc74db4.png)

Der Test beginnt, wenn der Spieler das Spiel startet und eine Spielrunde initiiert. Dabei muss er das Tutorial Level durchlaufen, um anschließend in das erste Level, dem „Floor 1“ zu gelangen. Durch Erkundung und bestreiten von Kämpfen kann der Spieler nun entweder gegen den zwischen Boss von „Floor 1“ kämpfen oder durch das Sammeln der entsprechenden Collectibles den Pfad zum VIP-Room freischalten, um so dann zum nächsten Level, dem „Rooftop“ zu gelangen. Dort angekommen muss der Spieler durch Kämpfe an weiteren Gegnern vorbei und sich dem letzten Boss dem „Gang Boss“ entgegenstellen. Wird dieser besiegt, erfährt der Spieler den letzten Teil der Spielgeschichte und wird anschließen zu den Credits geführt. Nach Abschluss oder verlassen der Credits landet der Spieler wieder im Home-Screen. Der Test endet, wenn der Spieler das Spiel einmal bis zu den Credits durchgespielt hat.

### 9.4 paarweise kombinatorische Tabelle - Tastenkombinationen 
(Marko Lapadatovic)

![Tastenkombination Paar Tabelle](https://user-images.githubusercontent.com/100348179/178779301-97dcb802-4342-42b6-bca0-4655bd4d4d5c.PNG)

## 10. Story + Dialoge 
(Marko Lapadatovic)
### 10.1 Fragebogen Story + Dialoge mit Auswertung:

## 11. Kampfsystem 
(Marko Lapadatovic)+(Leah Berner)
### 11.1 Test Flow Diagramm - Kampfsystem 
(Marko Lapadatovic)

![Kampfsystem](https://user-images.githubusercontent.com/100348179/180026050-384045de-f2da-4275-bf54-809c02f58e57.png)

Der Test beginnt, wenn der Spieler in einen Kampf mit einem entsprechenden NPC gerät. Der Spieler landet im Kampf Screen, indem er den Spielercharakter und gegenüber den NPC sieht. Des Weiteren sind die verschiedenen Angriffsmöglichkeiten zu sehen sowie die Inventaroption und die „Flee“-Option. Der Spieler kann nun eine Attacke auswählen, mit der er angreift oder er wählt ein Item aus, welches er vorher einsetzen möchte. Nun wird der Schaden der Attacke dem Leben des NPC abgezogen. Nach der Schadensverrechnung ist der NPC mit Angreifen an der Reihe. Hierbei findet die Auswahl der Attacken in einer vordefinierten Reihenfolge statt. Wird dem Spieler das Schaden der NPC Attacke verrechnet, endet der Zug des NPC und der Spieler ist wieder am Zug. Der Test endet, wenn der Spieler einen Kampf bestreitet, dabei mindestens eine Attacke auswählt, ein Item einsetzt und Schaden vom NPC erhält unabhängig davon, ob der Kampf gewonnen oder verloren wird.

### 11.2 Test Flow Diagramm - Kampf 
(Leah Berner)

![Flow Diagramm Kampf allgemein](https://user-images.githubusercontent.com/100098226/178141473-0dbe511d-274d-4a78-924a-ded4ec2289c1.png)

Ausgangssituation für den Test: der Spieler ist am Leben
Wenn der Spieler mit einem Gegner interagiert, soll er noch die Möglichkeit haben zu fliehen, bevor er sich auf einen Kampf einlässt. Von hier aus existieren nur noch zwei Möglichkeiten: Der Spieler gewinnt den Kampf oder er verliert und fliegt auf.

### 11.3 Test Flow Diagramm - Offense Mechanik 
(Marko Lapadatovic)+(Leah Berner)

![Offense Mechanik Flow Diagramm](https://user-images.githubusercontent.com/100098226/178141475-9b8817ea-cc4e-4488-8dbf-c369ab8b2bde.png)

Nachdem sich der Spieler für einen Kampf mit dem Gegner entschieden hat, statt zu fliehen, wird in den Fightscreen gewechselt. Hier beginnt nun der Kampf. Der Spieler darf als erster angreifen und hat dabei eine Auswahl zwischen verschiedenen Angriffen, von denen er eine wählen kann. Alternativ kann sich der Spieler auch zunächst ein Item aus seinem Inventar aussuchen. Dies kann entweder Heal für sich selber oder ein weiteres Objekt sein, mit dem der Gegner angegriffen werden kann. Da der Griff ins Inventar als zusätzliche Bonusaktion gewertet wird, kann der Spieler anschließend noch mit einer normalen Attacke angreifen. Anschließend sollte sich der HP Wert des Gegners gemäß des Angriffs ändern. Nun ist der Gegner an der Reihe. Test zu Ende

### 11.4 Test Flow Diagramm - Offenseberechnung Player 
(Marko Lapadatovic)+(Leah Berner)

![Offensberechnung Player](https://user-images.githubusercontent.com/100098226/178141478-1b6a74d7-88c6-4a56-9579-60ef244705a8.png)

Der Test beginnt ab dem Punkt, an dem der Spieler im Kampf vor der Wahl steht, welche Attacke er gleich ausführen möchte oder ob er ein Item aus dem Inventar nutzen möchte. Dort steht ihm die Wahl zwischen einer Bombe, die den Gegner für eine Runde aussetzen lässt („stunned“), Heal oder eine zusätzliche Attacke, die dem Gegner Schaden einbringt. Nachdem der Spieler nun ein Item eingesetzt hat, ist ihm noch eine Attacke offen. Die Attacke kann der Spieler auch auswählen, wenn er sich gegen ein Item entschieden hat. Er hat eine Wahl zwischen maximal vier Attacken, die unterschiedlich viel Schaden machen. Jede Attacke hat pro Kampf eine festgelegte Einsatz-Anzahl. Somit muss sich der Spieler seine Angriffe und ihre Kombinationen gut überlegen. Nach der Attacke ändert sich der HP Wert des Gegners gemäß des Angriffs auf ihn. Jetzt ist der Gegner mit seiner Attacke an der Reihe.

### 11.5 Test Flow Diagramm - Offenseberechnung Enemie 
(Marko Lapadatovic)+(Leah Berner)

![Offensberechnung Enemie](https://user-images.githubusercontent.com/100098226/178141480-6f5d373c-01f0-4afd-98b4-9ded6584a848.png)

Der Angriff des Gegners besteht immer nur aus einer einer Attacke aus einer Auswahl von insgesamt drei Attacken. Diese laufen in einer zuvor bestimmten Reihenfolge ab. Wenn der Gegner nun eine Attacke auf den Spieler ausgeübt hat, erhält dieser den Schadenswert des Angriffs abzüglich seines eigenen Verteidigungswertes. Dieser Verteidigungswert wird vom Grad der Augmentation bestimmt. Je mehr Augmentationen der Spieler an sich trägt, desto höher wird seine Verteidigung.
Beispiel: Angriff = 20		Verteidigung: 8 		Schaden: Angriff – Verteidigung = 20 – 8 = 12
Anschließend darf der Spieler den Gegner angreifen. Dieser rundenbasierte Kampf läuft so lange weiter, bis entweder der Spieler oder der NPC kein Leben mehr und somit verloren hat.

### 11.6 Test Tree - Battle 
(Leah Berner)

![battle](https://user-images.githubusercontent.com/100098226/178312452-355aa196-04a5-490a-95d4-7e90da543358.PNG)

Im Battle kann sich der Spieler zunächst entscheiden ob er fliehen oder kämpfen möchte. Im Kampf kann er entscheiden, ob er den Gegner direkt mit einer Waffe attackieren möchte oder zuerst im Inventar Heal nehmen möchte. Falls im Besitz, kann als Zusatzattacke de Frisbee oder die Bombe aus dem Inventar auf den Gegner geworfen werden. Anschließend hat er noch die Wahl zwischen seinen Attacken. Nun ist der Spieler mit seinem Angriff fertig und der Gegner ist an der Reihe, sofern dieser noch am Leben ist.

### 11.7 paarweise kombinatorische Tabelle - Kampf aus Player Perspektive 
(Marko Lapadatovic)

![Kampf Player Paar Tabelle](https://user-images.githubusercontent.com/100348179/179215006-e5fac081-f1a9-4ed8-a7b4-3965d41fa8f7.PNG)

### 11.8 Balancing - Belohnungen für gewonnene Kämpfe 
(Leah Berner)

![Belohnungen für gewonnene Fights](https://user-images.githubusercontent.com/100098226/180418920-8ec64d96-3da4-4f2d-a976-66c6316244f7.PNG)

### 11.9 Balancing - NPC Damage Werte & Health Werte 
(Marko Lapadatovic)+(Leah Berner)

![Kampfsystem - Gegner Angriffe](https://user-images.githubusercontent.com/100098226/180419276-49bc6533-08de-4411-b315-62f2a7432212.PNG)

![Kampfsystem - Leben der Gegner](https://user-images.githubusercontent.com/100098226/180419305-c8d842af-964d-46e8-aa75-abe204422e44.PNG)

### 11.10 Exceltabelle mit Testdurchläufen 
(Marko Lapadatovic)+(Leah Berner)

Exceltabelle: [Kampfbalancing.xlsx](https://github.com/infomediadesign/projektarbeit-ii-team-1/files/9167739/Kampfbalancing.xlsx)

hier wurden mit verschiedenen Testdurchläufen sämtliche Kämpfe im Spiel simuliert und hinsichtlich:
* HP-Wert des Spielers & der Gegner
* Schadenswerte der Angriffe des Spielers & der Gegner
* Möglichkeiten der Angriffe
* Heal-Wert
* Kosten von Items, Augmentationen und Waffen-Upgrades 
getestet und entsprechend gebalanced.

Die dunkel eingerahmten Tests beinhalten die final gebalancten Werte. 
Ziel war es, dass der Spieler den Türsteher im ersten Level erst mit 2 Augmentationen besiegen kann. Der Boss am Ende des Rooftop-Leves soll erst ab 5 Augmentationen zu bewältigen sein. 
Wenn der Spieler versucht mit weniger Defens gegen den jeweiligen Level-Boss zu kämpfen wird ihm das Geld für benötigtes Heal ausgehen und er verliert.