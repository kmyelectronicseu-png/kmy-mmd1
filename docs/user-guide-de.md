# KMY MMD-100 Benutzerhandbuch

Dieses Handbuch beschreibt die Version **1.4.1** der KMY MMD-100 App (Dezember 2026).

Das KMY MMD-100 ist ein Prüfgerät für die Fehlersuche auf elektronischen Platinen. Ohne die Platine mit Spannung zu versorgen, legt es an den Punkt, den Sie mit der Sonde berühren, ein kleines Testsignal an und zeichnet die Strom-Spannungs-Kennlinie dieses Punktes. Sie können die Kurven einer intakten Platine speichern und mit einer defekten Platine vergleichen oder mit zwei Sonden zwei Platinen gleichzeitig messen. Außerdem hat das Gerät ein Zweikanal-Oszilloskop und ein Multimeter.

## Teil A: Übersicht

### 1. Wozu das Gerät dient

Sie können das Gerät für drei verschiedene Zwecke verwenden.

**Beim Kennlinientest** wird an einen Punkt einer spannungslosen Platine ein Testsignal angelegt, das Sie genau einstellen, und die typische Strom-Spannungs-Kennlinie (V-I) dieses Punktes wird gezeichnet. Bauteile wie Widerstände, Kondensatoren, Spulen und Dioden ergeben jeweils eine eigene, typische Kurve. So lässt sich die Kurve eines intakten Bauteils leichter von der eines defekten unterscheiden.

**Bei Platinenaufzeichnung und Platinentest** laden Sie ein Foto einer intakten Platine in die App und messen und speichern die Punkte der Platine nacheinander. Wenn Sie danach eine andere, defekte Platine testen, vergleicht die App jeden Punkt der Reihe nach mit der gespeicherten Referenzplatine und zeigt die Punkte mit abweichender Kurve auf dem Foto der Platine an. Sie können die Ergebnisse auch als Excel-Bericht erhalten und damit das defekte Bauteil oder den betroffenen Bereich der Platine gesammelt untersuchen.

**Oszilloskop und Multimeter** sind dagegen für laufende, also versorgte Schaltungen gedacht: zum Beobachten von Signalen und zum Messen von Spannungen. In diesen beiden Modi gibt das Gerät kein Signal aus, es misst nur.

> **Warnung:** Schalten Sie vor dem Kennlinientest die Versorgung der Platine ab und stellen Sie sicher, dass die Kondensatoren auf der Platine entladen sind. Ein Kennlinientest an einer versorgten Platine kann das KMY MMD-100 beschädigen. Legen Sie im Oszilloskop- und Multimetermodus höchstens ±50 V an die Sonden an. Höhere Spannungen beschädigen das Gerät ebenfalls. Ausführliche technische Angaben finden Sie im [Datenblatt](https://github.com/kmyelectronicseu-png/kmy-mmd1/blob/main/docs/pdf/kmy-mmd100-datasheet-tr.pdf) (auf Türkisch).

### 2. Gerät und Anschlüsse

![Geräteübersicht](images/de/device-overview.jpg)

Auf der Vorderseite befinden sich vier 4-mm-Bananenbuchsen, passend für übliche Multimeter-Messleitungen. Die beiden äußeren Buchsen sind **Sonde 1** und **Sonde 2**, die beiden mittleren Buchsen sind Masse (**GND**). Ein Anschluss der Platine oder des Bauteils, das Sie messen, muss die Signalleitung berühren, der andere die GND-Leitung. Sonst können Sie die Strom-Spannungs-Kennlinie nicht messen. Beim Platinentest und bei der Platinenaufzeichnung empfehlen wir, die GND-Sonde des Geräts fest mit GND der Platine zu verbinden und nur die Signalsonde von Messpunkt zu Messpunkt zu führen. Das erleichtert die Arbeit deutlich.

Auf der Rückseite befinden sich der Eingang für das 12-V-Netzteil und ein USB-C-Anschluss. Der USB-C-Anschluss dient sowohl der Kommunikation als auch der Aktualisierung der Firmware des Geräts. Das Gerät wird ausschließlich über das 12-V-Netzteil versorgt. Der USB-C-Anschluss ist galvanisch getrennt.

### 3. Was Sie brauchen

Zum Betrieb des Geräts genügt das mitgelieferte 12-V-Netzteil. Für die Nutzung am Computer brauchen Sie Windows 10 oder Windows 11 (64 Bit) und ein USB-Kabel.

Die App auf dem Computer kann sich sowohl per USB-Kabel als auch über Wi-Fi mit dem Gerät verbinden. Solange die App nicht per USB mit dem Gerät verbunden ist, schaltet sich das Wi-Fi des Geräts von selbst ein. Im Auslieferungszustand sendet das Gerät ein Netzwerk ohne Passwort mit dem Namen **KMY MMD-100**. Verbinden Sie Ihr Smartphone oder Ihren Computer mit diesem Netzwerk, dann können Sie sich in der App mit dem Gerät verbinden. Wie Sie die Wi-Fi-Einstellungen ändern, steht in Abschnitt 17.

Für die Nutzung mit Smartphone oder Tablet brauchen Sie Android 7.0 oder neuer und einen 64-Bit-ARM-Prozessor. Die mobile App verbindet sich nur über Wi-Fi mit dem Gerät.

## Teil B: Installation und erste Verbindung

### 4. Die App installieren

#### Windows

1. Öffnen Sie die [Seite mit der neuesten Version](https://github.com/kmyelectronicseu-png/kmy-mmd1/releases/latest).
2. Laden Sie die Datei **KMY-MMD-100-Kurulum.exe** herunter und starten Sie sie.
3. Wählen Sie die Installationssprache. Diese Auswahl gilt nur für die Fenster der Installation. Die Sprache der App können Sie später unter **Einstellungen** ändern.
4. Schließen Sie die Schritte ab. Die App wird im Ordner `%LocalAppData%\Programs\KMY MMD-100` installiert.

#### Android

1. Laden Sie von derselben Seite die Datei **KMY-MMD-100-Mobil.apk** herunter und öffnen Sie sie.
2. Wenn das Smartphone nach einer Berechtigung fragt, erlauben Sie die Installation aus dieser Quelle und führen Sie die Installation durch.

Die mobile App verbindet sich nur über Wi-Fi mit dem Gerät. Messung, Vergleich und Platinentest funktionieren genauso wie am Computer. Die Firmware des Geräts können Sie nicht vom Smartphone aus aktualisieren. Dafür brauchen Sie einen Computer und ein USB-Kabel.

### 5. Das Gerät zum ersten Mal verbinden

Schließen Sie das 12-V-Netzteil an das Gerät an. Verbinden Sie das Gerät per USB-Kabel mit dem Computer und öffnen Sie die App **KMY MMD-100**. Wählen Sie in der Liste oben den COM-Port des Geräts und klicken Sie auf **Verbinden**.

Sobald das Gerät Strom bekommt, braucht es etwa 13-15 Sekunden, um sich vorzubereiten. In dieser Zeit können Sie den Testausgang und die Moduswahl nicht verwenden. Berücksichtigen Sie diese Zeit, wenn Sie sich mit dem Gerät verbinden.

Wenn direkt nach dem Einstecken des Kabels ein Verbindungsfehler erscheint, warten Sie einige Sekunden und versuchen Sie es erneut. Hilft das nicht, ziehen Sie das Netzteil ab und stecken Sie es wieder ein. Besteht das Problem weiter, schreiben Sie uns an [kmyelectronics.eu@gmail.com](mailto:kmyelectronics.eu@gmail.com). Alle Kontaktdaten finden Sie in Abschnitt 22.

### 6. Die erste Messung

Nehmen Sie für den ersten Versuch einen Widerstand mit bekanntem Wert zwischen 100 Ω und 10 kΩ.

1. Verbinden Sie einen Anschluss des Widerstands mit **Sonde 1** und den anderen mit der benachbarten **GND**-Buchse.
2. Stellen Sie **Spannung** auf **Niedrig** und **Strombereich** auf **Mittel**.
3. Drücken Sie auf **Ausgang**, um den Ausgang einzuschalten.
4. Im Diagramm sehen Sie eine schräge Linie durch die Mitte. Die Ergebniskarte darunter zeigt die Impedanz des Widerstands, der Winkel liegt nahe bei 0°.
5. Drücken Sie erneut auf **Ausgang**, um die Messung zu beenden.

Die typischen Kurven anderer elektronischer Bauteile finden Sie in Abschnitt 9.

## Teil C: Kennlinientest

### 7. So funktioniert der Kennlinientest

![Hauptfenster](images/de/main-window.png)

Im Hauptfenster finden Sie links die Messeinstellungen, in der Mitte das Diagramm und rechts die Registerkarten **Vergleich**, **Platinenaufzeichnung** und **Platinentest**.

Das Gerät legt zwischen den beiden Punkten, an denen die Sonde angeschlossen ist, eine sinusförmige Spannung an und misst gleichzeitig den Strom, der dabei fließt. Das Diagramm zeigt den Strom über der Spannung. Ein Widerstand ergibt eine schräge Linie, Kondensator und Spule eine Ellipse und eine Diode eine Linie, die an einer Stelle abknickt.

Die Kurve zeigt das typische Verhalten, das alle Bauteile zwischen den beiden Punkten zusammen ergeben. Sie können nur mit **Sonde 1** oder nur mit **Sonde 2** messen oder beide Sonden im Modus **Synchr.** gleichzeitig verwenden.

### 8. Grundeinstellungen

In der Ansicht **Einfach** gibt es drei Einstellungen: Spannung, Frequenz und Strombereich. Für Spannung und Frequenz gibt es jeweils vier Optionen.

| Option | Spannung (Spitze) | Frequenz |
| :--- | :---: | :---: |
| **Niedrig** | 2,5 V | 10 Hz |
| **Mittel-1** | 5 V | 50 Hz |
| **Mittel-2** | 10 V | 100 Hz |
| **Hoch** | 15 V | 1000 Hz |

Die Spannung ist der Spitzenwert des Testsignals. Bei einem unbekannten Bauteil sollten Sie mit der niedrigsten Spannung beginnen. Bauteile wie Dioden leiten erst ab einer bestimmten Spannung. Wenn Sie in der Kurve keinen Knick sehen, erhöhen Sie die Spannung um eine Stufe.

Die Frequenz verändert bei Bauteilen wie Kondensatoren und Spulen die Form der Kurve. Die Kurve eines Widerstands ändert sich mit der Frequenz dagegen nicht. Ein Kondensator mit 100 nF sieht zum Beispiel bei 10 Hz fast wie eine dünne Linie aus und wird bei 1000 Hz zu einer deutlichen Ellipse.

Der Strombereich legt fest, wie empfindlich das Gerät den Strom misst.

| Bereich | Wann |
| :--- | :--- |
| **Empfindlich** | Verwenden Sie diesen Bereich für Kondensatoren, hochohmige Widerstände und Bauteile, die sehr wenig Strom ziehen |
| **Mittel** | Diesen Bereich können Sie als üblichen Startbereich für Bauteile verwenden, die Sie nicht kennen |
| **Grob** | Diesen Bereich können Sie für niederohmige Widerstände, leitende Dioden und Bauteile verwenden, die viel Strom ziehen |

Wenn die Spitze der Kurve abgeschnitten wird oder eine Warnung erscheint, dass das Signal an der Grenze liegt, verringern Sie die Spannung oder ändern Sie den Strombereich. Bei einem Bauteil, das wenig Strom zieht, kann der Bereich **Grob** eine flache, waagerechte Linie zeigen. Wechseln Sie dann zu **Empfindlich** und messen Sie erneut. Eine waagerechte Linie allein bedeutet nicht, dass das Bauteil defekt ist.

### 9. Ergebniskarte und Beispielkurven

Die Ergebniskarte unter dem Diagramm zeigt die Impedanz des gemessenen Punktes, zum Beispiel **Impedanz 1.00 kΩ ∠0°**. Die erste Zahl ist der Betrag der Impedanz, die Zahl nach dem Zeichen ∠ ist der Phasenwinkel. Der Winkel gibt Ihnen einen Hinweis auf das Bauteil: Bei einem Widerstand liegt er nahe 0°, bei einem Kondensator nahe -90° und bei einer Spule nahe +90°. Winkel dazwischen zeigen, dass ein Widerstand zusammen mit einem Kondensator oder einer Spule vorliegt.

Wenn zwischen den Punkten keine Verbindung besteht, steht auf der Karte **OFFEN**. Sind die Punkte miteinander kurzgeschlossen, steht dort **KURZSCHLUSS**. Bei Bauteilen wie Dioden, die erst ab einer bestimmten Spannung leiten, erscheint unter der Karte zusätzlich die Leitschwelle, zum Beispiel **Leitschwelle 0.62 V @ 1 mA**.

Wenn Sie das Ersatzschaltbild für das angelegte Testsignal sehen möchten, schalten Sie auf der Registerkarte **Sichtbarkeit** die Option **Ersatzschaltbild** ein, die sich noch in der BETA-Phase befindet (Abschnitt 10).

Das KMY MMD-100 misst immer zwischen zwei Punkten. Bei einem Bauteil mit drei Anschlüssen wie einem Transistor oder MOSFET wissen nur Sie, welche zwei Anschlüsse Sie messen. Das Gerät kann es nicht wissen. Das Ergebnis zeigt nur die Kennlinie zwischen diesen beiden Anschlüssen. Das nötige Fachwissen, um die Messungen richtig zu deuten, liegt deshalb in Ihrer eigenen Verantwortung.

Die folgenden Beispiele zeigen die Kurvenformen, die Ihnen bei gängigen elektronischen Bauteilen begegnen.

#### Widerstand

Ein Widerstand ergibt eine schräge Linie durch die Mitte. Je kleiner der Widerstand, desto steiler die Linie, je größer, desto flacher. Eine andere Frequenz ändert die Linie nicht.

![Widerstandskurve](images/de/curve-resistor.png)

#### Kondensator

Ein Kondensator ergibt eine Ellipse. Mit steigender Frequenz wird die Ellipse breiter, mit sinkender Frequenz schmaler.

![Kondensatorkurve](images/de/curve-capacitor.png)

#### Spule

Auch eine Spule ergibt eine Ellipse. Anders als beim Kondensator wird sie aber mit steigender Frequenz schmaler und mit sinkender Frequenz breiter. Spulen mit kleinem Wert haben bei den Testfrequenzen eine sehr geringe Impedanz. Deshalb ist es normal, dass Sie bei den meisten Spulen eine steile Linie sehen, die fast wie ein Kurzschluss aussieht. Das KMY MMD-100 ist kein LCR-Messgerät. Eine unterbrochene Spule erkennen Sie sofort an der Kurve. Um den Wert einer Spule zu prüfen, brauchen Sie aber ein LCR-Messgerät.

![Spulenkurve](images/de/curve-inductor.png)

#### Kondensator und ESR

Der Innenwiderstand des Kondensators (ESR) kippt die Ellipse zur Seite. Auch der Winkel in der Ergebniskarte bewegt sich von -90° in Richtung 0°. Das hilft Ihnen bei der Suche nach defekten Kondensatoren. Bei ausgetrockneten oder gealterten Elektrolytkondensatoren steigt der ESR, und die Ellipse liegt flacher als bei einem intakten Kondensator. Vergleichen Sie einen verdächtigen Kondensator mit einem intakten Kondensator gleichen Werts oder mit der Referenzplatine.

![Kurve Kondensator + ESR](images/de/curve-capacitor-esr.png)

#### Diode

In Sperrrichtung sehen Sie eine gerade, waagerechte Linie, in Durchlassrichtung einen Knick, nach dem der Strom ab einer bestimmten Spannung schnell ansteigt. Bei einer Siliziumdiode liegt diese Schwelle bei etwa 0,6-0,7 V. Bei Schottky-Dioden ist sie niedriger, bei LEDs höher.

![Diodenkurve](images/de/curve-diode.png)

#### Z-Diode

In Durchlassrichtung leitet sie wie eine normale Diode, in Sperrrichtung knickt die Kurve bei der Z-Spannung ab. Da die Testspannung höchstens 15 V beträgt, ist der Knick in Sperrrichtung nicht zu sehen, wenn die Z-Spannung darüber liegt.

![Z-Dioden-Kurve](images/de/curve-zener.png)

#### TVS-Diode

Eine unidirektionale TVS-Diode ergibt eine ähnliche Kurve wie eine Z-Diode. Bei einer bidirektionalen TVS-Diode sehen Sie eine symmetrische Kurve, die in beiden Richtungen bei derselben Spannung abknickt.

![Kurve bidirektionale TVS-Diode](images/de/curve-tvs-bidirectional.png)

#### MOSFET Gate-Source

Beim MOSFET ist das Gate isoliert, deshalb fließt nur sehr wenig Strom. Bei kleinen MOSFETs beträgt die Gate-Kapazität nur wenige pF. Sie ist zu klein, um gemessen zu werden, und die Karte kann **OFFEN** anzeigen. Bei Leistungs-MOSFETs ergibt die Kapazität von einigen nF dagegen eine schmale Ellipse. Die Anzeige OFFEN allein bedeutet hier keinen Defekt.

![Kurve MOSFET Gate-Source](images/de/curve-mosfet-gs.png)

#### MOSFET Drain-Source

Wenn das Gate offen ist oder mit Source kurzgeschlossen ist, sehen Sie zwischen Drain und Source die interne Body-Diode des MOSFETs. Ihre Schwelle kann etwas höher liegen als bei einer gewöhnlichen Signaldiode.

![Kurve MOSFET Drain-Source](images/de/curve-mosfet-ds.png)

#### Transistor Basis-Emitter

Verhält sich wie eine Diode. Die Schwelle liegt meist zwischen 0,65 und 0,70 V.

![Kurve Transistor Basis-Emitter](images/de/curve-transistor-be.png)

#### Transistor Basis-Kollektor

Verhält sich ebenfalls wie eine Diode. Die Schwelle kann etwas niedriger sein als an der Basis-Emitter-Strecke.

![Kurve Transistor Basis-Kollektor](images/de/curve-transistor-bc.png)

#### Transistor Kollektor-Emitter

Bei offener Basis fließt zwischen Kollektor und Emitter kein Strom, und die Karte kann **OFFEN** anzeigen. Da die Basis nicht angesteuert wird, ist das normal und bedeutet keinen Defekt.

![Kurve Transistor Kollektor-Emitter](images/de/curve-transistor-ce.png)

Wenn Sie auf der Platine messen, fließen auch andere Pfade, die parallel zum Bauteil liegen, in das Ergebnis ein. Wenn Sie sich beim Ergebnis nicht sicher sind, müssen Sie eventuell einen Anschluss des Bauteils von der Platine lösen und erneut messen.

### 10. Erweiterte Einstellungen

![Bereich Erweitert](images/de/advanced-panel.png)

In der Ansicht **Erweitert** können Sie die Spannung frei zwischen 0,1 V und 15 V und die Frequenz zwischen 1 Hz und 1000 Hz einstellen. Der neue Wert gilt sofort, schon während Sie den Schieberegler ziehen. Einen genauen Wert erreichen Sie mit den Schaltflächen **−** und **+**; die Spannung ändert sich in Schritten von 0,05 V, die Frequenz in Schritten von 1 Hz. Die Möglichkeit, mit 1 Hz zu arbeiten, bieten die meisten vergleichbaren Geräte nicht.

Als **Wellenform** stehen Sinus, Dreieck, Rechteck, Sägezahn und DC zur Auswahl.

**Manueller Bias** verschiebt die Mitte des Testsignals über oder unter null. Solange Sie eine Pfeilschaltfläche gedrückt halten, ändert sich der Wert. Die Schrittweite können Sie auf 10 mV, 100 mV oder 1 V einstellen. **Zurücksetzen** setzt die Mitte wieder auf null. Diese Einstellung ist anfangs ausgeschaltet. Lassen Sie sie ausgeschaltet, wenn Sie keinen speziellen Test durchführen.

In dieser Ansicht wählen Sie den **Strombereich** für jede Sonde einzeln. Verwenden Sie beim Vergleichen an beiden Sonden denselben Bereich. Sonst passen die Kurven nicht zueinander, und der Vergleich kann falsch ausfallen.

Wenn **Auto-Erkennung** eingeschaltet ist, wählt die App Spannung, Frequenz und Strombereich selbst, passend zu dem Bauteil, das Sie berühren.

**AUTO-OPTIMIERUNG** sucht einmal nach der passenden Einstellung für Ihren Messpunkt und stellt das Gerät auf die passenden Werte für die Messung dieses Punktes ein.

Im Modus **Sweep** wird eine der Größen Spannung, Frequenz oder Strombereich schrittweise verändert, die beiden anderen bleiben gleich, und die Ergebnisse werden übereinander gezeichnet. Wenn sich zum Beispiel beim Sweep der Frequenz die Kurve ändert, wirkt im Bauteil ein Kondensator oder eine Spule. Ändert sie sich nicht, verhält sich das Bauteil wie ein Widerstand.

Auf der Registerkarte **Sichtbarkeit** gibt es drei Optionen. **Referenz** zeigt die gespeicherte Kurve zusammen mit der Live-Messung. **Ersatzschaltbild** zeichnet eine einfache Schaltung, die aus der Messung abgeleitet wird. So sehen Sie, wie sich der Punkt bei den gewählten Einstellungen als Schaltung verhält. Wenn Sie Spannung, Frequenz oder Strombereich ändern, kann sich auch dieses Schaltbild ändern. Da sich die Funktion noch in der Erprobung befindet, ist sie als **BETA** gekennzeichnet und beim ersten Start ausgeschaltet. **Einfrieren** hält die Kurve des gemessenen Punktes auf dem Bildschirm fest. Auch wenn Sie die Sonde nach dem Einfrieren von dem Punkt nehmen, bleibt die Kurve auf dem Bildschirm.

### 11. Messen mit zwei Sonden und Synchronmodus

Wenn nur **Sonde 1** oder nur **Sonde 2** gewählt ist, liegt das Testsignal nur an dieser Sonde an. Im Modus **Synchr.** werden beide Sonden gleichzeitig mit demselben Signal betrieben. Um zwei Bauteile live nebeneinander zu vergleichen, müssen Sie diesen Modus verwenden.

Wenn sich die Lasten an den beiden Sonden stark unterscheiden, erscheint auf dem Bildschirm eine gelbe Warnung. Auf dem Smartphone erscheint diese Warnung in der Statusleiste oben. Wenn zum Beispiel eine der Sonden frei ist, kann der Messwert der anderen Sonde um etwa 1 % abweichen. Die Warnung macht die Messung nicht ungültig, sie weist Sie nur darauf hin, aufmerksam zu sein. Für ein genaueres Ergebnis wechseln Sie in den Modus **Sonde 1** oder **Sonde 2** und messen mit nur einer Sonde.

## Teil D: Vergleich und Platinentest

### 12. Vergleich

![Bereich Vergleich](images/de/compare-panel.png)

Im Bereich **Vergleich** gibt es drei Optionen.

Wenn **Aus** gewählt ist, findet kein Vergleich statt.

**Live ↔ Referenz** vergleicht die aktuelle Kurve mit einer Kurve, die Sie vorher gespeichert haben. Wenn Sie auf **Referenz erfassen** drücken, wird die Kurve auf dem Bildschirm zur Referenz. Sie können die Referenz in einer Datei speichern und später wieder laden.

**Sonde 1 ↔ Sonde 2** vergleicht die Kurven der beiden Sonden live. Sie legen die intakte und die defekte Platine nebeneinander und halten die Sonden auf beiden Platinen an denselben Punkt. Da beide Messungen gleichzeitig erfolgen, wirken sich Unterschiede durch Zeit oder Umgebung nicht auf das Ergebnis aus.

Die App berechnet in Prozent, wie ähnlich sich die beiden Kurven sind, und vergleicht den Wert mit der gewählten Schwelle. Liegt die Ähnlichkeit über der Schwelle, erscheint **ÜBEREINSTIMMUNG**, liegt sie darunter, erscheint **KEINE ÜBEREINSTIMMUNG**. Die Schwelle steht anfangs auf 90 %. **Knickstellen-Empfindlichkeit** (Aus, Normal, Hoch) gewichtet Unterschiede an den Stellen stärker, an denen die Kurve abknickt. So vergleichen Sie Bauteile wie Dioden genauer.

Wenn kein messbarer Strom fließt, erscheint statt eines Ergebnisses **KEINE MESSUNG**. Prüfen Sie dann den Kontakt der Sonden und den Strombereich.

Das Ergebnis KEINE ÜBEREINSTIMMUNG sagt, dass sich der Punkt von der Referenz unterscheidet. Es sagt nicht sicher, dass das Bauteil defekt ist. Berücksichtigen Sie bei Ihrer Entscheidung auch den Aufbau der Schaltung und Ihre anderen Messungen.

### 13. Platinenaufzeichnung und Platinentest

Die Platinenaufzeichnung beschleunigt Ihre Arbeit, wenn Sie mit vielen Platinen desselben Modells zu tun haben. Nachdem Sie die Punkte einer intakten Platine einmal gespeichert haben, können Sie jede Platine anhand dieser Aufzeichnung testen.

#### Eine intakte Platine aufzeichnen

![Platinenaufzeichnung](images/de/board-record-interface.png)

1. Wählen Sie einen Projektordner. Das Foto der Platine und die Testpunkte werden in diesem Ordner gespeichert. Sie können den Ordner auf einen anderen Computer kopieren und dort ebenfalls öffnen.
2. Fügen Sie ein Foto der Platine hinzu. Ein scharfes Foto ohne Schatten, genau von oben aufgenommen, erleichtert die Arbeit.
3. Schalten Sie den Ausgang ein und speichern Sie die Punkte auf eine der beiden folgenden Arten.
4. Wenn Sie die Testreihenfolge ändern möchten, ziehen Sie die Punkte an die gewünschte Stelle.

Zum Messen müssen Sie den Computer nicht berühren, beide Hände können an den Sonden bleiben. Sobald die Sonde einen Punkt berührt, wartet die App, bis sich die Kurve beruhigt hat, und misst dann von selbst. Ist die Messung fertig, hören Sie einen Ton und können die Sonde abheben.

**Einzelpunkt:** Setzen Sie die Sonde auf und heben Sie sie ab, wenn der Ton kommt. Die Messung bleibt erhalten, bis Sie sie speichern. Markieren Sie den Punkt auf dem Foto, geben Sie ihm einen Namen wie R14, C7 oder U3-1 und drücken Sie auf **PUNKT SPEICHERN**. Sie können den Punkt auch zuerst markieren und danach messen.

**Der Reihe nach:** Bei vielen Punkten ist dieser Weg schneller. Markieren Sie zuerst alle Punkte der Reihe nach auf dem Foto und drücken Sie dann auf **AUFNAHME STARTEN**. Die App zeigt den nächsten Punkt auf dem Foto. Beim Aufsetzen der Sonde wird der Punkt gespeichert, nach dem Abheben geht es zum nächsten. **Rückgängig** löscht die letzte Aufnahme und kehrt zu diesem Punkt zurück, **Überspringen** lässt den Punkt für später offen.

Wenn **Mehrstufige Signatur** eingeschaltet ist, wird jeder Punkt bei 3 oder 4 verschiedenen Spannungen und Frequenzen gespeichert. Die Aufzeichnung dauert länger, dafür wird der Punkt beim Test auch unter verschiedenen Bedingungen verglichen. Bei jeder Stufe hören Sie ein kurzes Ticken und am Ende den Messton. Heben Sie die Sonde vor dem Messton ab, meldet die App das. Setzen Sie die Sonde dann erneut auf denselben Punkt auf.

#### Eine Platine testen

![Platinentest](images/de/board-test-interface.png)

Drücken Sie auf **Test starten** und halten Sie die Sonde nacheinander an die Punkte. Jede Messung wird automatisch mit der gespeicherten Messung dieses Punktes verglichen. Stimmt die Messung mit der Aufzeichnung überein, wird der Punkt als bestanden markiert und die App geht von selbst zum nächsten Punkt über. Stimmt sie nicht überein, wartet die App an diesem Punkt: Prüfen Sie, ob die Sonde den Punkt gut berührt, und drücken Sie auf **Abweichung markieren**, wenn sich das Ergebnis nicht ändert. Der Punkt wird mit der aktuellen Ähnlichkeit in Prozent als Abweichung markiert, und der Test geht zum nächsten Punkt über. Abweichende Punkte erscheinen auf dem Foto mit einer roten Markierung. Am Ende des Tests können Sie diese Punkte erneut messen, indem Sie sie in der Liste oder auf dem Foto anklicken oder antippen.

Sie können den Test anhalten oder bei Bedarf einen Punkt überspringen. Ein übersprungener Punkt wird als übersprungen markiert, nicht rot. **Verbleibende testen** misst die Punkte, die noch nicht gemessen oder die übersprungen wurden.

Mit **Excel-Bericht exportieren** übertragen Sie die Ergebnisse in eine Excel-Datei. Der Bericht hat drei Tabellenblätter: die Ergebnisse der einzelnen Punkte, eine Übersicht und eine Karte der Platine mit bestandenen und nicht bestandenen Punkten.

## Teil E: Oszilloskop und Multimeter

### 14. Oszilloskop

![Oszilloskop-Modus](images/de/oscilloscope-mode.png)

Im Oszilloskopmodus gibt das Gerät kein Signal aus, die Sonden messen nur Signale von außen. Die Eingänge vertragen Spannungen bis ±50 V. Kanal 1 wird in Cyan, Kanal 2 in Gelb gezeichnet. Das sind dieselben Farben wie bei Sonde 1 und Sonde 2 im Kennlinientest.

Die Zeitbasis lässt sich zwischen 1 µs/div und 2 s/div einstellen. Die Abtastrate stellt die App passend zur Zeitbasis selbst ein und zeigt sie auf dem Bildschirm an. Bei 5 ms/div und schnelleren Zeitbasen erfasst das Gerät das Signal mit hoher Geschwindigkeit in einzelnen Abschnitten. Mit einem eingeschalteten Kanal erreicht die Rate bis zu 857 kS/s, mit zwei Kanälen bis zu 428 kS/s pro Kanal. Bei 10 ms/div und langsameren Zeitbasen läuft das Signal ohne Unterbrechung, und zur Verringerung des Rauschens wird über mehrere Abtastwerte gemittelt. Bei den schnellsten Zeitbasen wird der DC-Pegel weniger genau gelesen. Für genaue DC-Spannungsmessungen verwenden Sie den Multimetermodus.

#### Trigger und Anzeige

Die Schaltfläche **AUTO** stellt Zeitbasis, vertikalen Maßstab, Position und Triggerpegel selbst passend zum Signal ein. Findet sie kein brauchbares Signal, lässt sie den Maßstab auf einem sicheren, großen Bereich.

Bei den Triggermodi aktualisiert **Auto** die Anzeige auch ohne Trigger. **Normal** aktualisiert die Anzeige nur, wenn ein Trigger kommt. **Einzeln** erfasst beim nächsten Trigger ein einzelnes Bild und hält dann an. Die Schaltfläche **50 %** setzt den Triggerpegel genau in die Mitte des Signals. Die Nulllinie und die Triggermarke können Sie mit der Maus verschieben.

**Mittelung** zeigt bei einem sich wiederholenden Signal den Mittelwert der letzten 4, 16, 64 oder 256 Erfassungen und verringert so das Rauschen. In den Mittelwert gehen nur getriggerte Erfassungen ein. Eine Anzeige wie „Mitt. 12/64“ auf dem Bildschirm zeigt, wie viele Erfassungen gesammelt wurden. Die Funktion ist anfangs ausgeschaltet.

**Interpolation** legt fest, wie bei den schnellsten Zeitbasen der Bereich zwischen den Abtastwerten gezeichnet wird. **Linear** verbindet die Abtastwerte mit geraden Linien. **sin(x)/x** zeichnet weicher und näher am tatsächlichen Signal. Anfangs ist Linear gewählt.

#### Weitere Werkzeuge

Wenn **CH1−CH2** eingeschaltet ist, wird die Differenzspannung zwischen Kanal 1 und Kanal 2 als eigene Kurve gezeichnet.

Wenn **Nachleuchten** eingeschaltet ist, bleiben die letzten Erfassungen als blasse Spuren auf dem Bildschirm. So erkennen Sie gelegentliche Störungen und Jitter leichter.

Mit **Referenzkurve** können Sie die Kurve auf dem Bildschirm speichern und über dem Live-Signal anzeigen. Speichern Sie die Kurve eines Punktes auf der intakten Platine mit **Aktuelle speichern** und sehen Sie sich danach denselben Punkt auf der defekten Platine an. Die gespeicherte Kurve erscheint auf dem Bildschirm als **REF**. Mit **Anzeigen** blenden Sie sie ein und aus, mit **Referenz löschen** löschen Sie sie.

Wenn **Statistik** eingeschaltet ist, steht in der Messleiste neben jedem Wert auch der kleinste und der größte Wert, der bis dahin aufgetreten ist.

#### Messwerte, Aufzeichnung und Export

Die Messleiste zeigt **Vpp**, **Mittel**, **Vrms** und **Frequenz**. Welche der insgesamt 11 Messwerte angezeigt werden, wählen Sie selbst. Spannungen werden in Volt mit bis zu drei Stellen nach dem Dezimalpunkt angezeigt.

**ANALYSE** hält den Live-Datenstrom an. Da die App im Hintergrund ständig die letzten 20 Sekunden aufzeichnet, können Sie in dieser Aufzeichnung zurückgehen und jeden gewünschten Moment vergrößern. Das Mausrad vergrößert die Stelle, an der sich der Mauszeiger befindet. Wenn Sie eine freie Fläche ziehen, verschieben Sie die Aufzeichnung in der Zeit. Mit den Schaltflächen **Vorheriger Triggerzeitpunkt** und **Nächster Triggerzeitpunkt** springen Sie zwischen den Triggerpunkten der Aufzeichnung hin und her. Die 20-Sekunden-Aufzeichnung gibt es bei 10 ms/div und langsameren Zeitbasen. Bei schnelleren Zeitbasen können Sie den zuletzt erfassten Abschnitt untersuchen.

Am Computer können Sie einige Funktionen auch über die Tastatur bedienen:

| Taste | Funktion |
| :--- | :--- |
| Leertaste | Hält den Datenstrom an oder setzt ihn fort |
| S | Einzelerfassung |
| ← / → | Geht in der Aufzeichnung zurück und vor |
| Pos1 / Ende | Springt zum Anfang und zum Ende der Aufzeichnung |
| + / − | Vergrößert, verkleinert |

Sie können ein Bild des Bildschirms als PNG-Datei und die angezeigten Daten als CSV-Datei speichern. Die Daten in der CSV-Datei können Sie mit Tabellenprogrammen oder KI-Werkzeugen auswerten.

### 15. Multimeter

![Multimeter-Modus](images/de/multimeter-mode.png)

Die beiden Sonden messen unabhängig voneinander und gleichzeitig Spannung. Ob die Spannung AC oder DC ist und welcher Messbereich passt, wählt das Gerät selbst. Die Werte werden in Volt mit drei Dezimalstellen angezeigt, zum Beispiel **0.068 V**. Der Schalter oben rechts auf jeder Sondenkarte schaltet den jeweiligen Kanal ein oder aus.

**REL** nimmt den Wert im Moment des Drückens als Null und zeigt danach nur noch die Differenz. **MIN/MAX** merkt sich den niedrigsten und den höchsten Wert während der Messung. **HOLD** hält den angezeigten Wert fest.

Auch in diesem Modus gibt das Gerät kein Signal aus. Achten Sie darauf, dass der Kanal, den Sie messen wollen, eingeschaltet ist. Eine freie Sonde kann Störungen aus der Umgebung aufnehmen und einen Wert ungleich null anzeigen. Das ist normal.

## Teil F: Einstellungen und Verbindung

### 16. Einstellungen

![Einstellungen](images/de/settings-device.png)

Die **Einstellungen** öffnen Sie über das Zahnradsymbol in der oberen Leiste. Hier wählen Sie die Sprache der App: Türkisch, Englisch, Deutsch, Spanisch oder Französisch.

In den Einstellungen finden Sie außerdem die Firmware-Version und die Seriennummer des Geräts, die Wi-Fi-Einrichtung und einen Link zu diesem Handbuch. Die Version der App sehen Sie im Bereich **Über**. Informationen zu Updates finden Sie in Abschnitt 19.

### 17. Nutzung über Wi-Fi

![Wi-Fi-Einrichtung](images/de/wifi-setup.png)

Sie können sich auf zwei Arten über Wi-Fi mit dem Gerät verbinden.

Bei **Mit Netzwerk verbinden** verbindet sich das Gerät mit dem Wi-Fi-Netzwerk bei Ihnen zu Hause oder am Arbeitsplatz. Ist Ihr Computer oder Smartphone im selben Netzwerk, wird das Gerät dort angezeigt, und Sie können sich in der App über Wi-Fi verbinden.

Bei **Eigenes Netzwerk senden** öffnet das Gerät ein eigenes Wi-Fi-Netzwerk, und Sie verbinden sich direkt mit diesem Netzwerk. Damit die App das Gerät findet, muss Ihr Smartphone oder Computer mit diesem Netzwerk verbunden sein. In diesem Netzwerk gibt es kein Internet. Solange Sie damit verbunden sind, kann Ihr Smartphone oder Computer über Wi-Fi nicht ins Internet.

#### Einrichtung in der App

1. Verbinden Sie das Gerät per USB und öffnen Sie **Einstellungen → Wi-Fi-Einrichtung**.
2. Wählen Sie die Verbindungsart und geben Sie den Namen und das Passwort des Netzwerks ein. Bei **Eigenes Netzwerk senden** muss das Passwort mindestens 8 Zeichen lang sein. Wenn Sie es leer lassen, hat das Netzwerk kein Passwort.
3. Wenn Sie **Mit Netzwerk verbinden** gewählt haben, können Sie **IP-Adresse** auf **Automatisch** oder **Statisch** stellen. Für eine einfache Einrichtung lassen Sie **Automatisch** eingestellt. Wenn das Gerät immer unter derselben Adresse erreichbar sein soll, wählen Sie **Statisch** und geben IP-Adresse, Gateway und Subnetzmaske ein. Damit es keinen IP-Konflikt gibt, darf kein anderes Gerät in Ihrem Netzwerk diese Adresse verwenden.
4. Drücken Sie auf **An Gerät senden** und ziehen Sie danach das USB-Kabel ab.

Danach wartet die App, bis das Gerät dem Netzwerk beigetreten ist. Das kann bis zu 15 Sekunden dauern. Sobald das Gerät in der Wi-Fi-Liste erscheint, drücken Sie auf **Verbinden**. Die App verbindet sich dann über das Netzwerk mit dem Gerät.

Wird das Gerät im Netzwerk nicht gefunden, zeigt die App eine Warnung. Prüfen Sie in diesem Fall, ob das Gerät eingeschaltet ist, ob das USB-Kabel abgezogen ist und ob der Computer im selben Netzwerk ist wie das Gerät.

#### Einrichtung im Browser

Ein Gerät ohne Wi-Fi-Einstellungen oder mit zurückgesetzten Einstellungen sendet ein Netzwerk ohne Passwort mit dem Namen **KMY MMD-100**. Verbinden Sie sich bei abgezogenem USB-Kabel mit Ihrem Smartphone oder Computer mit diesem Netzwerk. Die Einrichtungsseite öffnet sich von selbst. Falls nicht, geben Sie im Browser **192.168.4.1** ein.

#### Wenn das Gerät nicht in der Liste erscheint

Manche Router erlauben nicht, dass sich die Geräte im Netzwerk gegenseitig sehen. Dann können Sie die IP-Adresse des Geräts von Hand eingeben. Am Computer verwenden Sie dafür das Symbol **Manuelle IP-Adresse**. Unter Android befindet sich dieses Feld unten im Verbindungsbildschirm. Die Adresse finden Sie in der Liste der verbundenen Geräte Ihres Routers. Wenn Sie eine statische IP-Adresse vergeben haben, geben Sie diese Adresse ein.

Das Gerät nimmt immer nur eine Verbindung gleichzeitig an. Ist bereits ein anderer Computer oder ein anderes Smartphone verbunden, erscheint das Gerät in der Liste als **BESETZT**.

Bricht die Wi-Fi-Verbindung ab, verbindet sich die App von selbst wieder. War die Unterbrechung kürzer als 30 Sekunden, wird auch der Testausgang mit denselben Einstellungen wieder eingeschaltet, und auf dem Bildschirm erscheint ein Hinweis. Nach einer längeren Unterbrechung bleibt der Ausgang ausgeschaltet; schalten Sie ihn selbst wieder ein, um fortzufahren.

**Einstellungen zurücksetzen** löscht die gespeicherten Wi-Fi-Einstellungen des Geräts. Das Gerät sendet danach wieder das Netzwerk **KMY MMD-100**.

### 18. Nutzung auf Smartphone und Tablet

Die Android-App bietet alle Funktionen für Messung, Vergleich und Platinentest, die es auch am Computer gibt.

Wenn Sie zu einer anderen App wechseln oder der Bildschirm ausgeht, bleibt die Verbindung zum Gerät bestehen, und ein eingeschalteter Testausgang bleibt eingeschaltet. Schalten Sie den Ausgang aus, bevor Sie das Bauteil berühren. Wenn Sie die App aus der Liste der zuletzt verwendeten Apps entfernen, wird auch die Verbindung beendet.

Die Statusleiste oben auf dem Bildschirm öffnet sich, wenn Sie sie antippen oder nach unten ziehen. Hier sehen Sie den Verbindungsstatus, Warnungen und, falls eine Einstellung gesperrt ist, den Grund dafür. Hier finden Sie auch die Schnellzugriffe **Werkzeuge**, **Einstellungen** und **Verbinden / Trennen**. Bei einer wichtigen Warnung öffnet sich die Leiste von selbst.

Die Bedienleiste unten öffnet sich, wenn Sie sie antippen oder nach oben ziehen, und bleibt auf der Höhe, auf der Sie sie loslassen. In dieser Leiste finden Sie die Messeinstellungen, die Auswahl zwischen Kennlinientest, Oszilloskop und Multimeter sowie Schnellzugriffe für Spannung, Frequenz und Strombereich.

![Mobile Oberfläche](images/de/mobile-interface.png)

**Vergleich**, **Platinenaufzeichnung** und **Platinentest** finden Sie im Menü **Werkzeuge**. Die allgemeinen Einstellungen finden Sie unter **Einstellungen**. Im Verbindungsbereich können Sie das Netzwerk durchsuchen, sich mit dem eigenen Netzwerk des Geräts verbinden oder die IP-Adresse von Hand eingeben.

Auf dem Smartphone liegen Platinenprojekte, Excel-Berichte und Oszilloskop-Aufzeichnungen im eigenen Ordner der App (`Android/data/com.kmy.mmd100/files`). Das Foto der Platine wählen Sie aus der Galerie. Wenn ein Excel-Bericht oder eine Oszilloskop-Aufzeichnung erstellt wurde, erscheint unten auf dem Bildschirm eine Meldung. Mit der Schaltfläche **Teilen** in dieser Meldung können Sie die Datei per E-Mail, mit einer Messenger-App oder an Drive senden. Sie erreichen diese Dateien auch, wenn Sie das Smartphone per USB-Kabel mit einem Computer verbinden.

Die Firmware des Geräts lässt sich nicht vom Smartphone aus aktualisieren, die mobile App selbst aber schon. Wenn eine neue Version erscheint, lädt die Update-Schaltfläche in den **Einstellungen** die neue Version herunter, und Sie bestätigen die Installation in dem Fenster, das das Smartphone öffnet.

### 19. Updates

Der Update-Bereich in den **Einstellungen** prüft, ob es neue Versionen der App und der Firmware des Geräts gibt. Während der Aktualisierung schließt sich die App und öffnet sich mit der neuen Version wieder. Das ist normal.

Für ein Update der App muss das Gerät nicht verbunden sein. Die Firmware des Geräts wird dagegen nur am Computer und mit angeschlossenem USB-Kabel aktualisiert. Über Wi-Fi oder vom Smartphone aus ist das nicht möglich.

Für die Suche nach Updates ist eine Internetverbindung nötig. Ohne Internet zeigt die App eine Warnung, und es kann kein Update durchgeführt werden.

## Teil G: Technische Daten und Fehlerbehebung

### 20. Technische Daten

| Merkmal | Wert |
| :--- | :--- |
| Testspannung | Höchstens ±15 V (Spitze) |
| Teststrom | Höchstens ±15 mA |
| Testfrequenz | 1 Hz – 1 kHz |
| Sondeneingänge | 2 aktive + 2 Masse |
| Kanäle für Oszilloskop und Multimeter | 2 |
| Eingangsspannungsbereich | ±50 V |
| Bandbreite des Oszilloskops | 50 kHz |
| Abtastrate | 857 kS/s mit einem Kanal, 428 kS/s pro Kanal mit zwei Kanälen |
| Zeitbasis | 1 µs/div – 2 s/div |
| Fortlaufende Aufzeichnung | Letzte 20 Sekunden (bei 10 ms/div und langsameren Zeitbasen) |
| Verbindung | USB-C, Wi-Fi |
| Versorgung | 12-V-Netzteil |

#### Sicherheit

* Schalten Sie vor dem Kennlinientest die Versorgung der Platine ab und warten Sie, bis große Kondensatoren entladen sind.
* Ein Testsignal wird nur im Kennlinientest ausgegeben. Im Oszilloskop- und Multimetermodus gibt das Gerät kein Signal aus.
* Legen Sie im Oszilloskop- und Multimetermodus höchstens ±50 V an die Sonden an.
* Die runde rote Not-Aus-Schaltfläche neben der Ausgangsschaltfläche schaltet den Testausgang sofort ab.
* Der Testausgang lässt sich erst einschalten, wenn das Gerät seine Startvorbereitung abgeschlossen hat. Etwa 15 Sekunden, nachdem das Gerät Strom bekommen hat, können Sie den Ausgang einschalten.
* Das Gerät ist nicht für die Messung von Netzspannung gebaut. Verbinden Sie die Sonden nicht mit Steckdosen oder Hochspannungsleitungen.

### 21. Fehlerbehebung

**Das Gerät erscheint nicht in der Liste.** Prüfen Sie, ob das 12-V-Netzteil angeschlossen ist, und kontrollieren Sie das USB-Kabel und den USB-Anschluss des Computers. Wenn Sie Wi-Fi verwenden, stellen Sie sicher, dass Computer und Gerät im selben Netzwerk sind. Geben Sie die IP-Adresse bei Bedarf von Hand ein.

**Ich bin verbunden, aber die Einstellungen sind gesperrt.** Das Gerät bereitet sich beim Start 13-15 Sekunden lang vor. Danach wird die Sperre aufgehoben.

**Der Testausgang lässt sich nicht einschalten.** Warten Sie, bis die Startvorbereitung abgeschlossen ist. Lässt er sich dann immer noch nicht einschalten, ziehen Sie das Netzteil ab und stecken Sie es wieder ein. Besteht das Problem weiter, schreiben Sie uns.

**Die Warnung „Das Gerät hat den Ausgang selbst abgeschaltet“ erscheint.** Wenn die Verbindung einige Sekunden unterbrochen ist, schaltet das Gerät zur Sicherheit den Testausgang ab. Schalten Sie den Ausgang wieder ein und machen Sie dort weiter, wo Sie aufgehört haben.

**Die Warnung „Die Verbindung zum Gerät wurde unterbrochen“ erscheint.** Das bedeutet, dass die Verbindung länger unterbrochen war. Drücken Sie auf **Verbinden**, um sich erneut zu verbinden.

**Die Kurve ist eine flache, waagerechte Linie.** Prüfen Sie den Kontakt der Sonde, die Testspannung und den Strombereich. Erhöhen Sie die Spannung um eine Stufe oder wechseln Sie in den Bereich **Empfindlich**.

**Es wird KEINE MESSUNG angezeigt.** Stellen Sie sicher, dass die Sonde wirklich Kontakt hat. Versuchen Sie bei Bauteilen, die sehr wenig Strom ziehen, den Bereich **Empfindlich**.

**Es wird BESETZT angezeigt.** Ein anderer Computer oder ein anderes Smartphone ist mit dem Gerät verbunden. Beenden Sie die Verbindung dort.

**Die Messwerte driften.** Ziehen Sie das Netzteil ab und stecken Sie es wieder ein. Wenn die Messwerte weiter driften, schreiben Sie uns für technische Hilfe eine E-Mail.

**Die Kurve im Oszilloskop sieht verzerrt aus.** Wählen Sie eine passende Zeitbasis für das Signal oder drücken Sie auf **AUTO**. Bei sehr langsamen Zeitbasen werden schnell wechselnde Signale gemittelt und wirken abgeflacht.

**Das Smartphone findet das Gerät nicht.** Stellen Sie sicher, dass Smartphone und Gerät im selben Netzwerk sind. Wenn das Gerät sein eigenes Netzwerk sendet, muss das Smartphone mit diesem Netzwerk verbunden sein.

**Das Android-Update lässt sich nicht installieren („App nicht installiert“).** Deinstallieren Sie die alte Version und installieren Sie die neue Version von der Versionsseite. Beim Deinstallieren werden auch die Platinenprojekte und Berichte auf dem Smartphone gelöscht. Wenn Sie wichtige Dateien haben, sichern Sie diese vorher.

### 22. Kontakt

Bei Fragen und für Unterstützung erreichen Sie uns hier:

* E-Mail: [kmyelectronics.eu@gmail.com](mailto:kmyelectronics.eu@gmail.com)
* [GitHub-Produktseite](https://github.com/kmyelectronicseu-png/kmy-mmd1)
* YouTube: [KMY Electronics](https://www.youtube.com/@KMYELECTRONICS)
