# 5. Dynamische Identität eines Teilchens

*Erkenntnisstatus in diesem Kapitel: D – Definition · M – mathematisches Resultat unter angegebenen Voraussetzungen · O – ontologische Annahme · S – offene Fragen*

Stell dir vor, du hebst das Vorderrad deines Fahrrads an und drehst es langsam mit der Hand. Achte auf das Ventil am Reifen. Es wandert nach oben, auf die andere Seite, nach unten und wieder zurück.

Seine Lage verändert sich. Sein Abstand zur Achse bleibt dabei praktisch gleich. Für unser einfaches Bild denken wir uns das Rad kreisrund und unverformt.

Du kannst also auf zwei Fragen unterschiedlich antworten. Wo ist das Ventil? Das ändert sich. Wie weit ist es von der Achse entfernt? Das bleibt gleich.

Genau diesen Gedanken wollen wir festhalten: Etwas kann sich bewegen, während eine Beziehung erhalten bleibt.

Beim Fahrrad trägt der bereits vorhandene Aufbau des Rades diese Beziehung. Wenn wir materielle Beständigkeit selbst verstehen wollen, können wir einen solchen Aufbau nicht einfach schon als Erklärung einsetzen. Aber das Rad hilft uns zu sehen, wonach wir fragen.

Was müsste stattdessen in einer Beschreibung zusammengehören, damit wir von einer fortbestehenden Form sprechen können?

Im letzten Kapitel haben wir gefragt, welche Beziehungen bei einer Veränderung erhalten bleiben. Jetzt untersuchen wir, wie solche Beziehungen mit einer Regel für Veränderung zusammenpassen. Dafür übersetzen wir die Runde des Ventils in ein kleines Rechenmodell. Die Zahlen beschreiben zunächst nur dieses einfache Bild.

## Was wir unter dynamischer Identität suchen

**[D]** Mit dynamischer Identität meinen wir hier das Fortbestehen eines durch bestimmte Merkmale und Beziehungen gekennzeichneten Zusammenhangs über seine Veränderungen hinweg. Dafür müssen wir sowohl die kennzeichnenden Beziehungen als auch die Verbindung zwischen den betrachteten Zuständen angeben.

Es reicht also nicht, an zwei Stellen dieselbe Eigenschaft zu finden. Zwei Pendelpaare können beide das Verhältnis drei zu zwei zeigen. Das macht sie nicht zu demselben Paar.

Für unser Modell brauchen wir deshalb drei Angaben: welche Zustände wir betrachten, wie sie nach einer festgelegten Regel verbunden sind und was unter dieser Regel erhalten bleibt.

**[O]** Für die Beschreibung eines Teilchens untersuche ich die Vorstellung, dass seine Beständigkeit durch solche erhaltenen Beziehungen innerhalb eines tatsächlichen Veränderungszusammenhangs verständlich werden könnte. Welche Beziehungen dafür geeignet sind, möchte ich herausarbeiten. Die Annahme tatsächlichen Geschehens aus Teil I bleibt dabei vorausgesetzt.

## Zwei Zahlen und eine Runde

Schauen wir von der Seite auf das Rad. Wir setzen die Achse in die Mitte unserer Zeichnung. Zwei Zahlen geben an, wo das Ventil relativ zu ihr liegt: $x$ sagt, wie weit rechts oder links es ist, $y$, wie weit oben oder unten. Rechts und oben zählen positiv, links und unten negativ. Beide Angaben benutzen denselben Maßstab.

Wir wählen den Abstand des Ventils zur Achse als eine Längeneinheit. Beginnen wir ganz rechts, liegt es eine Einheit rechts und weder oberhalb noch unterhalb der Achse. Dafür schreiben wir (1, 0).

Drehen wir das Rad gegen den Uhrzeigersinn um eine Viertelrunde, liegt das Ventil ganz oben: (0, 1). Nach der nächsten Viertelrunde liegt es links: (-1, 0). Dann unten: (0, -1). Schließlich ist es wieder rechts.

Nun legen wir eine Regel fest: Die neue erste Zahl ist die bisherige zweite Zahl mit umgekehrtem Vorzeichen. Die neue zweite Zahl ist die bisherige erste Zahl. Beide neuen Werte werden aus demselben alten Zahlenpaar gebildet.

**[D]** Unsere Modellregel lautet:

$$
(x,y)\longmapsto(-y,x).
$$

Der Pfeil bedeutet hier eine Zuordnung von einem Zahlenpaar zum nächsten. Er gibt noch keine Dauer an. Wie bei den Pfeilen in Teil I entsteht durch das Aufschreiben allein kein physikalisches Geschehen.

Wenden wir die Regel an, erhalten wir:

$$
(1,0)\longmapsto(0,1)\longmapsto(-1,0)\longmapsto(0,-1)\longmapsto(1,0).
$$

Die beiden Lageangaben ändern sich. Nach vier Anwendungen sind wir beim Ausgangspaar angekommen. Unsere Regel beschreibt die vier Vierteldrehungen im Bild. Sie sagt noch nicht, wodurch das Rad angetrieben wird oder was zwischen den ausgewählten Stellen geschieht.

## Was dabei erhalten bleibt

Wir bilden aus beiden Werten eine gemeinsame Größe: Wir quadrieren jeden Wert und addieren die Ergebnisse. Diese Größe nennen wir $I$. In unserem Bild ist sie das Quadrat des Abstands zur Achse. So bekommt die Rechnung einen anschaulichen Bezug: Sie prüft, ob dieser Abstand erhalten bleibt.

**[D]** Für das Modell legen wir fest:

$$
I(x,y)=x^2+y^2.
$$

Für jedes der vier gezeigten Paare ergibt sich 1. Das liegt nicht nur an diesen ausgewählten Zahlen.

**[M]** Unter unserer Regel gilt für beliebige reelle Werte $x$ und $y$:

$$
I(-y,x)=(-y)^2+x^2=y^2+x^2=I(x,y).
$$

In einfachen Worten: Vertauschen wir die beiden Werte und ändern bei einem das Vorzeichen, bleibt die Summe ihrer Quadrate gleich. $I$ ist unter dieser Regel invariant.

**[M]** Vier Anwendungen der Regel führen jedes Zahlenpaar wieder auf sich selbst zurück: (x, y) wird über (-y, x), (-x, -y) und (y, -x) wieder zu (x, y). Für das Paar (0, 0) ändert sich dagegen schon bei einer einzigen Anwendung nichts. Es beschreibt in diesem Modell keine Runde durch verschiedene Zustände.

Wir können damit genau sagen, was unser Modell leistet: Es enthält eine gesetzte Veränderungsregel, eine daraus folgende Wiederkehr und eine erhaltene Größe. Die Regel erklärt innerhalb der Rechnung, weshalb I gleich bleibt. Weshalb ein wirklicher Vorgang dieser Regel folgen sollte, wäre eine zusätzliche physikalische Frage.

## Erhalten heißt noch nicht wiederhergestellt

Nun verändern wir den Ausgangswert von (1, 0) auf (2, 0). Im Bild entspricht das einer Markierung mit dem doppelten Abstand zur Achse, etwa auf einem größeren Rad. Unser Maßstab bleibt dabei derselbe.

Die Regel führt auch dieses Paar durch eine Runde. Die erhaltene Größe beträgt nun 4 statt 1. Das Modell bringt sie nicht von selbst auf 1 zurück.

Das Drehen eines größeren Rades macht es nicht kleiner. An diesem Bild wird der Unterschied zwischen zwei Aufgaben sichtbar: Eine Regel kann eine vorhandene Größe erhalten. Damit ist noch keine Rückwirkung beschrieben, die eine Abweichung von einem bestimmten Wert vermindert.

Unsere Regel erzeugt eine wiederkehrende Folge. Aus dieser Wiederkehr allein folgt keine Wiederherstellung des ursprünglichen Wertes. Für eine solche Wirkung bräuchten wir eine weitere oder eine andere Regel und müssten untersuchen, was sie tatsächlich bewirkt.

**[O]** Hier liegt die Aufgabe meiner Rückkopplungsannahme aus Teil I: Könnten Rückwirkungen unter bestimmten Bedingungen dazu beitragen, die für eine materielle Form kennzeichnenden Beziehungen zu erhalten oder Abweichungen zu begrenzen? Unser einfaches Zahlenmodell beantwortet das noch nicht. Es zeigt uns aber, welche zusätzliche Leistung wir von einer solchen Erklärung verlangen würden.

## Gleiche Merkmale und derselbe Zusammenhang

Auch die erhaltene Größe $I$ bestimmt nicht allein, welchen Verlauf wir betrachten. Beginnen wir beispielsweise mit $x = 0{,}6$ und $y = 0{,}8$, ergibt sich ebenfalls $I = 1$. Unter unserer Regel durchläuft dieses Paar jedoch andere Zustände als die Folge, die bei (1, 0) beginnt.

Eine gleiche Invariante reicht also selbst in unserem kleinen Modell nicht aus, um zwei Verläufe gleichzusetzen. Wir müssen genauer angeben, welche Zustände nach der Regel miteinander verbunden sind.

Wenn wir zwei unabhängige Kopien derselben Rechnung ausführen, erhalten wir zudem dieselben Zahlenfolgen. Die Übereinstimmung der Zahlen sagt noch nicht, dass beide Rechnungen ein einziges physikalisches Objekt beschreiben.

Für Teilchen dürfen wir deshalb nicht stillschweigend annehmen, dass jedes eine jederzeit verfolgbare individuelle Geschichte besitzen muss. Unser Modell soll zunächst Kriterien für beständige Beziehungen liefern. Wo die Zuordnung zu einem einzelnen Teilchen sinnvoll ist, bleibt gesondert zu begründen.

## Könnte eine innere Wiederkehr als Uhr dienen?

Im Zahlenmodell können wir vier verschiedene Stellen unterscheiden und vollständige Runden zählen. Wie lange eine Runde dauert, haben wir nicht festgelegt. Ein Programmschritt würde daran nichts ändern: Seine Laufzeit gehörte zunächst zum ausführenden Rechner, nicht automatisch zum beschriebenen System.

**[O]** Meine weitergehende Vorstellung ist, dass eine innere Wiederkehr eines Teilchens einen Zeitbezug ermöglichen könnte, sofern andere Veränderungen auf sie bezogen werden können. Ich setze hier weder voraus, dass jedes Teilchen eine solche zugängliche Wiederkehr besitzt, noch dass eine Wiederkehr bereits eine ablesbare Uhr ist.

Der Beobachter müsste die dafür nötigen Unterschiede erfassen können. Eine Wiederkehr, die wir nur in unseren Gleichungen benennen, liefert ihm noch kein Signal zum Zählen. Dafür braucht es eine beschriebene Verbindung zwischen dem angenommenen Geschehen und seiner Erfassung.

Damit bleibt meine Frage aus den bisherigen Kapiteln erhalten: Wie hängt Zeit mit den Veränderungen zusammen, und wie wird sie für einen Beobachter bestimmbar? Das Modell gibt uns eine einfache Ordnung zum Untersuchen. Die Verbindung zu einer Messung müssen wir hinzufügen und begründen.

## Was für ein Teilchen noch hinzukommen muss

Die Frage nach dem Ursprung materieller Form haben wir in Kapitel 4 von ihrer Beständigkeit getrennt. Auch hier untersuchen wir zunächst eine angenommene Veränderung und das, was darin erhalten bleibt. Das Bild der „geronnenen Frequenz“ wird dadurch nicht auf die Zahlenregel reduziert.

**[S]** Damit aus einem solchen Ansatz eine Teilchenbeschreibung wird, müssten wir die Modellgrößen physikalisch bestimmen, eine begründete Dynamik angeben und zeigen, welche messbaren Eigenschaften daraus folgen. Insbesondere ist $I$ hier keine hergeleitete Masse, Ladung oder andere Teilcheneigenschaft. Ebenso offen bleibt, wodurch die angenommenen Beziehungen unter tatsächlichen Einflüssen Bestand haben könnten.

Wir haben dafür jetzt eine erste Arbeitsform: Zustände benennen, eine Regel angeben, ihre Folgen ausrechnen und anschließend fragen, was sich davon beobachten ließe. Wo die Rechnung etwas zeigt, können wir es genau sagen. Wo eine physikalische Zuordnung fehlt, wissen wir, welche Arbeit als Nächstes nötig ist.

**Wie wird aus einer Größe in unserem Modell etwas, das ein Beobachter tatsächlich messen kann?**

Damit beginnt das nächste Kapitel: „Entstehung beobachtbarer Größen“.

---

[Weiter zu Kapitel 6: Entstehung beobachtbarer Größen](06-entstehung-beobachtbarer-groessen.md)
