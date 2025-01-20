## 10.1. Evaluationsplan

**Aktueller Status im Projektablauf:**
- Die Evaluation wurde nach dem Conceptual Design und der Erstellung der Benutzungsoberfläche durchgeführt.

**Methode:**
- **Cognitive Walkthrough** nach Polson, Lewis (1992). Diese Methode wurde ausgewählt, um mögliche Probleme mit der Usability des Systems zu prüfen und ob das UI den Anforderungen und der Aufgabenunterstützung gerecht wird.
- **Concurrent Think Aloud**: Zusammen mit der Durchführung des Walkthroughs wird diese Methode benutzt, um die Benutzerfreundlichkeit des Systems zu überprüfen, sowie Usability-Probleme aufzuspüren und diese hinsichtlich der faktischen kognitiven Prozesse von realen Benutzern interpretieren zu können.

**Aufgaben:**
- Das Use Szenario, die definierten Conceptual Models und die Benutzungsschnittstelle werden genutzt, um das Walkthrough durchzuführen. Es soll das **action sequence** mit der Benutzungsschnittstelle durchzugehen und die Response des Systems dokumentiert.

**Benutzer:**
- Es wird der Persona Julian Meyer für die Durchführung der Evaluation genutzt. Außerdem wird ein Proband gebeten, der ein ähnliches Profil als der Persona Julian Meyer, ihr Gedanken für jede **action** und **response** des Systems in der Rolle der Persona Julian Meyer zu verbalisieren.
- Anhang: [Julian Meyer Persona](https://github.com/juliatretjakov/EPWS2223NguyenTretjakovNguyen/wiki/3.-Benutzermodellierung#persona-4)

**Beschreibung des Tests:**
- Der Test wurde in 3 Stunden vor Ort durchgeführt. Der Proband und der Moderator sitzen zusammen in einem Raum, der Moderator zeigt dann die Benutzungsschnittstelle in einem vermuteten Ablauf an (wird aus dem User Szenario Julian Meyer abgeleitet) und der Proband wertet das UI und die Rückmeldung des Systems aus und hilft dabei, die 4 Fragen der Cognitive Walkthrough Methode zu beantworten. Vor der Durchführung wird vom Moderator eine kurze Beschreibung des Systems geklärt.
 
- Proband Background:

|Alter | Beruf | Mobile Erfahrung | Gaming Erfahrung | oft mit dem Thema Nachhaltigkeit beschäftigen |
|:----:|:---:|:---:|:---:|:---:|
|26    | Frontend Developer,<br/>Master Student an der TH Köln| gut | gut | normal |

- Aufgrund von Zeitmangel wird die Evaluation begrenzt nur auf ein paar ausgewählte Aufgaben.

**Abkürzungsverzeichnis:**
- UA: user’s action
- SD: system’s display or response

### **Die Benutzungsschnittstelle, die für die Durchführung genutzt werden:**

![EvaluationUI](https://user-images.githubusercontent.com/56263456/221072519-0fefaa26-4c86-429d-89f5-6dff6930ccbc.png)


## 10.2. Iteration des Task Szenarios: die Einkaufsliste erledigen
- **User:** Benutzer
- **Background:**
Wir gehen davon aus, dass der Benutzer das Spiel bereits mehrfach gespielt hat und nun mit dem Füttern der Eule, dem Scannen von Produkten vertraut ist, aber noch nicht mit der Merkliste.
- **Szenario:**
Julian spiel oft das System und füttert immer seine Eule mit den Produkten, die er für sein tägliches Essen gekauft hat. Es wird ihm bewusst, dass er die Produkte mit gutem Nutri- und Ecoscore immer auf der Merkliste in der App abspeichern und auch konsumieren sollte. Dabei vergisst er natürlich nicht, sein ‚Comfort Food‘ wie Reis oder Joghurt - das er immer im Haus haben muss, in der List zu hinzufügen. Julian fährt immer einmal pro Woche zum Rewe und nutzt oft das System, um nicht nur seine Merkliste im Spiel sondern auch sein Lebensmittelstand zu erfüllen.

### 10.2.1 action sequence
Für dieses Szenario sollen das **action sequence** in 2 Phasen durchgeführt werden.

_1. Phase: die Produkte in Merkliste zu Hause hinzufügen_

- UA 1: Öffnen das System und Suche nach Merkliste
> SD 1: Der Button zu diesen Funktionen sieht wie eine „Fee“ aus und ist oben recht im Hauptbildschirm platziert. Es wird zu einem neuen Screen navigiert und gibt der Benutzer ein Überblick über tägliche Ziele und die Optionen „Merkliste“, „Wöchentlichen Bericht“ und „Historie“.

- UA 2: Auswahl des Buttons „Merkliste“
> SD 2: Der Button ist unten und in der Mittel des Screens. Ein neuer Screen öffnet sich und da steht eine leere Liste von Produkten. Unten gibt es die Optionen, um neues Produkt zu hinzufügen.

- UA 3: Auswahl die Option Produkt zu Hinzufügen
> SD 3: Es wird zu einem neuen Screen navigiert, wo man ein Produkt beim Scannen des Barcodes oder manuellen Suchen hinzufügen kann. _Das UI beim Hinzufügen und Anzeigen eines Produkts sieht genau wie die Screens, wenn man ein Produkt hinzufügt und bestätigt, um seine Eule zu füttern._

- UA 3.1: Hinzufügen das Produkt beim Scannen des Barcodes
> SD 3.1: Direkt im Mittel des Screens ist das Scannen-Fenster. Nach einem erfolgreich Scannen wird es automatisch zu einem neuen Screen navigiert, wo die Information des Produkts angezeigt wird.

- UA 3.2: Hinzufügen das gescannte Produkt
> SD 3.2: Der Button zum Hinzufügen steht unten im Screen. Nach einem Klick wird das Produkt erfolgreich in der Merkliste hinzugefügt.

- UA 3.3: Hinzufügen das Produkt beim manuellen Suchen nach Barcode oder Name
> SD 3.3: Das Eingaben-Feld ist unten im Screens platziert. Nachdem das Eingaben bestätigt wird, wird es zu einem neuen Screen navigiert. Wenn man den Barcode eingibt, wird das Produkt-Screen mit dessen Information angezeigt wird. Wenn man den Name des Produkts eingibt, wird das Screen mit allen gefundenen Produkte mit passenden Name angezeigt wird.

- 3.3.1: Öffnen das Produkt von der Ergebnis-Liste
> SD 3.3.1: Beim Anklicken des Produkt wird das Produkt-Screen angezeigt.

- UA 3.4: Hinzufügen das gefundene Produkt
> SD 3.4: Der Button zum Hinzufügen steht unten im Screen. Nach einem Klick wird das Produkt erfolgreich in der Merkliste hinzugefügt.

- UA 4: Versuch, die Merkliste zurückzukehren
> SD4: Der ‚Back‘-Button steht oben link im Screen. Nachdem Anklicken wird es zur Merkliste navigiert.

- UA 5: Verwalten die Liste
> SD 5: Es gibt die Möglichkeit, die Produktliste zu scrollen. Alle hinzugefügte Produkte werden in dieser Liste angezeigt. Zusammenhang mit jedem Produkt soll ein Checkbox gewesen. Andere Möglichkeiten sind, dass man einen bestimmten Produkt durchsuchen und die Produktliste bearbeiten kann.

- UA 6: Bearbeiten die Liste
> SD 6: Der Button zum Bearbeiten ist im Screen platziert. Nachdem Anklicken wird das Produktliste in einem neuen Screen angezeigt. Hier gibt es die Möglichkeiten, ein Produkt zu löschen oder die Liste zurückzusetzen.

- UA 6.1: Löschen eines Produkts
> SD 6.1: Der Button ist neben dem Produkt platziert. Durch Anklicken wird eine Pop-Up Warnung erscheinen und User fragen, ob der Benutzer wirklich das Produkt entfernen will oder nicht.

_2. Phase: die Merkliste in App öffnen und während des Einkaufs nutzen_

- UA 7: Öffnen das System und Suche nach Merkliste, Wöchentlichen Bericht und Erinnerung
> SD 7: Der Button zu diesen Funktionen sieht wie eine „Fee“ aus und ist oben recht im Hauptbildschirm platziert. Es wird zu einem neuen Screen navigiert und gibt der Benutzer ein Überblick über tägliche Ziele und die Optionen „Merkliste“, „Wöchentlichen Bericht“ und „Historie“.

- UA 8: Auswahl des Buttons „Merkliste“
> SD 8: Der Button ist unten und in der Mittel des Screens. Ein neuer Screen öffnet sich und da steht eine leere Liste von Produkten. Unten gibt es die Optionen, um neues Produkt zu hinzufügen.

- UA 9: Verwalten die Liste
> SD 9: Es gibt die Möglichkeit, die Produktliste zu scrollen. Alle hinzugefügte Produkte werden in dieser Liste angezeigt. Zusammenhang mit jedem Produkt soll ein Checkbox gewesen. Andere Möglichkeiten sind, dass man einen bestimmten Produkt durchsuchen und die Produktliste bearbeiten kann.

- UA 10: Ankreuzen die Produkte, die im Einkaufswaren
> SD 10: Das Checkbox ist neben dem Produkt platziert. Durch Anklicken sieht das Produkt wie ein Task aus, das gerade erledigt wird.

### 10.2.2 Cognitive Walkthrough Fragen

![Audit4_Evaluation_Seite_1](https://user-images.githubusercontent.com/56263456/221060968-e212a0a8-2852-4673-a816-a6b0b60f9bda.png)
![Audit4_Evaluation_Seite_2](https://user-images.githubusercontent.com/56263456/221060973-333a4adb-c755-42a5-9e90-c6146091baa8.png)
![Audit4_Evaluation_Seite_3](https://user-images.githubusercontent.com/56263456/221060976-7d6ac0fe-2107-4d25-b378-2b5dadf63c5c.png)
![Audit4_Evaluation_Seite_4](https://user-images.githubusercontent.com/56263456/221060979-0505499b-c11f-42c3-94a4-6129180c40f5.png)

(die Antworten wurden mit der Erklärung der Fragen von [Alan Dix](#1), S.321-322 vergleichen.)

## 10.3. Evaluationsergebnis

Insgesamt ist das System recht einfach zu bedienen und direkt auf den Punkt gebracht. Die Benutzeroberfläche ist einfach und interaktiv. Ein Benutzer muss nicht viel Zeit damit verbringen, herauszufinden, was er tun möchte. Das Design der App ist für jeden verständlich.

Während der Evaluation wurden einige Usability-Probleme angesprochen und Vorschläge gemacht.

- Wie zum Beispiel der Button "Liste zu bearbeiten" befindet sich nicht innerhalb der Liste, sondern neben einem Suchfeld, was zu Verwirrung führt.
- Das Styling eines Produkts in der Liste nach "checked" kann besser gestaltet werden, z. B. durch eine Änderung des Stylings, z. B. kursiv, verschwommen oder durchgestrichen. Auf diese Weise kann sich der Benutzer auf die übrigen Produkte konzentrieren und bei Bedarf immer noch das angekreuzte Produkt sehen.
- Diese Verwirrungen über die Icons hat aufgetreten, was gegen die ‚Self-explanatority’ zurückzuführen ist. Daher sollte dieses Problem bei der Erstellung der UI besser berücksichtigt werden.
- Die Funktion zum Löschen eines Produkts in der Merkliste kann aber im Merkliste-Screen aufgenommen werden, um die Navigationszeit zu verkürzen. Mit einem Klick auf den Button „Liste zu bearbeiten“ könnte der Mülltonne-Button neben dem Checkbox platziert werden. Außerdem die Funktion zum Zurücksetzen der Liste kann ebenfalls auch im Merkliste-Screen aufgenommen werden. Die Meinung nach dem Proband ist, dass die Merkliste-Edit-Seite könnte als Redundanz betrachtet werden.

Ein Potenzial zur Verbesserung ist, dass die Recherche über User Experience und die Gestaltung der Benutzeroberfläche verbessert werden soll.

## Quellen
<a id="1">[Alan Dix]</a> 
Alan Dix. 2003. [Human-Computer Interaction](https://ebookcentral.proquest.com/lib/koln/detail.action?docID=5136419). Pearson Education UK.
