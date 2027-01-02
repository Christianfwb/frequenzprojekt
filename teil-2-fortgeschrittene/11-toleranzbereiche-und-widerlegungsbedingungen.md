# 11. Toleranzbereiche und Widerlegungsbedingungen

*Erkenntnisstatus in diesem Kapitel: B – bekannte Physik · S – offene Fragen*

Stell dir vor, ich sage voraus, dass unser Rad in fünf Sekunden zehn Umläufe macht. Die Impulszählung ergibt einen Umlauf weniger. Was ist passiert? Vielleicht ist das Rad langsamer gelaufen. Vielleicht hat der Sensor einen Durchgang übersehen. Um das Ergebnis beurteilen zu können, muss ich wissen, welche Abweichung meine Vorhersage zulässt und welche Abweichung das Messgerät zuverlässig erkennt.

Bei der Suche nach einem Teilchen haben wir dieselbe Aufgabe. Wir müssen vorher sagen, welche Spur wir erwarten und was der Versuch über diese Spur aussagen kann.

## Wie nah ist nah genug?

Wenn ich eine Masse von 16,2 MeV/$c^2$ angebe, ist das zunächst ein Zentralwert. Für eine Prüfung brauche ich einen begründeten Bereich, den mein Modell zulässt. Dazu kommt die Unsicherheit der Messung. Der erste Bereich sagt, welche Werte mit meiner Vorhersage vereinbar sind. Die Messunsicherheit sagt, wie genau der Versuch zwischen diesen Werten unterscheiden kann.

Wenn ich die Grenzen erst ziehe, nachdem ich den Befund gesehen habe, kann ich den Bereich so wählen, dass er passt. Deshalb halten wir vor der Auswertung fest, welcher Bereich gilt und nach welchem Kriterium wir das Ergebnis beurteilen.

## Was sagt ein ausbleibendes Signal?

Nehmen wir ein ausgedachtes Beispiel. Ein Modell sagt für eine bestimmte Reaktion mindestens zehn Signalereignisse pro Million Reaktionen voraus. Der Versuch findet keinen klaren Überschuss. Mit dem vorher festgelegten statistischen Verfahren setzt er für dasselbe Signal eine Obergrenze von drei Ereignissen pro Million. Dann liegt die vorhergesagte Rate oberhalb dessen, was der Versuch unter diesen Bedingungen zulässt.

Läge die Obergrenze bei dreißig, wäre eine Rate von zehn mit dem Messergebnis vereinbar. In beiden Fällen fehlt ein klarer Überschuss. Erst die Obergrenze sagt uns, welche Signalstärken das Ergebnis ausschließt.

**[B]** Zu einer frequentistischen Obergrenze gehört ein vorher festgelegtes Vertrauensniveau. Ein Verfahren mit 95 Prozent Vertrauensniveau soll bei vielen gleichartigen Versuchen in mindestens 95 Prozent der Fälle eine Obergrenze liefern, die den wahren Wert einschließt. Die Prozentzahl beschreibt, wie sich das Verfahren bei Wiederholungen verhält. [Particle Data Group, Statistik](https://ccwww.kek.jp/pdg/2026/reviews/rpp2026-rev-statistics.pdf)

## Zwei Kandidaten, zwei konkrete Aufgaben

Bevor wir die beiden Kandidaten einzeln ansehen, lohnt ein Blick auf das Ganze. Die folgende Linie zeigt eine Auswahl bekannter Teilchen nach ihrer Compton-Frequenz geordnet, von der kleinsten zur größten. Die Reihenfolge ist dieselbe wie nach der Masse, denn $f = mc^2/h$ ändert die Ordnung nicht. Aber man sieht die Abstände.

![Ausgewählte bekannte Teilchen nach Frequenz geordnet](bilder/11-teilchen-nach-frequenz.svg)

**[B]** Zwischen etwa 100 MeV und 10 GeV ist das Spektrum dicht gefüllt. Dort liegen die Hadronen, und ihre Abstände beschreibt die Quantenchromodynamik als gebundene Zustände von Quarks. Größere Abstände zwischen den ausgewählten Einträgen gibt es an drei Stellen: zwischen dem Down- und dem Strange-Quark unserer Auswahl (etwa 5 bis 93 MeV, Faktor 20 in der Frequenz), zwischen Pion und Kaon (Faktor 3,5) und zwischen den schwersten Bottomonium-Zuständen und dem W-Boson (etwa 10,6 bis 80 GeV, Faktor 7,6). Im letzten Bereich ist seit Jahrzehnten intensiv gesucht worden, ohne Befund. Zwei Einschränkungen gehören dazu. Die Massen der leichten Quarks sind keine direkt gemessenen Werte, sondern gelten in einem bestimmten Rechenschema bei einer festgelegten Skala. Und welche Abstände man sieht, hängt davon ab, welche Teilchen man in die Auswahl nimmt. Die Linie zeigt also, wo unsere Kandidaten in dieser Auswahl stehen. Ein Massenfenster, das unser Modell unabhängig vorhergesagt hätte, ergibt sich daraus nicht.

Für unsere beiden Kandidaten heißt das Unterschiedliches. Der Berrangium-Kandidat liegt im größten der drei Abstände unserer Auswahl. Der Stöcker-Kandidat liegt im dichtesten Bereich der ganzen Linie, zwischen Kaon, $f_0(500)$ und Eta. Das sagt noch nichts darüber, ob es die Kandidaten gibt. Es sagt aber, was jeder von ihnen leisten müsste.

**Berrangium Ω.** Im Pauli-Projekt steht der Kandidatenwert von 16,2 MeV/$c^2$. Er entstand mit Blick auf einen bereits berichteten Befund bei Elektron-Positron-Paaren. **[B]** Die Gruppe in Debrecen (Atomki) gab dafür 2016 eine Masse von etwa 16,7 MeV/$c^2$ an, mit einer Unsicherheit von rund einer halben Einheit nach oben und unten. Für einen unabhängigen Test müssten wir vorgeben, bei welcher Reaktion der Kandidat entstehen soll, an welcher Spur man ihn erkennt und wie stark sie mindestens sein müsste. Ein Befund in der Nähe des bisherigen Werts wäre ein Anlass zum Vergleichen. Eine vorab festgelegte zusätzliche Signatur würde uns erlauben, eine eigenständige Aussage des Modells zu prüfen. ([Pauli-Projekt](https://github.com/Christianfwb/Pauli-Solution-Frequency-Law/blob/main/Mobius.md) · [Ursprünglicher Atomki-Befund](https://doi.org/10.1103/PhysRevLett.116.042501))

**Stöcker Σ.** Der Kandidatenwert von 530 MeV/$c^2$ liegt in einem Bereich, in dem die breite Resonanz $f_0(500)$ bereits bekannt ist. **[B]** Diese Resonanz ist ungewöhnlich breit. Die Particle Data Group gibt für ihre Lage einen Bereich von 400 bis 550 MeV an und für ihre Breite 400 bis 700 MeV. Die Breite ist also so groß wie die Masse selbst. Ein Kandidat bei 530 MeV liegt damit mitten in dieser Resonanz. Wenn wir dort einen weiteren Zustand vorschlagen, müssen wir sagen, was sich durch ihn in den Daten ändern würde. Denkbar wäre ein berechenbarer Unterschied darin, wie sich bestimmte Zerfallsprodukte über den Massenbereich verteilen, etwa eine deutlich schmalere Struktur oder ein anderes Zerfallsmuster. Welche konkrete Abweichung unser Modell erwartet, ist bisher offen. ([Pauli-Projekt](https://github.com/Christianfwb/Pauli-Solution-Frequency-Law/blob/main/Mobius.md) · [Particle Data Group – f₀(500)](https://pdg.lbl.gov/2026/listings/rpp2026-list-f0-500.pdf))

## Woran ich mich vor der Messung binden muss

**[S]** Für beide Kandidaten will ich vor einem unabhängigen Versuch dieselbe Frage beantworten. Welche Spur erwarte ich, wie viel Abweichung lasse ich zu, und ab welcher Empfindlichkeit würde ein ausbleibendes Signal gegen meine Aussage sprechen? Die beiden Massenwerte stehen bereits im Projekt. Die zugehörigen Signaturen und Widerlegungsbedingungen sind noch auszuarbeiten.

Im nächsten Kapitel nehmen wir die andere Beschreibung ausdrücklich dazu. Was erwartet die Standardphysik im selben Versuch, und an welcher Stelle würde das Frequenzprojekt eine andere Antwort geben?

Damit gehen wir in Kapitel 12, „Vergleich mit der Standardphysik".

---

[Weiter zu Kapitel 12: Vergleich mit der Standardphysik](12-vergleich-mit-der-standardphysik.md)
