# Pegel – Mischpult für Windows

**🇩🇪 Deutsch** · [🇬🇧 English](README.en.md) · [🇹🇷 Türkçe](README.tr.md)

Mit Pegel regelst du Spiel, Browser, Musik und Discord **einzeln für dich**. Wer deinen **Discord-Stream** schaut, hört Spiel und Programme trotzdem **in voller Lautstärke**. Dazu kommen ein Mikrofon mit Profi-Effekten, ein Kopfhörer-Equalizer und die Steuerung von BEACN-Geräten ohne BEACN-App.

**Download:** [Pegel.zip (neueste Version)](https://github.com/kaeyner/pegel/releases/latest/download/Pegel.zip) · [Alle Versionen](https://github.com/kaeyner/pegel/releases)

---

## Inhalt
1. [Installieren und starten](#1-installieren-und-starten)
2. [Der Start-Check](#2-der-start-check)
3. [So funktioniert Pegel](#3-so-funktioniert-pegel)
4. [Die Seiten im Überblick](#4-die-seiten-im-überblick)
5. [Discord richtig einstellen](#5-discord-richtig-einstellen)
6. [Windows richtig einstellen](#6-windows-richtig-einstellen)
7. [Clips aufnehmen](#7-clips-aufnehmen)
8. [BEACN Mic und Mix Create](#8-beacn-mic-und-mix-create)
9. [Updates](#9-updates)
10. [Wenn etwas nicht klappt](#10-wenn-etwas-nicht-klappt)
11. [Pegel beenden oder entfernen](#11-pegel-beenden-oder-entfernen)
12. [Für Bastler: selbst weiterbauen](#12-für-bastler-selbst-weiterbauen)

---

## 1. Installieren und starten

1. **Pegel.zip** herunterladen (Link oben).
2. Rechtsklick auf die zip → **„Alle extrahieren“**. Den Ordner an einen festen Platz legen, zum Beispiel unter `Dokumente\Pegel`. Nicht im Download-Ordner lassen, wenn du ihn dort öfter aufräumst.
3. Im Ordner **„Pegel starten“** doppelklicken.
   - Fragt Windows „Der Computer wurde durch Windows geschützt“: auf **„Weitere Informationen“** → **„Trotzdem ausführen“**. Pegel ist digital signiert („Pegel“), aber noch nicht bei Microsoft als bekannt registriert, deshalb fragt Windows beim ersten Mal nach.
4. Pegel öffnet sich in einem eigenen Fenster und beginnt mit dem **Start-Check**.

**Voraussetzung:** Windows 11 oder ein aktuelles Windows 10. Sonst muss nichts installiert werden.

Pegel läuft danach unten rechts neben der Uhr (Taskleisten-Symbol). Ein Klick darauf öffnet das Fenster. Schließt du das Fenster, läuft Pegel sparsam im Hintergrund weiter.

---

## 2. Der Start-Check

Der Start-Check ist eine Checkliste, die dich **Schritt für Schritt** durch alles führt, was für perfekten Ton nötig ist. Du findest ihn links im Menü unter **„Start-Check“** und in den Einstellungen.

- Beim allerersten Start öffnet Pegel ihn von selbst.
- Was Pegel selbst prüfen kann (zum Beispiel ob Discord das richtige Mikrofon nutzt), hakt es **von allein ab**.
- Den Rest hakst du mit **„Erledigt“** ab. Optionale Punkte kannst du mit **„Brauche ich nicht“** wegklicken.
- Der nächste offene Schritt ist blau umrandet. **„Zum nächsten Schritt“** springt direkt hin.
- **„Von vorn“** öffnet alle selbst abgehakten Punkte wieder.

Die Punkte passen sich deinem PC an. Mit einem BEACN Mic geht es zum Beispiel um das Mic statt um virtuelle Kabel.

| Schritt | Worum es geht |
|---|---|
| So funktioniert Pegel | Was die Balken „Ich“ und „Stream“ bedeuten |
| Stream-Schutz einrichten | Damit der Stream immer voll laut ist (siehe [3](#3-so-funktioniert-pegel)) |
| Richtiges Hörgerät | Worüber du hörst |
| Windows-Standardgeräte | Kopfhörer und Mikrofon als Standard in Windows |
| BEACN übernehmen | Nur mit BEACN-Geräten |
| Mikrofon automatisch einstellen | Pegel misst dein Mikrofon und stellt es ein |
| Mikrofon in Windows auf 100 % | Mit einem Klick |
| Discord nimmt das richtige Mikrofon | Prüft Pegel live, sobald du im Sprachkanal bist |
| Discord-Einstellungen | Siehe [5](#5-discord-richtig-einstellen) |
| Windows spielt dein Mikrofon nicht selbst ab | Sonst landet deine Stimme im Stream |
| Windows macht nichts leiser | Siehe [6](#6-windows-richtig-einstellen) |
| Pegel mit Windows starten | Damit der Stream-Schutz nach jedem Neustart läuft |
| Tastenkürzel, Clips, Streamen, Kanäle, Profile | Die Feinheiten |

---

## 3. So funktioniert Pegel

### Zwei Lautstärken: „Ich“ und „Stream“
Im **Mixer** hat jeder Kanal (Spiel, Browser, Musik …) zwei Balken:

- **Ich**: Wie laut **du** etwas hörst. Den stellst du ein.
- **Stream**: Wie laut es die Zuschauer in deinem **Discord-Stream** hören. Normal bleibt der Balken fest auf 100 % (Schloss-Symbol). Ist dir im Stream etwas zu laut, zum Beispiel die Musik, tippst du auf das **Schloss über dem Balken**. Dann kannst du den Kanal **nur im Stream** leiser machen (bis 10 %), du selbst hörst ihn unverändert. Noch mal aufs Schloss tippen sperrt den Balken wieder, der Wert bleibt. Ist etwas leiser gestellt, steht die Zahl in Orange, und oben im Mixer siehst du, welche Kanäle betroffen sind. Doppelklick auf den offenen Balken stellt wieder 100 % ein.

So kannst du dir das Spiel leise stellen, um deine Freunde gut zu verstehen, und im Stream ist es trotzdem gut zu hören.

### Der Stream-Schutz (die Technik dahinter, kurz)
Pegel legt deine Programme auf ein Gerät, das du nicht benutzt (das **„stille Gerät“**, zum Beispiel den Ton deines Monitors), und schaltet es stumm. Dort nimmt Discord sie in voller Lautstärke auf. Gleichzeitig spielt Pegel dir alles in **deiner** Lautstärke auf dem Kopfhörer vor, und zwar so, dass es nicht ein zweites Mal im Stream landet.

- Ein freies Gerät findet Pegel meistens selbst: den Ton von Monitor oder Fernseher (HDMI/DisplayPort), einen Digitalausgang oder die Lautsprecher-Buchse des Mainboards.
- Gibt es keins (zum Beispiel, weil du nur über ein Headset am BEACN Mic hörst), hilft das kostenlose [VB-CABLE](https://vb-audio.com/Cable/). Pegel bietet dann in der Einrichtung den Knopf **„VB-CABLE installieren“** an: Es lädt das offizielle Paket, Windows fragt einmal nach Erlaubnis, danach geht es von selbst weiter. Taucht das Gerät nicht auf, PC neu starten. Mit **„Ohne Stream-Schutz weiter“** kannst du den Schritt auch überspringen, dann hört der Stream alles so laut wie du.
- **VB-CABLE ist nur nötig, wenn es kein freies Gerät gibt.** Wer über die Klinke am Mainboard hört und einen Monitor mit Ton hat, braucht es nicht. Ab 2.35.0 bietet die Einrichtung VB-CABLE trotzdem immer an („Lieber ein eigenes, unsichtbares Gerät?“), zum Beispiel wenn du den Ton deines Monitors frei halten oder **7.1-Raumklang** willst. Danach ist „CABLE Input“ gleich als stilles Gerät ausgewählt.
- Programme, die schon liefen, als du den Stream-Schutz eingeschaltet hast, müssen eventuell **einmal neu gestartet** werden. Pegel sagt dir dann, welche.

### Was nie umgeleitet wird
Discord (außer mit „Discord in Clips voll“, siehe [7](#7-clips-aufnehmen)), OBS, Voicemeeter, TeamSpeak, Wave Link, SteelSeries Sonar und die BEACN-App. Diese Programme hört Pegel nur an, verändert sie aber nicht.

---

## 4. Die Seiten im Überblick

### Mixer
- Ein Streifen pro Kanal, dazu **Ausgang** (deine Gesamtlautstärke) und **Mikrofon**.
- **Programme in Kanäle ziehen:** Das Programm-Symbol unten im Streifen mit der Maus in einen anderen Kanal ziehen. Neue Programme sortiert Pegel selbst ein (Discord → Chat, Browser → Browser, Spotify → Musik …). Ein Programm taucht erst auf, wenn es einmal Ton abgespielt hat. Bis dahin steht im Kanal „Programm hierher ziehen“.
- **Discord-Töne (ab 2.25.0):** Discord spielt Beitreten, Verlassen und Nachrichten aus einem eigenen Prozess ab. Pegel zeigt sie deshalb als eigenes Programm **„Discord-Töne“**. Liegen sie im Chat-Kanal, hat der Chat einen zweiten Balken **„Töne“** (Glocke), ab 2.25.1 immer, auch bevor der erste Ton kam: Damit stellst du die Töne leiser oder lauter, ohne die Stimmen zu ändern. Der „Ich“-Balken regelt beides zusammen. Discord selbst hat dafür keinen Regler, nur an/aus unter Einstellungen → Benachrichtigungen → Sounds.
- Unter jedem Regler ist Platz für zwei Programme. Hat ein Kanal mehr, kannst du in dem Feld blättern. So bleiben alle Regler gleich hoch.
- **Viele Kanäle:** Passen nicht alle Kanäle neben die Seitenleiste, zeigt sie nur noch Symbole (Name beim Darüberfahren). Reicht der Platz dann immer noch nicht, sind die Kanäle genau so breit, dass nur ganze Kanäle zu sehen sind. Die übrigen erreichst du durch seitliches Wischen oder Blättern, es rastet Kanal für Kanal ein.
- **„+“** legt einen neuen Kanal an, **„…“** benennt ihn um, gibt ihm Farbe (auch jede eigene über das bunte Farbfeld) und Symbol oder löscht ihn.
- **Große Bildschirme:** Im Vollbild (ab etwa 1900 × 1000 Bildpunkten) nutzen die Regler die ganze Breite. Darunter erscheinen Statuskacheln: Discord-Stream (geschützte Programme), **Zustand** (ab 2.40: die Ampel aus den Einstellungen als Kachel mit grünem, orangem oder rotem Punkt, dem wichtigsten Hinweis und einem Balken, wie weit die Einrichtung ist; ein Klick öffnet die Einstellungen), **Gerade zu hören** (die drei lautesten Programme mit Pegel), Mikrofon (sprichst du, stumm, Kompressor), **Abstand** (ab 2.41, nur wenn „Abstand automatisch ausgleichen“ auf der Mikrofon-Seite an ist: Nah, Mittel oder Weit mit dem Farbstrich von Grün bis Rot und wie viel Pegel dich gerade anhebt; ein Klick öffnet die Mikrofon-Seite. Dafür fällt im normalen Vollbild die Uhr weg, ab etwa 2300 Bildpunkten Breite bleibt sie), Wiedergabe (Gerät, Lautstärke, ob der Ton stabil läuft) sowie Uhrzeit, Datum und aktives Profil. Lange Gerätenamen stehen in zwei Teilen da: groß der Name, klein darunter der Zusatz in Klammern. Mit eingeschalteten **Effekten** leuchten die Kacheln in ihrer Farbe heller, wenn etwas passiert. Beim Sprechen und bei den lautesten Programmen glitzert es, und ein grüner Punkt atmet, solange der Stream alles hört. Auch in kleineren Fenstern (ab etwa 880 Bildpunkten Höhe, z. B. ein halber Bildschirm) erscheinen die Kacheln, dann etwas kleiner, und die Regler werden dafür kürzer: In mittelbreiten Fenstern fehlt die Uhr, in schmalen zusätzlich die Wiedergabe. Ist das Fenster schmal, aber hoch, stehen alle Kacheln in zwei Reihen. In niedrigen Fenstern und auf breiten, flachen Bildschirmen (z. B. einer Touch-Leiste) bleiben sie ausgeblendet, damit die Regler genug Platz haben.
- Die **Pegelanzeige** neben jedem Regler steigt schnell und fällt sanft. Ein kleiner Strich zeigt kurz die letzte Spitze, rot heißt: Es war sehr laut.
- **An/Stumm** unten am Streifen. Stumm gilt nur für dich, der Stream hört weiter.
- Oben rechts: das **Profil** wechseln und der Zustand des Stream-Schutzes.
- Beim Mikrofon: **„Stream an/aus“**. Ob deine Stimme zusätzlich im Discord-Stream zu hören sein soll (Standard: aus, weil man dich im Sprachkanal ohnehin hört).

### Programme
Jedes Programm einzeln: eigener Regler (zusätzlich zum Kanal), stumm, Kanal wählen und mit dem Schild-Symbol den Stream-Schutz nur für dieses Programm an- oder ausschalten. Darunter steht, was mit dem Programm gerade passiert, zum Beispiel „Stream hört es voll“ oder „Bitte einmal neu starten“.

Auch die **Systemklänge** von Windows (Benachrichtigungen, Fehlertöne) tauchen als eigenes „Programm“ auf und lassen sich so leiser stellen oder stummschalten. Einen Stream-Schutz gibt es für sie nicht, nur die Lautstärke für dich.

### Mikrofon
**Ohne BEACN Mic** bearbeitet Pegel deine Stimme selbst:
- **Automatisch einstellen:** Pegel hört gut 10 Sekunden zu (still sein, leises Rauschen im Kopfhörer, dann sprechen) und stellt Verstärkung, Rauschsperre, Kompressor, Echo-Schutz, Klangfarbe und Hintergrundfilter passend ein.
- **Klang:** Natürlich, Klar, Bassig, Warm, Podcast oder Studio (warm und satt, angelehnt an ein Shure SM7B).
- **Mikrofon-Effekte:** Damit Discord die bearbeitete Stimme bekommt, schickt Pegel sie an ein virtuelles Kabel (z. B. VB-CABLE). In Discord wählst du dann „CABLE Output“ als Mikrofon. Ohne Kabel hört Discord dein Mikrofon unbearbeitet, das geht auch.
- **Mikrofon-Kanal:** Für Soundkarten, bei denen das Mikrofon nur links oder rechts ankommt.
- **Hintergrundgeräusche entfernen** (Aus, Leicht, Mittel, Stark, Maximal): Ab 2.30 arbeitet hier eine KI (RNNoise, wie sie auch in OBS steckt). Sie erkennt deine Stimme und filtert alles andere heraus. Eine Vorstufe nimmt zuerst gleichmäßiges Rauschen weg (Lüfter, Brummen, Klimaanlage). Ab **„Stark“** verschwinden auch Tastatur und Maus, und in Sprechpausen schließt eine Sperre, die nur bei erkannter Stimme öffnet. **„Maximal“** ist so stark wie Krisp: Nur deine Stimme kommt durch, auch leisere Stimmen weiter weg im Raum lässt Pegel draußen, sobald es deine Stimme ein paar Sekunden gehört hat. Verzögerung etwa 40 ms. Nutzt du das, schalte Krisp in Discord aus. Tastatur oder andere Stimmen genau in dem Moment, in dem du sprichst, kann auch die KI nicht ganz entfernen, sie werden aber deutlich leiser. Ab 2.33 klingt die Stimme dabei natürlicher: Die Sperre schaut 20 ms voraus (leise Wortanfänge wie „s“, „f“ oder „h“ bleiben dran), hält bei Zischlauten und Wortenden länger offen und schließt danach weich statt abrupt. Die Vorstufe filtert nur noch „mittel“, damit nichts doppelt weggefiltert wird. Im Test wurden bei „Maximal“ nur noch ein Drittel so viele Stellen abgeschnitten wie vorher, die Pausen bleiben trotzdem still. Ganz am Ende sitzt immer ein Begrenzer, damit deine Stimme nie übersteuert oder plötzlich zu laut wird.
- **Rauschsperre**, **Kompressor**, **Lautstärke-Ausgleich**, **S-Laute zähmen**, **Bass**, **Klarheit**, **Klangfarbe** (Equalizer).
- **Lautstärke-Ausgleich** hält deine Stimme auf gleichmäßiger Lautstärke, auch wenn du näher ans Mikro gehst oder dich zurücklehnst. Er regelt langsam über Sekunden (anders als der Kompressor, der kurze Spitzen glättet). Standardmäßig an. Wenn Freunde sagen „mal lauter, mal leiser“, ist das der richtige Regler.
- **Mithören:** Deine eigene Stimme leise im Kopfhörer.
- **Echo-Schutz:** Wenn andere reden, lässt Pegel nur deine Stimme durch, nicht ihren Ton aus deinem Kopfhörer.

**Mit BEACN Mic** zeigt die Seite oben eine leuchtende Karte **„BEACN Mic erkannt“** und alles wird direkt im Mic eingestellt, auch das Licht. Siehe [8](#8-beacn-mic-und-mix-create).

**Hintergrundgeräusche mit BEACN Mic:** Gleich unter „Deine Stimme“ wählst du, wie stark gefiltert wird. **Leicht**, **Mittel** und **Stark** filtert ab 2.48 ebenfalls Pegels KI, sobald Discord über „Voice Chat Mic“ läuft (siehe unten): Leicht sanft, Mittel macht Tastatur und Maus deutlich leiser, Stark hat zusätzlich eine Sperre, die das Mic nur öffnet, wenn du sprichst. Der Filter im Mic selbst nimmt nur gleichmäßiges Rauschen weg (Lüfter, Brummen), gegen Tippen und Klicks hilft er nicht. Ohne diesen Weg stellt Pegel Leicht, Mittel und Stark wie bisher direkt im Mic ein (Rauschunterdrückung 35, 65 oder 100 %). Hört man bei dir trotzdem zu viel, nimm **„Maximal (KI)“**: Dann nimmt Pegel dein BEACN Mic auf, filtert es mit derselben KI wie oben und gibt die Stimme über **VB-CABLE** an Discord weiter. Fehlt VB-CABLE, installiert Pegel es auf Knopfdruck, danach schaltet sich „Maximal (KI)“ von selbst ein. In Discord wählst du dann einmal **„CABLE Output“** als Eingabegerät, die Karte zeigt, ob das passt. Krisp in Discord brauchst du dann nicht mehr. Wählst du später wieder Leicht, Mittel oder Stark, stellt Pegel alles zurück, und Discord gehört wieder auf „Microphone (BEACN Mic)“. Ist VB-CABLE bei dir schon als stilles Gerät für den Stream-Schutz belegt, brauchst du ein zweites virtuelles Kabel (z. B. „VB-CABLE A+B“). **Mit BEACN Mix Create brauchst du gar kein VB-CABLE:** Der Mix Create hat einen eingebauten Weg. Pegel schickt die gefilterte Stimme an „Mic Relay“, und in Discord wählst du **„Voice Chat Mic (BEACN Mix Create)“** als Eingabegerät. Weil der Mix Create die Stimme auf diesem Weg etwa 14 dB leiser macht, hebt Pegel sie vorher an, mit einem Begrenzer gegen Übersteuern. Ab 2.33 misst Pegel selbst, wie viel leiser der Weg wirklich ist (es vergleicht, was es abspielt, mit dem, was in „Voice Chat Mic“ ankommt, solange Discord zuhört), und gleicht genau das aus, langsam und ohne Sprung. So klingt die Stimme auch beim BEACN Mic ohne Mix Create weder zu leise noch gepresst. **Auch das BEACN Mic allein (ohne Mix Create) hat diesen Weg:** Dann wählst du in Discord **„Voice Chat Mic (BEACN Mic)“**. Kommt dort nichts an, tippe in der Karte auf „Lieber VB-CABLE nehmen“. **Discord fest über „Voice Chat Mic“:** Gibt es diesen eingebauten Weg, reicht Pegel deine Stimme immer dorthin weiter, auch bei Aus, Leicht, Mittel und Stark (dann ohne eigene Effekte, den Klang macht das Mic). So stellst du Discord nur einmal auf „Voice Chat Mic“ und musst für „Maximal (KI)“ nie wieder umstellen. Einmessen, Klang, Abstand-Ausgleich und „Raum offen“ wirken weiter direkt im Mic. Pegel muss dafür laufen. Mit dem Schalter unten in der Karte „Hintergrundgeräusche entfernen“ lässt sich das abschalten, dann gehört Discord wieder auf „Microphone (BEACN Mic)“.

**Raum offen** (mit und ohne BEACN Mic): Für Abende, an denen mehrere Leute bei dir im Raum sind und alle zu hören sein sollen. Ein Klick (oder das Tastenkürzel, Standard Strg+Alt+F11) schaltet Geräusch-Sperre und Rauschunterdrückung aus, hebt die Verstärkung etwas an und lässt den Kompressor früher zufassen, damit auch Stimmen weiter weg gut ankommen. Ohne BEACN Mic hebt der Lautstärke-Ausgleich zusätzlich bis 18 dB an. Die Karte leuchtet dann orange. Ein zweiter Klick stellt genau deine vorherigen Einstellungen wieder her. Das Tastenkürzel geht auch, wenn das Pegel-Fenster zu ist.

**Abstand automatisch ausgleichen** (mit und ohne BEACN Mic): Lehnst du dich zurück oder drehst du dich weg, kommt deine Stimme leiser an. Ist der Schalter an, vergleicht Pegel beim Reden laufend, wie laut du gerade ankommst, mit dem, wie du nah am Mic klingst (das lernt Pegel in den ersten Sekunden von selbst, sprich dafür einfach normal in gewohntem Abstand). Kommst du leiser an, hebt Pegel deine Stimme langsam um bis zu 8 dB an, mit BEACN Mic direkt im Mic (Verstärkung, dazu öffnet die Geräusch-Sperre etwas früher). Kommst du wieder näher, geht alles zurück, ab 2.33 schon nach etwa 0,3 Sekunden Reden und zügig (statt erst am Satzende), damit du nie plötzlich zu laut bist. Die Live-Anzeige zeigt **Nah**, **Mittel** oder **Weit** und wie viel gerade angehoben wird. Dabei zählt nur deine Stimme: Klicks, Tippen, Mausbewegungen oder ein knarzender Stuhl werden aussortiert, und als „weiter weg“ gilt erst, wenn mehrere Sätze hintereinander leiser ankommen. Gut zu wissen: Pegel hört nur die Lautstärke. Leiser sprechen gleicht es deshalb auch etwas aus, und mit mehr Abstand hört man immer auch mehr vom Raum. Ohne BEACN Mic wirkt es nur, wenn die Mikrofon-Effekte an sind. Während „Raum offen“ und beim Einmessen pausiert der Ausgleich. Was du selbst an der Verstärkung verstellst, nimmt Pegel als neue Grundlage. Nach dem Einmessen oder einem Klangwechsel lernt Pegel deinen Nah-Abstand neu, sprich dann kurz normal. Als „nah“ zählt deine typische Lautstärke, nicht ein einzelnes Lachen oder Rufen.

**Zusammenspiel mit „Maximal (KI)“:** Die KI-Sperre lässt nur deine eigene Stimme durch und richtet sich nach deiner normalen Lautstärke der letzten Sekunden. Nach dem Einmessen, einem Klangwechsel oder dem Einschalten lernt sie neu. Wird eindeutige Sprache länger als 1,5 Sekunden nur wegen der Lautstärke gesperrt, öffnet sie lieber, als dich abzuschneiden. Wirst du trotzdem ab und zu abgeschnitten: In Discord Krisp und die eigene Rauschunterdrückung ausschalten und bei der Eingabeempfindlichkeit „Automatisch bestimmen“ aus, Regler ganz nach links (siehe Discord-Tabelle). Sonst filtern zwei Programme hintereinander und Discord schneidet leise Silben selbst weg. Bleibt es abgehackt, obwohl Pegels Mikrofon-Anzeige durchgehend ausschlägt, liegt es meist an der Internetverbindung.

### Kopfhörer
- Oben zeigt eine leuchtende Karte, worüber du gerade hörst und welcher Klang an ist. Sie leuchtet und glitzert mit der Musik in der Farbe des Klangs.
- **Voreinstellungen:** Neutral, Mehr Bass, Bass-Boost, Schritte hören, Klare Stimmen, Musik, Film und Serien, Kino: Stimmen klar, Warm, Brillant, Höhen sanfter und Leise am Abend. Jede Kachel zeigt ihre Kurve.
- **Kino-Modus** (Aus, Leicht, Mittel, Stark, Maximal) ist für Filme und Serien gedacht. Stimmen werden lauter und klarer, laute Explosionen und Musik leiser, Flüstern lauter, damit du nicht ständig am Regler drehen musst. Er wirkt auf alles, was du über Pegel hörst, aber nicht auf den Stream, und funktioniert auch bei ausgeschaltetem Equalizer. Bei 5.1/7.1 hebt er den Mittelkanal an, bei Stereo die Mitte. Musik und Effekte von den Seiten, der Bass-Kanal und tiefe Töne (Explosionen) werden zusätzlich zurückgenommen, je höher die Stufe, desto mehr. Ist dir Musik oder Action noch zu laut, nimm „Maximal“. Ist er aus, schaltet ihn die Voreinstellung „Kino: Stimmen klar“ auf Mittel.
  - **Automatisch bei Filmen** (ab 2.38.0): Der Kino-Modus schaltet sich von selbst ein, sobald ein Videoprogramm (VLC, MPC, PotPlayer, Netflix-App, Filme & TV …) Ton macht oder ein Browser im Vollbild Ton macht (Netflix, YouTube, Disney+ im Browser). 5 Sekunden nach dem Ende geht er wieder aus. Die Stärke dafür wählst du darunter. Eine oben von Hand gewählte Stufe hat Vorrang.
  - **Vergleichen** (ab 2.38.0): Solange du „Gedrückt halten“ drückst, hörst du alles ganz ohne Bearbeitung, also ohne Kino-Modus, Equalizer, Korrektur, Raum und „gleich laut“. Loslassen, und alles ist wieder an.
- **Gleich laut** (ab 2.38.0):
  - *Alle Programme gleich laut:* YouTube, Spiel, Spotify und Co. kommen ähnlich laut an. Leise Programme werden sanft lauter (bis +9 dB), laute leiser. Deine Regler wirken weiter, Stille wird nicht angehoben. Nur für dich, der Stream bleibt unverändert.
  - *Freunde in Discord gleich laut:* Pegel gleicht leise und laute Stimmen in Discord an (bis +12 dB). Dafür muss Discord über Pegel laufen, also **„Discord in Clips voll“** an sein (der Knopf „Einschalten“ steht gleich daneben).
- **Korrektur für deinen Kopfhörer** (ab 2.38.0): Jeder Kopfhörer klingt anders. Auf [autoeq.app](https://autoeq.app) gibt es gemessene Korrekturen für tausende Modelle. Kopfhörer auswählen, als Equalizer-App „EqualizerAPO ParametricEq“ wählen, den Text mit „Preamp“ und „Filter 1 …“ kopieren und bei Pegel einfügen, dann „Übernehmen“. Pegel senkt vorher um den Preamp-Wert ab, damit nichts übersteuert. Mit dem Schalter an und aus, mit „Entfernen“ weg. Die Korrektur wirkt zusätzlich zum Equalizer.
- **Natürlicher Raum** (ab 2.38.0, Aus, Leicht, Mittel, Stark): Auf Kopfhörern klingt Musik oft „im Kopf“. Damit hört jedes Ohr ein wenig vom anderen, wie bei Lautsprechern. Entspannter bei langem Hören, am besten für Musik und alte Stereo-Aufnahmen.
- **Meine Voreinstellungen:** Den jetzigen Klang mit Namen und Farbe speichern, zum Beispiel „Valorant“. Gleicher Name überschreibt, das × löscht.
- **Equalizer** für alles, was über Pegel läuft, wahlweise als **Balken** (ein leuchtender Regler je Band, glitzert mit der Musik) oder als **Kurve** (Punkte ziehen, Mausrad für die Schärfe). Darunter Werte eintippen, Punkte hinzufügen oder entfernen. Doppelklick auf einen Balken setzt ihn auf 0 dB.
- **Gedrückt halten: Vorher hören** schaltet die ganze Bearbeitung kurz aus (wie „Vergleichen“), so hörst du den Unterschied.
- Steuert Pegel deine BEACN-Geräte, stehen weiter unten **Hörgerät A/B** und (mit BEACN Mic) der **Kopfhörer am BEACN Mic**.
- **Extra laut:** Bis zu achtmal lauter, wenn dir trotz voller Regler alles zu leise ist. Ein Begrenzer verhindert Kratzen. Nur für dich, der Stream bleibt gleich.

### Mix Create
Erscheint nur, wenn ein BEACN Mix Create angeschlossen ist. Oben eine Karte **„Mix Create erkannt“** (Verbindung, Firmware, Design), darunter Display, Farben der Regler sowie Regler und Tasten. Siehe [8](#8-beacn-mic-und-mix-create).

### Profile
Speichere deine Einstellung, zum Beispiel als „Zocken“ oder „Stream“. Ein Profil kann **automatisch laden**, sobald ein bestimmtes Spiel läuft, und danach kommt dein vorheriges zurück. Mit einem Tastenkürzel wechselst du der Reihe nach durch. Ab 2.49 markierst du Lieblings-Profile mit dem **Herz** (es füllt sich wie eine Flüssigkeit), sie stehen im Mixer oben in der Profil-Auswahl. **Löschen** geht, indem du den Knopf kurz gedrückt hältst, bis er sich rot gefüllt hat. Ein kurzer Klick löscht nichts.

### Einstellungen
Die Einstellungen sind in vier Reiter aufgeteilt. Pegel merkt sich, welchen du zuletzt offen hattest.
- **Suche (ab 2.49):** Tipp auf die Lupe rechts neben den Reitern (oder Strg+F), sie klappt zu einem Suchfeld auf. Pegel durchsucht dann alle vier Reiter auf einmal und zeigt nur die passenden Einstellungen, zum Beispiel bei 
- **Ampel (ab 2.35.0):** Ganz oben in den Einstellungen (ab 2.35.1, vorher im Mixer) siehst du auf einen Blick, ob alles läuft. **Grün** heißt: Stream-Schutz an, Programme geschützt, nichts stört. **Orange** heißt: Es läuft, aber etwas stört noch, zum Beispiel ein Programm, das neu gestartet werden muss, Windows dämpft Spiele, sobald Discord läuft, oder das falsche Windows-Standardgerät. **Rot** heißt: Etwas geht gerade nicht, zum Beispiel ein Ton-Fehler oder das Hörgerät fehlt. Zu jedem Punkt gibt es gleich den passenden Knopf. Dazu zeigt sie, wie viele Schritte der Einrichtung schon erledigt sind („Weiter einrichten“ springt zum Start-Check). Steht ein geschütztes Programm in Pegel unter 90 %, sagt die Ampel das auch, mit „Auf 100 %“ oder „Passt so“.
- **Ton:**
  - *Stream-Schutz:* Stream-Schutz an, aus oder ändern. **Spiel im Stream und in Clips:** Wie laut Spiel und Programme im Stream und in Clips sind, für dich ändert sich nichts. **Discord in Clips voll:** Siehe [7](#7-clips-aufnehmen). **Clips mit NVIDIA** (ab 2.36.0): siehe [7](#7-clips-aufnehmen).
  - *Wiedergabe:* **Worüber hörst du?**, **Zusätzliche Ausgänge (gleichzeitig)** und **Extra laut**. Mit den zusätzlichen Ausgängen gibst du denselben Ton auf mehrere Geräte zugleich aus, z. B. Boxen am PC und Subwoofer am Monitor. Jedes Gerät lässt sich einzeln an- und ausschalten. Das läuft über Pegels Mix, also nur bei eingeschaltetem Stream-Schutz.
  - *Bei Problemen:* **Extra stabil** gegen Knacken auf schwächeren PCs. **Ton neu starten** (ab 2.38.0) startet nur den Ton-Teil neu, wenn der Ton hängt oder weg ist; das geht auch per Rechtsklick auf das Pegel-Symbol neben der Uhr. Pegel macht das auch von selbst: Hängt ein Ton-Teil 5 Sekunden lang oder nimmt das Gerät 3 Sekunden lang keinen Ton mehr an (z. B. nach dem Aufwachen aus dem Standby), startet Pegel ihn neu und zeigt kurz „Ton hing und wurde neu gestartet“. **Problem melden** legt eine zip-Datei „Pegel-Bericht“ auf den Desktop (Version, Windows, Geräte, Programme, Einstellungen und die letzten Meldungen von Pegel, keine Passwörter). Die kannst du weiterschicken, wenn etwas nicht klappt.
- **Im Spiel:**
  - *Tastenkürzel:* Mikrofon stumm/an (Standard Strg+Alt+F9), nächstes Profil (Strg+Alt+F10) und Raum offen (Strg+Alt+F11). Sie funktionieren auch mitten im Spiel.
  - *Automatisch leiser:* Spiel und Musik werden für dich leiser, sobald jemand in Discord spricht. Wie viel leiser, stellst du ein.
  - *Anzeige im Bild:* „Mikrofon stumm“ oben am Bildschirm.
- **Aussehen:** **Sprache** (Automatisch, Deutsch, English, Türkçe; „Automatisch“ nimmt die Sprache von Windows, auch für das Menü am Pegel-Symbol, die Hinweise im Spiel und das Mix-Create-Display), Hell/Dunkel, Stil (Glas, Schlicht, Gamer, Kontrast), Farbe (viele Töne, darunter Lavendel, Lila, Flieder, Magenta, Fuchsia, Rosa und Himbeere, dazu Farbverläufe wie Galaxie, Zuckerwatte, Polarlicht, Abendrot und Ozean), **Seitenleiste** (Bunt: jede Seite hat eine eigene farbige Kachel, die mit Effekten glitzert, beim Seitenwechsel, beim Darüberfahren und mit dem Ton; Akzentfarbe: alle Kacheln in deiner Farbe; Schlicht: nur Symbole), Hintergrund (neu auch Lavendel, Galaxie, Zuckerwatte und Neon; im dunklen Modus ist **Schwarz (OLED)** echtes Schwarz ohne Grauschleier, die Karten wirken dann über feine Lichtkanten wie Glas), **Effekte** (Regler leuchten, solange Ton läuft, und versprühen Glitzerstaub, je lauter, desto mehr, Knöpfe geben beim Tippen nach; ab 2.49 außerdem: Schalter quetschen sich beim Umschalten, die Reiter-Pille gleitet zum gewählten Reiter, wichtige Knöpfe ziehen sich leicht zur Maus, Fenster öffnen sich aus dem Knopf, auf den du getippt hast, Knöpfe für längere Aktionen wie „Bericht erstellen“ füllen sich als Fortschritt und zeigen danach einen Haken, beim Start erscheint ein schimmernder Platzhalter, bis alles geladen ist, und eine gezogene Regler-Karte in der Mix-Create-Vorschau kippt mit der Bewegung) Leichte Darstellung (spart Grafikleistung, schaltet auch die Effekte ab) und **Spielmodus** (Standard: an): Läuft ein Spiel, auch im randlosen Vollbild (Borderless), oder spielt ein Programm aus dem Kanal mit Spiel-Symbol Ton, schaltet Pegel das offene Fenster von selbst auf sparsam (wie Leichte Darstellung, Anzeigen mit 30 statt 60 Bildern pro Sekunde). Danach ist alles wieder wie vorher. Allgemein zeichnet Pegel das Fenster höchstens 60-mal pro Sekunde, auch auf schnellen Bildschirmen mit 144 oder 320 Hz. Ist das Fenster minimiert oder ganz verdeckt, pausiert es nach 3 Sekunden komplett, und Pegel rechnet keine Anzeigen mehr aus. Beim Hintergrund „Ohne“ entfällt die Unschärfe hinter Seitenleiste und Karten, weil man sie dort nicht sieht.
- **Programm:** Updates (Version, nach Updates suchen, was neu ist), Start-Check, Mit Windows starten, Desktop-Verknüpfung, **Pegel vertrauen** und Pegel beenden.
- **Soundkarte** ist ein eigener Reiter links. Er erscheint, sobald Pegel eine echte Soundkarte erkennt (eingebaut oder extern, nicht virtuelle Kabel, BEACN-Geräte oder den Ton über HDMI). Oben siehst du groß das aktive Wiedergabegerät mit Live-Pegel, Abtastrate/Bit/Kanäle als Kacheln, Lautstärke sowie Exklusivmodus und Audioverbesserungen. Darunter steht jede erkannte Soundkarte als eigene Kachel mit Anschlussart (USB, PCIe, HD-Audio …), Hersteller, Treiber-Version samt Datum und Status. Die aktive Karte ist hervorgehoben. Zum Ändern führt ein Knopf direkt in die Windows-Soundeinstellungen. Das ist sicher, im Hintergrund wird nichts verstellt.
- **Pegel vertrauen** (unter Programm): Mit „Pegel vertrauen“ trägst du Pegels Signatur einmalig auf deinem PC als vertrauenswürdig ein. Windows fragt dabei selbst nach, bestätige mit „Ja“. Das hilft gegen Fehlalarme vom Virenscanner. Ist es schon erledigt, steht dort ein Haken.

### Extras (ab 2.50, alle aus, bis du sie anmachst)
Nach dem Update ändert sich nichts von selbst. Jede dieser Funktionen schaltest du einzeln ein:
- **Soundboard** (Einstellungen → Im Spiel): MP3-, WAV- oder OGG-Dateien (höchstens 30 Sekunden) per Klick oder Tastenkürzel abspielen, **für dich**, **für Discord** oder **beides**. Links erscheint dann die Seite **Sounds**. Damit Discord die Sounds hört, wählst du unter „Sounds für Discord über“ das Gerät, das Discord als Mikrofon nutzt (z. B. „CABLE Input“). „Automatisch“ nimmt den Weg der Mikrofon-Effekte. Nochmal drücken stoppt einen Sound.
- **Push-to-Talk / Räuspern-Taste** (Einstellungen → Im Spiel): Bei Push-to-Talk ist dein Mikrofon nur an, solange du die Taste hältst. Bei der Räuspern-Taste ist es stumm, solange du sie hältst. Es reicht eine einzelne Taste, auch Leertaste, Feststelltaste oder eine Seitentaste der Maus. Das Spiel bekommt die Taste trotzdem.
- **Nachtmodus** (Einstellungen → Ton): Zwischen zwei Uhrzeiten (Standard 23–7 Uhr) wird alles, was du hörst, sanft leiser (Standard 6 dB). Mit „Nachts alles gleich laut“ werden laute und leise Programme und Discord-Stimmen angeglichen. Der Discord-Stream bleibt voll laut.
- **Gehörschutz** (Einstellungen → Ton): Ein Begrenzer fängt plötzlich laute Stellen ab, bevor sie im Kopfhörer ankommen (Obergrenze einstellbar). Dazu zählt Pegel grob, wie lange du heute Ton gehört hast und wie lange davon laut war.
- **Was war laut?** (Einstellungen → Ton): Ein Verlauf der letzten 15 Minuten zeigt je Programm, wann es Ton gemacht hat. Bleibt nur im Speicher.
- **Fernbedienung** (Einstellungen → Programm): Pegel per Web-Adresse steuern, zum Beispiel mit einem Stream-Deck-Plugin, das Adressen aufruft („API Ninja“, „Web Requests“, Methode GET), oder vom Handy. Die Adressen enthalten einen geheimen Schlüssel, „Neu erzeugen“ macht alte Adressen ungültig. Standard: nur von diesem PC. Mit „Auch vom Handy (im WLAN)“ öffnest du die angezeigte Adresse im Handy-Browser und bekommst eine Fernbedienung mit Mikro stumm, Raum offen, Sounds, Profilen und Kanal-Reglern (Windows fragt einmal wegen der Firewall: „Private Netzwerke“ erlauben). Befehle: `mute`, `mikro-an`, `mikro-aus`, `naechstes-profil`, `raum`, `stille`, `sound/<id>`, `profil/<Name oder Nummer>`, `kanal/<Kanal>/plus|minus|stumm|0–100`.
- **Mikro-Test** (Mikrofon-Seite, immer da): Nimmt 5 Sekunden so auf, wie Discord dich hört, und spielt sie dir danach vor.
- **Verbrauch von Pegel** (Einstellungen → Programm): zeigt, wie viel Prozessor und Arbeitsspeicher Pegel gerade braucht. Auf Wunsch warnt Pegel oben am Bildschirm, wenn es länger ungewöhnlich viel braucht (höchstens alle 30 Minuten).
- **Klang-Check und Prüfung kopieren** (ab 2.51, nur Anzeige, ändert nichts): Die Ampel zeigt das Format deines Wiedergabegeräts (z. B. 48.000 Hz, 24 Bit) und warnt bei einem zu niedrigen Format. Misst Pegel, dass Clips im Schnitt zu leise sind, schlägt die Ampel „Lauter machen“ vor (das hebt **Extra laut** an) oder „Passt so“. Unter Einstellungen → Ton → Bei Problemen kopiert **Prüfung → Kopieren** einen fertigen Text (Version, Windows, Format, Stream-Schutz, Aufnahme-Programme, Pegel), den du Freunden schicken kannst, die Hilfe brauchen.

---

## 5. Discord richtig einstellen

In Discord unten links aufs **Zahnrad** → **Sprache & Video**:

| Einstellung | Wert | Warum |
|---|---|---|
| Eingabegerät | Mit BEACN Mic: **„Microphone (BEACN Mic)“**. Mit Pegels Effekten: **„CABLE Output“**. Sonst dein Mikrofon. **Nicht** „Voice Chat Mic (BEACN Mix Create)“ oder „Standard“ | „Voice Chat Mic“ ist eine **Mischung inkl. Spiel-/Systemton** – dann hören die anderen „alles von dir“. Pegel prüft das live und warnt dich |
| Ausgabegerät | **„Standard“** | Damit du Discord über deinen Kopfhörer hörst und Pegel es für Clips voll halten kann |
| Eingabeempfindlichkeit | „Automatisch bestimmen“ **aus**, Regler **ganz nach links** | Wann man dich hört, entscheidet die Geräusch-Sperre |
| Rauschunterdrückung | **„Keine“** | Doppelt gefiltert klingt die Stimme blechern |
| Echoentfernung | **an** | Zusätzlicher Schutz vor Echo |
| Automatische Verstärkungsregelung | **aus** | Sonst verstellt Discord deine Lautstärke |
| Abschwächung | **0 %** | Sonst macht Discord Spiel und Musik auch **im Stream** leiser, sobald jemand spricht. Für dich übernimmt das Pegels „Automatisch leiser“ |

**Streamen:** Im Sprachkanal auf **„Bildschirm teilen“** und das **Spiel als Anwendung** wählen. Der Spielton geht voll in den Stream. Deine Stimme und die deiner Freunde hören die Zuschauer über den Sprachkanal, nicht doppelt.

**Lautstärke einzelner Freunde:** Rechtsklick auf die Person → Benutzerlautstärke (bis 200 %).

---

## 6. Windows richtig einstellen

Alles in **Windows-Sound**. Der Start-Check hat dafür einen Knopf, oder: Windows-Taste, „Sound“ eintippen → „Soundeinstellungen“ → „Weitere Soundeinstellungen“.

- **Wiedergabe:** Dein Kopfhörer per Rechtsklick → **„Als Standardgerät festlegen“**.
- **Aufnahme:** Dein Mikrofon als Standardgerät. Mit BEACN: „Microphone (BEACN Mic)“, nicht „Voice Chat Mic“. Pegel erkennt solche Zwischenwege inzwischen selbst.
- **Aufnahme → Mikrofon → Eigenschaften → Abhören:** „Dieses Gerät als Wiedergabequelle verwenden“ muss **aus** sein. Sonst spielt Windows deine Stimme selbst ab, und sie landet im Stream. Pegel erkennt das und schaltet es mit einem Klick ab.
- **Aufnahme → Mikrofon → Eigenschaften → Pegel:** **100 %**. Pegel hat dafür einen Knopf.
- **Kommunikation:** **„Nichts unternehmen“**. Sonst dämpft Windows alle anderen Programme, sobald Discord läuft. Ab 2.35.0 erkennt Pegel diese Einstellung selbst und stellt sie per Knopf **„Abschalten“** um (in der Ampel und im Start-Check). Pegel selbst löst diese Dämpfung seit 2.24.1 nicht mehr aus (vorher wurden dadurch z. B. Discords Beitritts-Töne leise oder stumm).

---

## 7. Clips aufnehmen

Clip-Programme nehmen auf zwei Arten auf. Je nachdem stellst du in Pegel etwas anderes ein.

**Programm für Programm** (Discord-Clips, Medal, Steam, Outplayed):
- Sie nehmen jedes Programm in der Lautstärke auf, die Windows ihm gibt. Spiel und Musik sind dort dank Stream-Schutz voll laut.
- **„Discord in Clips voll“** (Einstellungen → Ton) einschalten. Dann bekommen Clips die Stimmen deiner Freunde immer voll, du hörst sie weiter in deiner Lautstärke. Dafür muss in Discord das Ausgabegerät auf **„Standard“** stehen.
- Ist das Spiel im Clip zu laut gegenüber den Stimmen: **„Spiel im Stream und in Clips“** zurückdrehen, zum Beispiel auf 50 %. Für dich ändert sich nichts, und Discord bleibt voll.
- **Discord-Clips:** Discord → Einstellungen → Clips: einschalten und das Tastenkürzel merken.

**Alles, was du hörst** (NVIDIA, AMD, Xbox Game Bar):
- Diese Programme nehmen deinen Kopfhörer-Ton auf, also genau deine Mischung.
- Stell dir die Lautstärken in Pegel so ein, wie der Clip klingen soll. Lieber die Regler in Pegel höher und die Windows-Lautstärke niedriger, dann werden die Clips nicht zu leise.
- Pegel hält diese Aufnahme-Programme selbst auf 100 %, damit sie den Clip nicht noch zusätzlich leiser machen. Du musst dafür nichts einstellen.
- **NVIDIA-Clips nur mit Mikrofon? (ab 2.36.0)** Die NVIDIA App nimmt auf eine Art auf, vor der Pegel seine Mischung normalerweise versteckt (damit sie im Discord-Stream nicht doppelt landet). Dann ist im Clip nur dein Mikrofon. Lösung: Einstellungen → Ton → **„Clips mit NVIDIA“** einschalten. Clips und Discord-Stream gehen dann gleichzeitig, solange du in Discord das **Spielfenster** streamst. Streamst du den **ganzen Bildschirm**, hören die Zuschauer das Spiel doppelt, dann den Schalter vorher aus.

Als Mikrofon im Clip-Programm immer dein echtes Mikrofon wählen (mit BEACN: „Microphone (BEACN Mic)“).

---

## 8. BEACN Mic und Mix Create

Pegel kann die **BEACN-App ersetzen**. Es gibt dafür keine eigene BEACN-Seite mehr, alles steht beim passenden Gerät:
- **Mikrofon:** Karte „BEACN Mic erkannt“, Klang, **Licht am Mic**, Sicherungen und „BEACN-App wieder benutzen“
- **Kopfhörer:** Hörgerät A/B und der Kopfhörer am BEACN Mic
- **Mix Create** (eigene Seite, nur wenn er angeschlossen ist): Display, Farben, Regler und Tasten

Die Karten oben auf Mikrofon und Mix Create leuchten in der Lichtfarbe deines Mics bzw. deiner Akzentfarbe. Mit eingeschalteten **Effekten** werden sie heller und glitzern, wenn du sprichst bzw. Ton läuft. BEACN-Bereiche sind mit einem kleinen **BEACN**-Schild markiert.

**Übernehmen:** Mikrofon oder Mix Create → **„Pegel übernehmen“** → wählen, worüber du hörst. Das gilt für beide Geräte zusammen.
- Pegel schließt die BEACN-App, solange es die Geräte steuert. Beides gleichzeitig geht nicht.
- Deine Mic-Einstellungen werden beim ersten Verbinden **automatisch gesichert**.
- Am besten nicht mitten in einem Discord-Gespräch umstellen, der Ton setzt kurz aus.
- **Zurück** geht es jederzeit mit „Zurückgeben“. Dann startet die BEACN-App wieder.

**Mikrofon-Seite mit BEACN Mic:** Alles zum Mic steht an einer Stelle und wird **direkt im Mic** eingestellt, ganz ohne virtuelles Kabel:
- Verstärkung, Ausgang
- Rauschunterdrückung, Geräusch-Sperre, Kompressor
- S-Laute, Klarheit, Bass und der Equalizer im Mic
- **Klang:** Natürlich, Klar, Bassig, Warm, Podcast oder Studio (angelehnt an ein Shure SM7B), mit einem Klick. Pegel stellt dafür Equalizer, Kompressor, S-Laute und Klarheit direkt im Mic ein (vorher wird einmal gesichert). Den Equalizer kannst du danach von Hand nachstellen. Braucht Firmware ab 1.3.

**„Automatisch einstellen“** misst dein BEACN Mic:
- Du musst vorher nichts umstellen. Pegel übernimmt das Mic bei Bedarf selbst von der BEACN-App, misst genau das BEACN Mic (egal, welches Mikrofon Windows-Standard ist), schaltet es in Windows an und auf 100 % und erlaubt den Mikrofonzugriff in Windows, soweit das ohne Admin geht.
- Gemessen wird immer das echte Mikrofon „Microphone (BEACN Mic)“, nie die Zwischenwege der BEACN-App wie „Audience Mix“, „Voice Chat Mic“ oder „VOD Track“. Die hängen ohne Mix Create ebenfalls am BEACN Mic.
- Vor der Messung wird gesichert.
- Während der 12 Sekunden sind Rauschunterdrückung, Sperre und Kompressor kurz aus, damit Pegel dein echtes Mikrofon hört. Danach gehen sie von selbst wieder an.
- Danach stellt Pegel Verstärkung, Ausgang, Rauschunterdrückung, Geräusch-Sperre und Kompressor passend ein. Klang, Equalizer und Licht bleiben, wie sie sind. Den gewählten Klang behältst du also auch nach dem Neu-Einmessen.

**Wo was steht:**
- Verbindung und Firmware: in der Karte oben auf Mikrofon bzw. Mix Create
- **Hörgerät A/B** zum Wechseln, zum Beispiel AirPods und Kopfhörer am Mic (Kopfhörer)
- Kopfhörer am Mic: Lautstärke, eigene Stimme, Kopfhörer-Art (Kopfhörer)
- **Licht am Mic** mit Vorschau-Ring in deinen Farben (Mikrofon)
- Mix-Create-Display (Seite Mix Create) in zehn Designs (Glas, Glas + Balken, Füllstand, Neon, Analog, LED, Pegel, Balken, Minimal, Kräftig). **Glas** sieht aus wie die Statuskacheln in Pegel: echtes Schwarz, jede Karte leuchtet in ihrer Kanalfarbe (heller bei höherer Lautstärke), hat eine Glaskante und einen weichen Schein unter dem Ring mit hellem Spitzen-Punkt. **Glas + Balken** hat dieselben Glas-Karten, zeigt die Lautstärke aber als großen, leuchtenden Balken (Farbverlauf, Glanz und heller Spitzen-Strich oben) in einer durchsichtigen Rinne. **Füllstand** (ab 2.45) füllt jede Karte wie ein Glas mit der Kanalfarbe, oben mit einer Welle, die Zahl ist riesig und aus der Ferne lesbar. **Neon** lässt eine Leuchtröhre um die Karte laufen, je lauter, desto weiter, vor einem Retro-Gitter in deiner Akzentfarbe. **Analog** zeigt warm beleuchtete Zeiger-Instrumente wie an alten Mischpulten. **LED** zeigt Leuchtsegmente wie an einem Profi-Pult. Das Display bekommt nur dann ein neues Bild, wenn sich etwas ändert (z. B. beim Drehen), und dann nur die geänderten Regler. Das spart Rechenzeit (seit 2.22 ohne Glitzer).
- **Farben der Regler:** Jeder Kanal und der Ausgang bekommt eine eigene Farbe für Display und Tastenlicht, z. B. Spiel in Grün. Das bunte Feld am Ende öffnet die freie Farbwahl. Die Kanalfarbe gilt auch im Mixer.
- **Sicherungen** zum Zurückspielen und **„BEACN-App wieder benutzen“** (Mikrofon, ohne Mic auf der Seite Mix Create)

**Mix Create:**

| Bedienelement | Was es tut |
|---|---|
| Drehregler | Lautstärke der Pegel-Kanäle, der letzte ist der Ausgang |
| Regler drücken | Stumm an und aus |
| Mikro-Regler | Eigener Regler für dein Mikrofon wie in der BEACN-App: Drehen = Mikrofon-Lautstärke in Windows, Drücken = Mikrofon stumm (gilt überall, auch in Discord). Sitzt standardmäßig ganz vorne, unter „Regler und Tasten“ an- und ausschaltbar, Farbe unter „Farben der Regler“ |
| Reihenfolge der Regler | Zieh einen Regler in der Display-Vorschau (oben auf der Seite Mix Create) mit Maus oder Finger an die Stelle, an der er am Mix Create liegen soll, z. B. das Mikro an die dritte Stelle. Gibt es mehr als vier Regler, siehst du jede Display-Seite als eigenes Bild und kannst auch zwischen den Seiten ziehen. Der Ausgang bleibt immer ganz rechts. „Reihenfolge zurücksetzen“ stellt die normale Folge wieder her. Die Reihenfolge im Pegel-Mixer bleibt davon unberührt |
| Pfeiltasten | Nächste Seite mit Kanälen |
| Mix-Taste | Hörgerät A/B wechseln |
| Tasten unter den Reglern | **Frei belegbar** (Profil laden, nächstes Profil, Mikrofon stumm, Hörgerät wechseln). Auf der Seite Mix Create einstellen; ein **Tasten-Test** zeigt beim Drücken, welche Taste es ist |

---

## 9. Updates

Pegel sieht alle 10 Minuten selbst nach Updates. Gibt es eine neue Version, gleitet oben im Fenster ein Hinweis herein, egal auf welcher Seite du bist, und Windows meldet sich kurz am Pegel-Symbol unten rechts. Im Hinweis findest du **„Was ist neu?“**. Ein Klick auf **„Jetzt aktualisieren“** lädt das Update, prüft es und startet Pegel neu. Deine Einstellungen bleiben erhalten. Selbst suchen: Einstellungen → Programm → „Nach Updates suchen“.

Was sich in jeder Version geändert hat, steht in **AENDERUNGEN.md** im Pegel-Ordner und bei den [Versionen auf GitHub](https://github.com/kaeyner/pegel/releases).

---

## 10. Wenn etwas nicht klappt

| Problem | Lösung |
|---|---|
| Ein Programm ist stumm oder Pegel zeigt „neu starten“ | Das Programm einmal schließen und neu öffnen |
| Spiele sind mit Pegel leiser als ohne | Auf die **Ampel** in den Einstellungen schauen: Dämpft Windows Spiele, sobald Discord läuft? Dann „Abschalten“. Steht das Spiel in Pegel unter 100 %? Dann „Auf 100 %“. Bis 2.34 hat Pegel beim ersten Erkennen eines Programms dessen Windows-Lautstärke falsch umgerechnet (aus 50 % wurde hörbar 25 %), ab 2.35.0 nicht mehr |
| Im Stream ist etwas zu leise | Stream-Schutz an? In Discord die **Abschwächung auf 0 %**? Bei Windows-Sound → Kommunikation „Nichts unternehmen“? |
| Meine Stimme ist doppelt im Stream | In Pegel „Stream aus“ beim Mikrofon, und bei Windows „Diesem Gerät zuhören“ aus (Pegel zeigt dafür einen Hinweis) |
| Jemand hört sich doppelt / Echo | Mikrofon „Automatisch einstellen“, Kopfhörer etwas leiser, keine Lautsprecher benutzen, in Discord Echoentfernung an |
| Stimmen in Clips sind leise | Siehe [Clips aufnehmen](#7-clips-aufnehmen) |
| Ton knackt oder stottert | Einstellungen → Ton → „Extra stabil“ einschalten |
| Discord-Balken bleibt dauerhaft grün / andere hören mein Hintergrundgeräusch | Die Geräusch-Sperre muss die Pausen schließen. BEACN Mic: einmal **„Neu einmessen“** oder Mikrofon → **Geräusch-Sperre** → Schwelle „Ab“ höher, bis der Balken in der Stille abfällt. Alternativ den Discord-Empfindlichkeitsregler so weit nach rechts, dass er in der Stille nicht auslöst |
| Ich komme mal lauter, mal leiser an | BEACN Mic: einmal **„Neu einmessen“** (stellt den Kompressor ausgleichend ein). Über Pegels Mikrofon-Effekte: **Lautstärke-Ausgleich** einschalten (ist standardmäßig an) |
| Ich bin beim Reden erst laut, dann wird es leiser | BEACN Mic: einmal **„Neu einmessen“**. Pegel setzt jetzt feste Ansprech- und Abklingzeiten, damit der Kompressor den lauten Wortanfang sofort fasst statt erst verzögert. Prüfe außerdem in Discord, dass die **Automatische Verstärkungsregelung aus** ist |
| Meine Stimme klingt abgehackt / Wortenden fehlen | Meist schneidet die Geräusch-Sperre zu früh ab. BEACN Mic: einmal **„Neu einmessen“** – die Sperre hält jetzt mehr Abstand zu deiner Stimme. In Discord den Empfindlichkeitsregler **nicht zu weit nach rechts** schieben (nur so weit, dass er in echter Stille nicht auslöst) |
| Discord meldet „keine Aufnahme über dein Mikrofon“ (Fehler 3002), wenn du eine Weile still bist | Bis 2.45 schickte Pegel in Sprechpausen völlige Stille, wenn die Geräusch-Sperre ganz zumachte. Das hält Discord für ein kaputtes Mikrofon. Ab 2.46.0 legt Pegel ein unhörbar leises Grundrauschen darunter, dann bleibt die Meldung weg. Kommt sie trotzdem: In Discord prüfen, dass als Mikrofon Pegels Weg gewählt ist („Mic Relay“ bzw. „CABLE Output“) |
| Beim Einmessen bricht das Mikrofon/BEACN weg und es klappt nicht | Tritt auf, wenn der Kopfhörer direkt am Mikrofon hängt (z. B. hinten am BEACN Mic, keine Soundkarte): Aufnahme, Wiedergabe und USB-Steuerung auf demselben Gerät kollidieren. Pegel erkennt das jetzt und lässt den Testrausch-Schritt automatisch weg – einfach einmal neu einmessen |
| „Automatisch einstellen“ hört mich nicht | Ab 2.23.1 entscheidet nur noch die eigentliche Messung, ob deine Stimme ankam. Sie ist großzügig, auch mit Abstand zum Mic oder zu zweit im Raum. Kommt die Meldung trotzdem: zuerst die **Mikrofon-Berechtigung**: Windows-Einstellungen → Datenschutz → Mikrofon: „Mikrofonzugriff“ und ganz unten „Desktop-Apps den Zugriff erlauben“ einschalten. Pegel bietet dafür einen Knopf an. Danach: richtiges Mikrofon als Windows-Standard, nicht stumm/auf 0, näher ran (etwa eine Handbreit) und normal laut sprechen |
| Discord-Töne (jemand tritt bei/geht) sind leise oder fehlen, Stimmen sind normal | Pegel auf 2.24.1 oder neuer aktualisieren und im Chat-Kanal den Balken **„Töne“** hochziehen. Discord → Einstellungen → Benachrichtigungen → Sounds: „Beitritt“/„Verlassen“ an? Die Töne laufen immer über das **Windows-Standardgerät**, nicht über Discords Ausgabegerät: Steht Windows auf einem anderen Gerät, hörst du sie dort. Hilft das nicht: Windows-Sound → Kommunikation → **„Nichts unternehmen“** und Discord neu starten |
| Discord: „Ausgabegerät auf Standard“ | In Discord unter Sprache & Video das Ausgabegerät auf „Standard“ stellen und Discord neu starten |
| Mix-Create-Display hängt | Mix Create → „Display neu verbinden“, notfalls USB-Kabel kurz ab- und wieder anstecken |
| Pegel reagiert gar nicht | Unten rechts neben der Uhr Rechtsklick aufs Pegel-Symbol → Beenden, dann „Pegel starten“ |
| Virenschutz meldet Pegel oder schließt es von selbst | Fehlalarm, weil Pegel (noch) nicht weit verbreitet ist. Im Defender-Fenster einmal **„Auf Gerät zulassen“** wählen. Pegel ist signiert. Unter **Einstellungen → Programm → Pegel vertrauen** trägst du die Signatur mit einem Klick auf deinem PC als vertrauenswürdig ein |

Pegel stellt beim Beenden, beim Abmelden und sogar nach einem Absturz alle Programme von selbst wieder zurück.

---

## 11. Pegel beenden oder entfernen

- **Beenden:** Rechtsklick aufs Pegel-Symbol neben der Uhr → Beenden, oder Einstellungen → Programm → „Pegel beenden“ kurz gedrückt halten. Alle Programme spielen dann wieder wie gewohnt.
- **Entfernen:**
  1. In den Einstellungen „Mit Windows starten“ ausschalten.
  2. Pegel beenden.
  3. Den Pegel-Ordner löschen.
  4. Wenn du willst, auch `%APPDATA%\Pegel`. Dort liegen deine Einstellungen und die BEACN-Sicherungen.

Pegel installiert nichts in Windows und schickt keine Daten weg. Es fragt nur bei GitHub nach, ob es eine neue Version gibt.

---

## 12. Für Bastler: selbst weiterbauen

Öffne den Pegel-Ordner in deinem KI-Programm (Claude Code, Cursor, Copilot usw.) und beschreib, was du willst. Alles Technische für die KI steht in **AGENTS.md** (für Claude zusätzlich in **CLAUDE.md**).

| Datei | Inhalt |
|---|---|
| `index.html` | Oberfläche (Aussehen, Seiten, Start-Check) |
| `motor/Programm.cs` | Steuerung: Programme erkennen, umleiten, speichern, Problem melden |
| `motor/Programm.Server.cs`, `Programm.Extras.cs`, `Programm.Beacn.cs` | kleiner Server; Profile, Kino automatisch, Abstand; BEACN-Anbindung |
| `motor/Audio.cs` | Ton: Abgreifen, Mischen, Kopfhörer-Klang, gleich laut, Mikrofon-Effekte, Einmessen |
| `motor/test/klangtest.ps1` | Klangtest: prüft Kino-Modus, gleich laut und Raum mit Testsignalen |
| `motor/Beacn.cs`, `motor/Pult.cs` | BEACN Mic und Mix Create |
| `motor/Extras.cs` | Tastenkürzel und Anzeige im Bild |
| `motor/Update.cs` | Updates |
| `motor/bauen.cmd` | baut `Pegel.exe` |
| `Pegel starten.vbs` | baut bei Bedarf und startet |
| `sprachen/` | Übersetzungen (Englisch, Türkisch) in `texte-*.tsv`, Werkzeug `sprachen.mjs` |

**Achtung:** Ein Update überschreibt eigene Änderungen. Pegel sichert sie vorher unter `Sicherungen\`. Wer Pegel nur für sich verändert, löscht `motor/update-quelle.txt`, dann kommen keine Updates mehr.
