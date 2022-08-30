# Arbeitsprozessbericht

## April

### Früher April (4.04.- 14.04.)

**Generell:**
* Ideenfindung für Features / Setting / Vision Statement (Brainstorming) [~3h]

### Gesamter April (4.04. - 30.04.)

**Generell:**
* Vorbereitung auf den ersten Pitch [~2h]
* Dokumentation (17.05.) [~1h]

**Code:**
* Recherche zu Shadern und Lighting-FX für die Raylib (25.04.) [~3h]
* Recherche zu Raylib-Funktionen [~1h]

**Musik:**
* Recherche zu DAWs (z.B. Ableton-Tutorials, Einarbeiten in Cubase) [~4h]
* Erzeugung von simplen Tracks und Beats, um sich an das Musikgenre der Wahl (irgendwas zwischen 80er-Disco und Synthwave) heranzutasten (Fehlende Erfahrung) [~5h]
![](https://cdn.discordapp.com/attachments/259449578934370305/981875137693491250/unknown.png)

### April Recap

Über den April war ich sehr mit dem Portfolio für das Modul Programmierung I beschäftigt. Die Zeit, die ich für das Projekt erübrigen konnte, nutze ich vor Allem für die Recherche zu meinen Aufgaben.

## Mai

### Früher Mai (01.05. - 16.05.)

**Code:**
* Einarbeiten in CLion (Über den gesamten Zeitraum) [~2h]
* Auseinandersetzen mit dem Raylibstarter-Template (16.05.) [~1h]
* Grobe graphische Ausarbeitung, um ein besseres Verständnis und eine Übersicht für das Template zu schaffen (16.05.) [~1h]
![](https://cdn.discordapp.com/attachments/960532532917596180/975758262546874408/unknown.png)
* Grobplanung der Player-Klasse (Mein Aufgabenbereich) (16.05.) [~1h]

**Musik:**
* Übungen in Ableton (Komposition kleinerer Loops) (06.05.) [~2h]
* Intensives Auseinandersetzen mit Cubase (Komposition eines Test-Tracks, Recherche zu möglichen Workflows) (13.05.) [~6h]

### Später Mai (17.05. - 31.05.)

**Code:**
* Codeübungen, um mit Funktionen der Raylib und der IDE vertrauter zu werden (21.05., 30.05.) [~4h]
* Erster Entwurf und grobe graphische Ausarbeitung einer neuen Klassenstruktur für Szenen, Diskussion mit dem Team (23.05.) [~2h]
![](https://cdn.discordapp.com/attachments/960532532917596180/978288508684894288/unknown.png)
* Erster Entwurf für eine Klassenstruktur für NPCs und Player. Die Prop-Klasse steht hierbei für interaktive Items, z.B. Türen, die Actor-Klasse steht für NPCs, die restlichen beiden Klassen sind relativ selbsterklärend. Geplant ist, dass jede dieser Klassen instanzierbar sein soll. Der Grund für diese Klassenstruktur ist folgender: Für Props werden die wenigsten Attribute und Methoden benötigt, denn sie müssen im Gegensatz zu Actors bspw. nicht animiert sein, kein Geld besitzen und keine Blickrichtung haben. Einige Attribute wie den Namen, die Position und Kollisionsboxen können sie ihren Kindklassen durchaus vererben. Ein Enemy ist im Grunde nur ein NPC mit Kampfanimationen und Kampfwerten und einem etwas anderen Verhalten bei Interaktion. Der Spieler funktioniert in Sachen Kollisionsbox oder Animation exakt wie ein NPC und fügt einige Funktionen wie beispielsweise Bewegung und Interaktion mit NPCs hinzu. (29.05.) [~3h]
![](https://cdn.discordapp.com/attachments/960532532917596180/980469544269262908/unknown.png)

**Musik:**
* Weiteres Üben mit Cubase [~2h]

### Mai Recap

Im Mai habe ich weniger programmiert, als mir eigentlich lieb war. Ich fand es schwer, erste Features einzubauen, nicht weil sie schwer zu programmieren waren, sondern weil ich nicht wusste, wo und wie genau ich anfangen sollte. Stattdessen habe ich etwas präzisere Entwürfe für das Projekt erstellt und mich etwas mehr mit Sound-Design auseinandergesetzt, da ich noch etwas unsicher war, welche DAW ich für dieses Projekt benutzen sollte. Letztendlich entschied ich mich für Ableton Live, da ich mich damit besser auskenne, der Workflow mir besser gefällt und ich bei Schwierigkeiten im Studiengang Unterstützung finde (Markus). Außerdem haben mir meine Diagramme bewiesen, dass es die richtige Entscheidung war, nicht Art & Design als Studienschwerpunkt zu wählen

## Juni

### Früher Juni

**Code:**
* Erste Implementierung der Klassenstruktur für Actors im Testbranch, Implementierung einzelner Methoden, z.B. player.move(). (05.06.) [~2h]
* Beginn der Implementierung von Interaktionen mit NPCs (13.06.) [~2h]
* Vorerst Fertigstellung der Interaktionen mit NPCs, Commit und Push auf den Test-Branch, Aktualisierung der GitHub-Issues. Für das Interaktionssystem wurde außerdem ein Test zur Visualisierung programmiert. Das System konnte noch nicht vollständig implementiert werden, da bspw. das Dialogsystem, mit dem es verknüpft wird, noch nicht implementiert wurde. (15.06.) [~3h]

**Musik:**
* [Einarbeiten in Sidechain Compression (Ducker) und EQ, Komposition eines Übungs-Loops](https://youtu.be/sB8Uudxb_zU) (03.06.) [~4h]
* Verbesserung des erstellten Übungsprojekts, Einarbeiten in automatisierte Filter (04.06.) [~1h]

### Später Juni

**Code:**
* Erstellen eines Klassendiagramms mit einigen Implementierungsdetails für eindeutige Kommunikation und besseres Verständnis der Klassen und ihren Beziehungen. Weiter oben wurde die Actor-Klassenfamilie bereits erläutert. Die Familie der MenuScenes hat ihren Ursprung in folgender Überlegung: Die Basisklasse enthält den Code für die Steuerung in Menüs, z.B. die Navigation zwischen Buttons, et cetera. Dieser Code kann dann in sämtlichen Kindklassen der MenuScenes wiederverwendet werden. (17.06.) [~3h]
![](https://cdn.discordapp.com/attachments/259449578934370305/988863168740728842/unknown.png)
* Überarbeitung des Interaktionssystems. Dieses bedient sich nun einer simplen Kollisionsabfrage mit der Interaktionsbox des Spielers, die sich vor ihm befindet und sich abhängig von seiner Blickrichtung dreht, und der Hit- bzw. Kollisionsbox der NPCs. Zuvor hatten NPCs einen Interaktionsradius, in dem der Spieler unabhängig von seiner Blickrichtung mit ihnen interagieren konnte. Dieses System war unintuitiv und optisch nicht ansprechend, weshalb es verworfen wurde. (25.06.2022) [~1h]
* Fast vollständige Implementierung von Charakteranimationen in Leveln, für die Fertigstellung muss eine Absprache mit den Artists bzgl. Vereinheitlichung der Spritesheets erfolgen, sprich bspw.: Spieler und NPCs haben Spritesheets, welche X mal Y Sprites enthalten. Für diese Funktion habe ich mich an einem Raylib-Beispiel orientiert und den Code an unsere Bedürfnisse angepasst. Diese Funktion kann außerdem für fast alle Animationen im Spiel adaptiert werden. (29.06.) [~3h]

**Musik:**
* Anfang der Komposition eines Tracks (21.06.) [~2h]

### Juni Recap

Im Juni habe ich einige Features fertigstellen können, allerdings wurde meine Arbeit dadurch beeinträchtigt, dass ich aus diversen Gründen fast der Einzige war, der am Spiel programmiert hat. So konnte ich beispielsweise die player.interact()-Funktion noch nicht final implementieren, weil die Level-Klasse, auf die ich sie anpassen musste, noch nicht implementiert war. Ich war gezwungen vergleichsweise autonom zu arbeiten, also beispielsweise zu bestimmen, an welchem Feature ich als nächstes arbeite und selbst Qualitätsmerkmale für diese Features bestimmen. Bis auf einige durchaus vielversprechende Übungen im frühen Juni habe ich Sound-Design etwas vernachlässigt, da es mir wichtiger war, den aufgebauten Rückstand unserer Gruppe in Sachen Programmierung auszugleichen.

## Juli

### Früher Juli

**Code:**
* Jede Methode, die mit Actors interagiert (bspw. player.interact und player.checkActorCollision) wurde aktualisiert, damit sie Smartpointer als Parameter akzeptieren, statt Objekte der Prop-Klasse und seiner Kinder. Dadurch können innerhalb dieser Methoden Werte des übergebenen Objekts per Referenz beeinflusst werden (05.07.) [~1h]
* Implementierung eines Kollisionssystems für Spieler mit NPCs. Lösung: Die Kollisionsbox des NPCs wird in seine Kanten aufgeteilt (die technisch gesehen als sehr, sehr dünne Rechtecke definiert werden). Kollidiert der Spieler mit einer Kante, wird er an seine letzte Position zurückgesetzt und die jeweilige Richtungstaste, beispielsweise "W", wenn der Spieler mit der unteren Kante kollidiert, wird durch ein Attribut der Player-Klasse gesperrt. Zuvor wurden die Bewegungstasten nicht gesperrt, sondern der Spieler wurde nur auf einer Koordinatenachse an die Kollisionskante zurückgesetzt (bspw. wurde nur die x-Achse angepasst, wenn der Spieler mit der linken Kante kollidierte). Diese Methode erlaubte Clipping, wenn zwei Bewegungstasten gleichzeitig gedrückt wurden, also wurde der Code verworfen und durch die oben genannte Methode ersetzt, die fehlerrobuster ist. (05.07.) [~3h]
* Erster Versuch ein Dialogsystem zu implementieren. Erster Lösungsansatz: Es wird eine Dialogmanager-Klasse implementiert. NPCs besitzen ein Attribut "dialogue", welches ein Vektor ist, der Strings beinhaltet. Jede Zelle dieses Vektors (also jeder String) beinhaltet eine Zeile des gesamten Dialogs des NPCs. Der Vektor stellt also die Gesamtheit aller Zeilen Dialog des NPCs dar. Im Programm sollte die auszugebende Zeile Zeichen für Zeichen in einen Char-Array geladen werden. Zunächst soll dieser Array unvollständig mit der Dialogzeile beladen werden und in weiteren Iterationen der Haupt-Update() Funktion immer mehr Zeichen enthalten, damit die Textzeile nicht sofort in seiner Gänze auf dem Bildschirm erscheint, sondern sich nach und nach "aufbaut". Die Größe des Char-Arrays wurde mithilfe einer Konstante auf 200 gesetzt, damit er genug Platz für eine Zeile Text bietet. Weiterhin wurde per Makro ein Zeichen definiert, das das Ende einer Zeile definierte. Vor Berechnung der Ausgabe wurde der Array mit diesem Zeichen gefüllt, um die Zeile zu "leeren". Ich verwarf jedoch die Idee, einen Char-Array zu verwenden, da mir während der Implementierung dieses Plans auffiel, dass mein Code bei Verwendung eines Strings statt eines Char-Arrays um viele Zeilen gekürzt werden könnte, zum Beispiel, weil man einen String sehr einfach dynamisch setzen kann. Momentan stehe ich jedoch vor einem anderen Problem, für das ich noch keine direkte Lösung parat habe (string subscript out of range). Sollte ich keine andere Lösung finden, werde ich zu meinem vorherigen Lösungsansatz zurückkehren und den String auf eine feste Länge setzen, da dieser zumindest in der Theorie funktioniert. (06.07.) [~4h] 
* Ich konnte das oben genannte Problem beim Dialogsystem lösen. Am wichtigsten war hierfür die Erkenntnis, dass Strings doch nicht wie gedacht absolut beliebig ihre Größe verändern können. Nachdem ich mich eine Zeit lang mit dem new-Operator und diversen Arten von Pointern auseinandergesetzt habe, beschloss ich, mich mehr in C++-Strings einzulesen. Dadurch habe ich begriffen, dass sich Strings und Vektoren in ihrer Funktion und ihren Methoden stark ähneln. Statt die Größe des Strings fest zu setzen, wie ich es mit einem Char-Array getan hätte, konnte ich einzelne Zeichen mit .push_back() zum Text hinzufügen, was es bspw. unnötig machte, den String jedes mal vollständig zu überschreiben, wenn ein neues Zeichen gesetzt wurde. Somit konnte ich fast alle meine Probleme bezüglich des Dialogsystems lösen und die Implementierung fast abschließen. Es folgt ein Code-Snippet der playDialogue()-Funktion, die sich innerhalb der Update()-Methode befindet und dadurch jeden Frame ausgeführt wird.
`	if (this->dialoguePlaying == true)
	{
        std::string lineToLoad = this->rawDialogue[this->lineCounter];

		// Closes dialogue when E is pressed while the final line is being displayed
		if (IsKeyPressed(KEY_E) && lineCounter == this->rawDialogue.size() - 1)		// Possible source for game crashing bugs
		{																			// (subscript out of range)
			this->stopDialogue();
		}
		// Scrolls through dialogue when E is pressed and it's not the final line (failsafe for preventing crashes)
		else if (IsKeyPressed(KEY_E) && lineCounter < this->rawDialogue.size() - 1)	// Possible source for game crashing bugs
		{																			// (subscript out of range)
			this->lineCounter++;
			this->charCounter = 0;
			this->lineToDraw.clear();
		}
		// Loads the next character of the currently active line if the line is not already fully loaded
		else if (charCounter < rawDialogue[lineCounter].size())						// Possible source for game crashing bugs
		{																			// (subscript out of range)

			this->lineToDraw.push_back(lineToLoad[this->charCounter]);
			charCounter++;
		}
	}`
Wie im Code kommentiert kann es zu Spielabstürzen kommen, wenn die Bedingungen der Verzweigungen nicht vorsichtig programmiert wurden, da leicht Zellen des Vektors rawDialogue bzw. des Strings lineToLoad angesprochen werden können, die nicht existieren. Bei diversen Tests hat mein Code keine Spielabstürze produziert, allerdings habe ich mir die kritischen Stellen dennoch mit Kommentaren markiert, um eine mögliche zukünftige Fehlersuche nach einem Spielabsturz zu erleichtern.(08.07.) [~2h]
* Visuelle Elemente wie z.B. ein Dialogfenster wurden hinzugefügt, wodurch das Dialogsystem fast alle eingeplanten Features beinhaltet. Lediglich beim Bestimmen der Schriftart gibt es Probleme, was jedoch mit etwas mehr Recherche zur Raylib sicherlich gelöst werden kann. (13.07.) [~3h]

**Musik:**
* Weitere Arbeit an dem begonnenen Track (08.07.) [~1,5h]
* Fortsetzung des begonnenen Tracks, das womöglich als Boss-Theme genutzt werden wird (13.07.) [~3h]

### Später Juli

**Code:**
* Implementierung von Idle-Animationen für NPCs und den Spieler, NPCs drehen sich jetzt bei Interaktion zum Spieler. Bei dieser Implementierung konnte ich sehr davon profitieren, dass ich meinen Code auf eine sehr wiederverwendbare Weise geschrieben habe. So konnte ich für die Idle-Animation des Spielers die actor.animate()-Funktion wiederverwenden und lediglich ein anderes Spritesheet einfügen. Außerdem konnte ich für das Drehen des NPCs die actor.turn()-Funktion wiederverwenden.

`void Actor::animate()
{
	// Reminder: framesCounter++ belongs in the Update()-Method of the classes
	// (Prevents animation from speeding up when multiple move-keys are pressed)
	if (this->framesCounter >= (60 / this->frameSpeed))
	{
		this->framesCounter = 0;
		this->currentFrame++;

		if (this->currentFrame > 3) this->currentFrame = 0;

		this->frameRec.x = (float)this->currentFrame * (float)this->spritesheet.width / 4;
	}
}` 

Bsp: die animate()-Funktion steuert lediglich das frameRec, also den Ausschnitt aus einem Spritesheet

`void Player::Draw()
{
    if (this->playIdle == false)
    {
        DrawTextureRec(this->spritesheet, this->frameRec, this->position, WHITE);
    }
    else
        DrawTextureRec(this->spritesheetIdle, this->frameRec, this->position, WHITE);
    // Debug-Boxes
    DrawRectangleLines(this->collisionBox.x, this->collisionBox.y, this->collisionBox.width, this->collisionBox.height,
                       GREEN);
    DrawRectangleLines(this->interactionBox.x, this->interactionBox.y, this->interactionBox.width, this->interactionBox.height,
                       BLUE);

    this->dialogueManager.drawDialogue();
}`

Bei player.Draw() muss also lediglich abgefragt werden, welches Spritesheet am Ende animiert und gerendert werden soll. Das funktioniert in erster Linie deshalb, weil die Spritesheets für die Idle- und Walk-Animationen die exakt gleiche Aufteilung und die gleichen Maße haben. (15.07.) [~2h]

* Aus privaten Gründen habe ich die Position des Lead-Programmers übernommen. Zunächst habe ich den aktuellen Arbeitsstand der Programmierer des Teams erfragt, um mir ein besseres Bild der aktuellen Lage zu verschaffen. Daraufhin erfolgte ein Meeting mit dem Project Lead, in welchem noch ausstehende Arbeitspakete und das weitere Vorgehen besprochen wurde. Die erarbeiteten Arbeitspakete wurden von mir in GitHub-Issues verpackt, welche beispielsweise auch die wichtigsten Informationen und Anforderungen zum jeweiligen Paket enthalten. Außerdem erfolgten angesichts unseres derzeitigen Rückstands im Projekt Überlegungen, welche Features möglicherweise gestrichen werden müssen, um ein stimmiges und in sich abgeschlossenes Endprodukt zu erhalten. (25. und 26.07.) [~7h]
* Die Arbeit am Battle-System wurde begonnen, erste Grafiken und Animationen wurden eingefügt. Außerdem kam die Idee für eine SceneManager-Klasse auf, die sämtliche Szenen verwaltet, Szenenübergänge koordiniert und über die die aktive Szene geupdatet und gerendert wird. Es wurde ein Meeting am 29.07. vereinbart, in dem ich unter Anderem diese Idee vorbringen werde. (27.07.) [~3h]
* Idle-Animationen und Animationen für Spielerangriffe in der BattleScene sind in Arbeit. Dabei haben sich in erster Linie zwei Probleme ergeben: Zum Einen enthalten die Spritesheets für Angriffe je nach Angriff unterschiedlich viele Sprites, zum Anderen gibt es für jeden Angriff unterschiedliche Verzögerungen, mit denen der angegriffene NPC auf den Angriff des Spielers reagiert. Gelöst habe ich diese Probleme, indem ich für die Kampfanimationsspritesheets ein Struct definiert habe. Dieses enthält das eigentliche Spritesheet, die Anzahl der Sprites des Spritesheets und die Verzögerung in Frames, nach denen die Animation abgespielt wird. Dadurch können alle relevanten Daten eines Spritesheets einfach automatisch abgerufen werden.
`struct CombatSheet
{
    Texture2D sheet; // The actual spritesheet
    int spriteCount; // Indicates how may sprites are on a spritesheet
    int delay;       // For attack-animations: Indicates how long the game will wait after starting an attack animation to play the reaction animation
};`
(28.07.) [~4h]
* Der Teil der Kampfanimationen, der zunächst für Testzwecke hardcoded war, wurde jetzt in seiner finalen Version implementiert. (29.07.) [~2h]
* Die Arbeit am Kernsystem für Kämpfe wurde begonnen. Ein Zugsystem für Kämpfe wurde implementiert. Mit einem boolean-Attribut der BattleScene-Klasse wird überprüft, ob der Spieler oder der Gegner am Zug ist. UI zum Auswählen verschiedener Angriffe wurde noch nicht implementiert, weshalb ein Angriff des Spielers hardcoded ist. Das Verhalten des Gegners wurde bereits implementiert. Mithilfe des eigentlich für die Animationen erstellten bool animationPlaying-Attributs kann dann überprüft werden, wann die Angriffsanimation zu ende ist, was ggf. den Zug beendet. Für die Fertigstellung der Kampf-Kernsysteme müssen zunächst die Item-Klassen implementiert werden, die momentan von einem Teamkollegen in Angriff genommen werden. (31.07.) [~4h]

### Juli Recap

Im Juli setzte ich meine Arbeit größtenteils auf ähnliche Weise wie im Juni fort, kurz: Relativ autonomes Arbeiten ohne viel Direction. Dies änderte sich allerdings, als mir gegen Ende Juli die Rolle und Verantwortung des Lead-Programmers auferlegt wurde. Dadurch, dass ich selbst die Zügel übernehmen musste, konnte ich so schnell wie sonst nie am Projekt arbeiten, weil ich für kleinere, aber dennoch kritische Entscheidungen nicht ständig mit dem Team Absprache halten musste. Aufgrund meines wesentlich gestiegenen Workloads durch die Lead-Position (und das Programmierung II Portfolio) war ich leider gezwungen, Prioritäten zu setzen und meine Pflichten als Sound-Artist weiter zu vernächlässigen.

## August

### Früher August

**Code:**
* Die Arbeit am Kampf-UI wurde begonnen. Funktionale Lebensbalken für Spieler und Gegner wurden implementiert. Wir haben 50 verschiedene Texturen für den Lebensbalken, welche alle möglichen Füllungsgrade widerspiegeln. Damit nicht in jedem Frame neue Texturen geladen werden müssen, habe ich eine UpdateHpBars()-Methode geschrieben, die nach jedem Angriff die HP-Balken beider Parteien aktualisiert. Beim Schreiben dieser Methode bin ich auf ein Problem gestoßen. Zunächst wird das prozentuale Leben beider Parteien ermittelt und durch mit 50 multipliziert, damit jedes Prozent einer der 50 Texturen zugewiesen werden kann. Für diese Zuweisung wollte ich mir allerdings zunächst einen switch(Prozentsatz)-Befehl verwenden, und dann für jede der 50 Texturen einen zugehörigen case implementieren. Beim Schreiben des dadurch extrem aufgeblähten Programms wurde mir allerdings wieder die Faustregel bewusst: Wenn man beim Programmieren das Bedürfnis hat, Code zu copy-pasten, schreibt man i.d.R. schlechten Code. Also verwarf ich diese Idee und implementierte das System auf folgende Weise:
`float playerPercentage = this->player->currentHP / this->player->maxHP;
    // Adjusts percentage: We have 50 different HP bar textures, so the percentage can't exceed 50
    playerPercentage = playerPercentage * 50;

    if (this->player->currentHP <= 0) {
        this->playerHpBar = LoadTexture("assets/graphics/ui/combat/hp0.png");
    }
    else
    {
        std::string directoryString = "assets/graphics/ui/combat/hp";
        std::string workingString = std::to_string((int) playerPercentage);

        for (int i = 0; i < workingString.size(); i++) {
            directoryString.push_back(workingString[i]);
        }
        directoryString.push_back('.');
        directoryString.push_back('p');
        directoryString.push_back('n');
        directoryString.push_back('g');

        this->playerHpBar = LoadTexture(directoryString.c_str());
    }`
Im Beispiel wird die Implementierung der HP-Leiste des Spielers gezeigt. Zunächst wird das prozentuale Leben des Spielers aus oben genannten Gründen ermittelt und mit 50 multipliziert. Hier wird ein float verwendet, um die Berechnungen möglichst genau zu halten. Danach folgt eine if-Verzweigung, die eine leere Leiste anzeigt, sobald sich das Leben des Spielers auf- oder unter Null befindet. Dies habe ich so implementiert, damit der darauf folgende Programmteil bei negativem Spielerleben nicht aufgerufen wird, da dies zu Fehlern führen würde. Der else-Teil des Programms ist der meiner Meinung nach interessanteste. Zunächst wird das Verzeichnis, in dem alle HP-Balken liegen, in einem String gespeichert und /hp wird an den Verzeichnisnamen angehängt. Dies hat folgenden Grund: Die Texturen für die Balken sind nach dem Schema "hp0.png"..."hp50.png" benannt, wobei hp0 einen leeren und hp50 einen vollen Balken abbilden. Im weiteren Verlauf des Programms kann der richtige Balken einfach auf folgende Weise geladen werden: In einem weiteren String wird der Prozentsatz (als String) gespeichert. Dabei erfolgt ein Typecast zu int, was bedeutet, dass bspw. nicht der Wert 48,876, sondern nur 48 gespeichert wird, was die Berechnungen zwar etwas unsauber macht, aber mit der Namenskonvention der HP-Balken übereinstimmt. In der folgenden for-Schleife werden alle Zeichen des Strings, der den Prozentsatz speichert, in neue Zellen des Ordnerverzeichnisses gespeichert, worin mit dem obigen Beispiel nun "assets/graphics/ui/combat/hp48" steht. Um den Prozess zu komplettieren wird nun die Dateiendung ".png" angefügt. Zum Schluss wird mithilfe dieses directory-Strings die richtige Datei (im Beispiel: "assets/graphics/ui/combat/hp48.png") für die Textur des HP-Balkens des Spielers  geladen. Ich bin mir nicht sicher, ob dieser Code bad practice ist, aber er funktioniert und ist wesentlich schlanker als das, was ich zuerst vorhatte. (01.08.) [~2h]
* Kurze Pair-Programming Sitzung mit einem Teammitglied. Mein Partner konnte von meinem etwas stärkeren Grundverständnis von C++ lernen, ich konnte vom besseren Umgang meines Partners mit der Raylib lernen und wir konnten gemeinsam ein Problem im Programm lösen (Texte können nun in von uns importierten Fonts gerendert werden) (06.08.) [~1h]
* Ausbau der Menüsteuerung für Kämpfe. Ich konnte mich bei der Implementierung am Code eines Teammitglieds für das Hauptmenü orientieren. (07.08.) [~2h]
* Ein zuvor von mir vereinbartes Meeting wurde abgehalten. Daran nahmen der fürs Level verantwortliche Programmierer unserer Gruppe, der Lead-Programmer einer anderen Gruppe und ich teil. Sinn des Meetings war, mithilfe unseres Kommilitonen den Aufbau des Levels mit JSON auf die Beine zu stellen, da wir in diesem Bereich bisher kaum Fortschritte verzeichnen konnten, was angesichts der Deadline für das Projekt extrem kritisch ist. Das Meeting dauerte etwa eine Stunde und half uns nur begrenzt weiter. Nach dem Meeting arbeiteten mein Teammitglied und ich zusammen an möglichen Lösungen. (08.08.) [~3h]
* Längere Pair-Programming Sitzung mit einem Teammitglied. Zusammen konnten wir unsere Button-Klasse von Grund auf überarbeiten und das Hauptmenü fertigstellen. Die Button-Klasse verfügt nun ähnlich wie viele andere Klassen über eine eigene Draw-Methode, was das Zeichnen der Knöpfe wesentlich einheitlicher und einfacher gestaltet. Weiterhin wurden mehr Zustände zu den Buttons hinzugefügt. Zusätzlich zu "ausgewählt" und "nicht ausgewählt" kann ein Button jetzt "blockiert" sein. Dies kann z.B. dafür verwendet werden, wenn der Spieler im Kampf einen Angriff aus diversen Gründen nicht ausführen kann. Außerdem sind Button-Objekte nun durch ihren Konstruktor wesentlich einfacher konfigurierbar und können in Sachen wie Farbe und Schriftgröße angepasst werden. Zuletzt konnte ich im Dialog- und Kampfsystem eine Methode meines Partners wiederverwenden, mit der Text zentriert werden kann. (12.08.) [~3h]
* Mithilfe der neuen Button-Klasse konnte ich große Teile des Kampf-UIs bzw. der Menüsteuerung fertigstellen. Dank zuvor von mir programmierten Methoden war es ein Leichtes, den neuen Buttons ihre Funktionen zuzuweisen. (14.08) [~4h]
* Die von einem Teammitglied vorbereiteten Item-Klassen wurden angepasst, der Rest der Kernfunktionen des Kampfsystems und die restlichen Menüs wurden implementiert. Damit ist das Kampfsystem offiziell feature-complete und benötigt lediglich in Sachen Animation und ggf. UI kleinere Anpassungen. (15.08.) [~5h]

* Die Arbeit an einem Szenenmanagement-Systems innerhalb der main.cpp wurde begonnen, um den Szenenwechsel und das Verhalten innerhalb von Szenen zu vereinheitlichen. Dafür wurde folgender Ansatz gewählt:
Es wurde ein Shared-Pointer "activeScene" vom Typ "Scene" (unserer Szenen-Basisklasse) deklariert, der immer auf die aktuelle Szene zeigt, in der man sich befindet. Bei dieser Szene kann es sich bspw. um das Hauptmenü, aber auch um ein Level handeln. In der main()-Funktion wird dann jedes Frame das Update- und Draw-Verhalten der aktiven Szene abgerufen. Weiterhin gibt es einen Pointer "activeLevel". Dieser zeigt immer auf das Level, in dem sich der Spieler gerade befindet, zum Einen, damit die Draw-Methode des Levels abgerufen werden kann, um es bspw. hinter einem Menü als Hintergrund zu zeichnen, zum Anderen, damit man ohne Probleme nach dem Schließen eines Menüs ins richtige Level zurückgeleitet wird. 
Das System selbst besteht aus drei Teilen: Dem Abschnitt für Szenenübergänge, dem Abschnitt für Szenen-Updates und dem Abschitt für das Zeichnen von Szenen. Szenen bestimmen bspw. anhand von Input selbst, wann sie gewechselt werden sollen. Mithilfe eines If-Statements wird der Zeitpunkt im Abschnitt für Szenenübergänge kontrolliert und mit einem Enum wird in einer Switch-Anweisung bestimmt, zu welcher Szene gewechselt werden soll. In jedem Case dieser Switch-Anweisung befindet sich Initialisierungscode der jeweiligen Szene. Bei den meisten Menüs wird bspw. ein neues Menü-Objekt instanziiert, auf das activeScene zeigt. Wird das Menü verlassen, wird es automatisch gelöscht (Shared-Pointer sind toll!).
Für den Update- und Draw-Abschnitt den Szenenmanagers wird lediglich auf die Update- bzw. Draw-Methode der aktuellen Szene verwiesen und ggf. wird das aktive Level im Hintergrund gezeichnet. (17.08.) [~3h]
* Gegner-Aggro wurde implementiert, indem der Spieler nun gezwungenermaßen mit Gegnern interagiert, wenn er eine bestimmte Distanz zu ihnen unterschreitet. Außerdem wurde die Arbeit an Shops begonnen, indem der Barkeeper-NPC implementiert wurde. (18.08.) [~2h]
* In einer Pair-Programming Sitzung mit unserem Level-Programmer konnte signifikanter Fortschritt an dem Tilemap-System erzielt werden, allerdings wurde noch keine funktionierende Lösung erarbeitet. Um mögliche Fehlerquellen zu diskutieren und eliminieren wurde von mir ein Treffen mit dem Level-Programmer, einem unserer Artists und mir vereinbart. Außerdem bin ich mit einem Teammitglied das neue Szenenmanagementsystem und seine Funktionsweise durchgegangen. (19.08.) [~5h]
* Die aktuellen Probleme mit dem Level wurden im Team ausdiskutiert und es wird an einer Lösung gearbeitet. Weiterhin konnte ich mithilfe von gesammelten Erfahrungen mit dem Kampf-UI und unseren Buttons unsere Shops fast vollständig implementieren. (HIER BITTE CODEBEISPIEL VON ShopBarkeeper.cpp EINFÜGEN) Um den Itemvorrat des Barkeepers und den Preis der Items dynamisch anzeigen zu können, wurden alle Buttons mithilfe der frisch von mir entdeckten Funktion std::string.append() aus ihren Einzelteilen zusammengesetzt. (20.08.) [~5h]
* Unterstützen von Teammitgliedern bei Problemen im Code, z.B. bei der Inventory- und Skilltree-Klasse. Außerdem habe ich ein weiteres Teammitglied beim Einarbeiten in das Szenenmanagementsystem unterstützt. Weiterhin wurden einige kleine Bugfixes vorgenommen. (30.08.) [~3h]