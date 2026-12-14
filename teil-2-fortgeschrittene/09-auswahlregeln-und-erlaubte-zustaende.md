# 9. Auswahlregeln und erlaubte Zustände

*Erkenntnisstatus in diesem Kapitel: D – Definition · B – bekannte Physik · M – mathematisches Resultat unter angegebenen Voraussetzungen · O – ontologische Annahme · S – offene Fragen*

Im letzten Kapitel haben wir fünf Plätze betrachtet. Zwei waren besetzt, und wir hatten festgelegt, dass es zwei verschiedene Plätze sein sollten. Damit konnten wir über die Anordnung sprechen, ohne die Teilchen einzeln zu nummerieren.

Aber war das schon Physik? Nein. Dass die Plätze verschieden sein sollten, war eine Vorgabe unseres Beispiels. Jetzt wollen wir wissen, was die Physik tatsächlich ausschließt.

## Derselbe Platz ist noch nicht derselbe Zustand

Stell dir vor, wir schreiben für zwei Elektronen dasselbe räumliche Orbital auf. Ein Orbital ist hier kein Sitzplatz, sondern beschreibt den räumlichen Anteil eines Einteilchenzustands. Haben wir damit schon zweimal denselben Zustand aufgeschrieben?

**[B]** Nein. Zum vollständigen Zustand gehört auch der Spin. Zwei Elektronen können dasselbe räumliche Orbital besetzen, wenn ihr gemeinsamer Spinanteil beim Austausch das Vorzeichen wechselt. In diesem sogenannten Singulettzustand ergibt eine Spinmessung entlang derselben Achse für die beiden entgegengesetzte Ergebnisse. Wir müssen aber keinem Elektron dauerhaft ein „oben" oder „unten" zuweisen. Zur mathematischen Vertiefung siehe die [MIT-Vorlesungsnotizen zu identischen Teilchen](https://ocw.mit.edu/courses/8-06-quantum-physics-iii-spring-2018/fb48dd49e8649557f1715f0415de4f4d_MIT8_06S18ch8.pdf).

Der Unterschied ist wichtig. Pauli schließt nicht aus, dass zwei Elektronen dasselbe räumliche Orbital besetzen. Er schließt aus, dass sie denselben vollständigen Einteilchenzustand besetzen.

## Wo das Minuszeichen etwas entscheidet

Im vorigen Kapitel stand $(2,4)$ für dieselbe Besetzung wie $(4,2)$. Jetzt betrachten wir nicht nur die Orte, sondern zwei vollständige Einteilchenzustände, die wir $a$ und $b$ nennen. Die Nummern 1 und 2 bezeichnen weiterhin nur die Einträge in der Rechnung.

**[B]** Für zwei Elektronen muss der gemeinsame Zustandsvektor beim Vertauschen dieser Einträge sein Vorzeichen wechseln. Wir nennen diese Eigenschaft Antisymmetrie. Für unser Beispiel nehmen wir deshalb die erste Zuordnung und ziehen die vertauschte Zuordnung ab. Zur mathematischen Vertiefung siehe wieder die [MIT-Vorlesungsnotizen zu Austausch und Besetzungszahlen](https://ocw.mit.edu/courses/8-06-quantum-physics-iii-spring-2018/fb48dd49e8649557f1715f0415de4f4d_MIT8_06S18ch8.pdf).

Für zwei verschiedene Einteilchenzustände $a$ und $b$ schreiben wir, bis auf die Normierung,

$$|a\rangle_1|b\rangle_2-|b\rangle_1|a\rangle_2 .$$

In Worten: Im ersten Summanden ist Eintrag 1 im Zustand $a$ und Eintrag 2 im Zustand $b$. Im zweiten ist es vertauscht, und wir ziehen ihn ab. Vertauschen wir die Nummern, erhalten wir genau das Negative des Ausgangsausdrucks.

**[M]** Wenn $a$ und $b$ derselbe Zustand sind, steht auf beiden Seiten des Minuszeichens genau dasselbe:

$$|a\rangle_1|a\rangle_2-|a\rangle_1|a\rangle_2=0 .$$

Dasselbe minus dasselbe ist null. Dann bleibt kein Zustandsvektor übrig, der diese Besetzung beschreiben könnte. Das ist keine Kraft, die zwei Elektronen erst zusammenkommen lässt und sie danach wieder auseinanderdrückt. Die doppelte Besetzung desselben vollständigen Zustands fällt bereits aus der Beschreibung heraus.

Damit ist klar, wie das Pauli-Prinzip aus der Antisymmetrie folgt. Eine andere Frage ist, warum wir die Natur mit genau dieser Symmetrie beschreiben können. Die Subtraktion beantwortet sie nicht.

**[B]** Die Standardphysik hat darauf eine Antwort. Das Spin-Statistik-Theorem verknüpft in der relativistischen Quantenfeldtheorie unter bestimmten Voraussetzungen den Spin mit dem Verhalten beim Austausch. Für identische Fermionen wechselt der Zustandsvektor das Vorzeichen, für identische Bosonen bleibt es gleich. In Paulis Arbeit von 1940 spielen unter anderem positive Energie und die Lokalität der Theorie eine Rolle. Siehe [Pauli, 1940](https://doi.org/10.1103/PhysRev.58.716).

## Ein erlaubter Zustand ist noch kein erlaubter Übergang

**[D]** Eine Auswahlregel fragt nach etwas anderem. Sie fragt nicht, ob ein Zustand existieren kann, sondern ob eine bestimmte Wechselwirkung das System von einem Zustand in einen anderen bringen kann.

**[B]** Das Wasserstoffatom hat einen Grundzustand $1s$ und einen angeregten Zustand $2s$. Beide sind möglich. Trotzdem kann das Atom den Übergang von $2s$ nach $1s$ nicht über den üblichen elektrischen Dipolübergang mit einem einzelnen Photon vollziehen. Im ungestörten Wasserstoff zerfällt der $2s$-Zustand überwiegend unter Aussendung zweier Photonen. Zur Vertiefung siehe die [Notizen der UC San Diego zu Auswahlregeln](https://quantummechanics.ucsd.edu/ph130a/130_notes/node467.html).

Wenn wir also hören, ein Übergang sei „verboten", müssen wir fragen: Auf welchem Weg? Beim Wasserstoff ist nicht der Zielzustand ausgeschlossen. Ausgeschlossen ist hier ein bestimmter Weg dorthin.

## Was unser Frequenzprojekt erklären möchte

**[O]** In unserer Pauli-Solution fragen wir, ob die Geometrie von Phasenzyklen verständlich machen kann, warum beim Austausch zweier Fermionen dieses Minuszeichen auftritt. Dabei greifen wir die Zwei-Runden-Struktur aus Kapitel 7 wieder auf. Aber ein Teilchen zu drehen und zwei Teilchen auszutauschen sind verschiedene Vorgänge. Dass in beiden Rechnungen ein Minuszeichen erscheint, macht sie noch nicht zu demselben Vorgang. Siehe [Pauli-Solution: Geometrische Lesart und Rechenprüfung](https://github.com/Christianfwb/Pauli-Solution-Frequency-Law).

**[S]** Unsere Frage ist, ob sich die bekannte Verbindung zwischen Spin und Austauschverhalten auch aus unserer Phasengeometrie herleiten lässt, ohne das Austauschminus vorauszusetzen. Wenn unser Modell mehr leisten soll, als die bekannte Regel in einem anderen Bild zu zeigen, müssen wir den Zusammenhang herleiten, ohne das Minuszeichen vorher einzusetzen. Und wir müssen sagen können, woran ein Versuch erkennt, ob die zusätzliche Erklärung etwas leistet.

Damit kommen wir zu Kapitel 10. Welche Zahl würde unser Modell vor einer Messung liefern, und welches Ergebnis würde zeigen, dass wir uns geirrt haben?

---

[Weiter zu Kapitel 10: Von der Zahl zur Vorhersage](10-von-der-zahl-zur-vorhersage.md)
