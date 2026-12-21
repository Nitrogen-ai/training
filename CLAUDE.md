# training

## Was das ist
- EINZIGE Quelle aller interaktiven Trainer (HTML).
- Über GitHub Pages veröffentlicht: nitrogen-ai.github.io/training/
- Neutrale URL für den Unterrichtseinsatz. ClassroomSpark
  (Landingpage für Lehrkräfte) wird hier nicht erwähnt oder verlinkt.

## Konventionen
- Jeder Trainer ist eine einzelne, offline lauffähige HTML-Datei
  — keine CDN-Abhängigkeiten.
- Oberflächensprache passend zum Fach (Englisch-Trainer auf Englisch).
- Trainer werden NUR hier bearbeitet, nie in ClassroomSpark.

## Ausnahme: pse-assets/ (periodensystem_trainer.html)
- Vier statische Downloads für den "PSE-Poster"-Exportbutton im Trainer:
  `pse-poster-sek{1,2}-de-en.{html,pdf}`. Quelle: das zweisprachige SEK-II-
  PSE-Poster der Nutzerin/des Nutzers (`Unterricht/Material SEK II/Chemie/
  Periodensystem SEK II (zweisprachig).html/.pdf`, außerhalb dieses Repos).
  SEK-I-Variante = dieselbe Vorlage, aber pro Zelle die Elektronenkonfigurations-
  Zeile durch das Emoji des Elements ersetzt (dieselben Emojis wie in der
  `EL`-Datenliste im Trainer selbst, per Skript aus dort extrahiert — nicht
  von Hand eingetragen), bei sonst unverändertem hellem/weißem Zellhintergrund
  (tonersparend zum Ausdrucken gedacht, bewusst nicht auf das dunkle Trainer-
  Farbschema umgestellt).
- Beide Varianten haben eine ausgeschriebene Legende (OZ/Masse/EN in Worten,
  nicht nur als Kürzel) auf Seite 2 des Posters — das war ursprünglich nur
  knapp abgekürzt und wurde auf Nutzerwunsch ergänzt.
- Bei Änderungen an der Quelldatei: `.html`-Varianten neu aus der Quelle
  ableiten (Skript-Ansatz, kein manuelles Koordinaten-Fummeln — die Zellen
  im PSE-Poster sind absolut positioniert, siehe Kommentare im Trainer-Code
  für die genaue Vorgehensweise), dann PDFs neu erzeugen, z. B. mit lokal
  installiertem Chrome im Headless-Modus:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless
  --disable-gpu --no-sandbox --print-to-pdf=out.pdf --print-to-pdf-no-header
  file:///pfad/zur/datei.html`.

## Formel-Konstruktion (chemical_communication_trainer.html)
Datenmodell: `{atoms:[{e,x,y,lp,hidden}], bonds:[{a,b,o,st?}]}`, Bindungslänge 1, y wächst nach
unten. `render(struct, opts)` zeichnet Lewis (`showH/showLP`) oder Skelett (`hidden` = C ohne
Beschriftung); große Moleküle (Skalierung < `BOND_MIN`) bekommen eine breitere/höhere viewBox statt
Überlauf; `struct.note` = Fußnote (`{de,en}`); Bindung mit `st:"wedge"|"hash"` = Keil/Strich.

**Zwei Generationen, bewusst nebeneinander:**
- *Ältere Einzelgeneratoren* (Alkane … Ester, Isomere): je Stoffklasse eigene Funktionen
  (`nAlkaneFull`, `nAcidSkeletal`, `branchedAlkeneFull` …) mit handgesetzten Koordinaten.
  Nicht anfassen ohne Regressionstest — die Ausgabe ist Byte für Byte abgesichert (siehe unten).
  Tot (unbenutzt): `attachMethylRadial`, `addHsRadial`, `skeletalToFull`.
- *Konstruktions-Engine* (Polyene, Polyole, Imine, Aminosäuren, Peptide; Abschnitt „KONSTRUKTIONS-ENGINE" vor dem Katalog):
  Eingabe = Kurzschreibweise des Schweratom-Graphen (SMILES-artig, `parseSpec`), Ausgabe = beide
  Formeln aus **einer** Koordinatenbasis.

**Regeln der Engine (Winkel relativ zur ankommenden Bindung dIn):**
| Regel | Vorschrift |
|---|---|
| S1 Kette | 1 Nachfolger → dIn ± 60°, Vorzeichen wechselt je Atom (Zickzack = E/trans); sp → dIn (linear) |
| S2 Trigonal | 2 Nachfolger → Hauptkette dIn + s·60°, Zweig dIn − s·60° (alle Winkel 120°) |
| S3 Kreuz | 3 Nachfolger → dIn, dIn ± 90° |
| S4 Ring | regelmäßiges n-Eck, gleicher Drehsinn; Substituenten auf der Außenwinkelhalbierenden, zwei Stück ± `EXO_FAN`/2 |
| S5 OH im Skelett | O und H als eigene Atome, H gebogen (C–O ± 60°) auf der freieren Seite; –SH ebenso, –NH₂ beide H bei ± 60°, –NH– (Kette/Ring) H auf der Außenwinkelhalbierenden |
| S6 Ringsystem | kondensierte Ringe (Indol): längerer Ringpfad wird über die Schlussbindung des kleineren Rings abgekürzt; erster Ring wie S4, weitere als regelmäßiges n-Eck an der gemeinsamen Kante auf der abgewandten Seite |
| L1 Struktur | fehlende H (C 4, N 3, O/S 2 Bindungen) gleichmäßig in die Winkellücken: 90° am CH₃/CH₂ (Kreuz), 120° am sp²-C, O–H linear, Imino-N (=N–H) gewinkelt 120° auf der Skelett-Seite (H fest, freies Elektronenpaar im dritten Winkel); danach Energie-Minimierung gegen H-Überlappung |
| L2 Fischer | Polyole: Kette senkrecht, OH waagerecht (Kreuz um 90° gedreht), H nach L1 |
| Stereo | Fischer-Seite (R/L) bzw. Marke `<R>`/`<S>` → Keil/Strich aus den fertigen Koordinaten (Spatprodukt / CIP-Rang), nie von Hand |
Fischer-Projektion (nur Aminosäuren, Kachel „Fischer-Projektion" + Export): `FISCHER_DEFS[key]` = Gruppen der Kette
unter dem α-C (`chain`) oder explizite Atome/Bindungen (Thr, Ile, Pro); `renderFischer` setzt COOH oben, NH₂ links (L),
Beschriftung am bindenden Atom verankert (text-anchor start am ersten Zeichen; end am letzten nur, wenn ein waagerechter
Partner rechts und keiner links liegt). Indizes per dy hin/zurück, Grundlinie alphabetic: kein dominant-baseline (verschob
Indizes/Klammern browserabhängig) und kein absolutes y in tspans (neuer Textblock, bricht text-anchor end).
Darstellungskennung `fischer` (Kachel = L), `fischer-l|d`, `keil-l|d` (`fischerRepInfo`); D = Spiegelbild (x → −x,
seitliche Gruppen per `FISCHER_FLIP` umgeschrieben). Keilstrich = Fischer-Anordnung räumlich: am Stereozentrum waagerecht
Keil, senkrecht Strich, Bindung zwischen zwei Stereozentren normal. Glycin `achiral` → kein L/D-Schalter, kein Präfix.
Export: Schalter „Konfiguration L/D“ unter den Darstellungs-Buttons, Exportname mit L-/D-Präfix.
Aminosäuren: α-C im Spec mit `<a>` markieren → `aminoOrient` bevorzugt Carboxylgruppe rechts, NH₂ unten
(Strafpunkte nachrangig zu Überlappungen). Neutrale Form, bewusst ohne Stereo-Keil (wie Unterrichtsvorlagen).
Das Layout wird aus 192 Kandidaten (Startrichtung, Drehsinne, Ringseiten) gewählt: keine
Überlappung → waagerecht → Keile vor Strichen → wenig H-Überlappung → erstes Atom links.

**Doppelbindungen im Skelett (`render`, nur `mode:"skeletal"`, seit 2026-10-03):** wie `renderAromatic`:
Hauptlinie auf der Achse (eckiger Anschluss an die Einfachbindungen), Zweitlinie um 0,16 versetzt und an Enden
mit weiteren Bindungen um 18 % gekürzt; im Ring zur Mitte des kleinsten Rings, in Ketten zur Seite der
Nachbarbindungen (Gleichstand: nach unten). Zentriert bleibt nur C=O/C=S mit beschriftetem Endatom ohne weitere
Bindung. Lewis-Formeln (structural) zeichnen weiter symmetrisch. Gilt automatisch für alle Engine-Stoffe und
für mit `render` erzeugte Fremdgrafiken (z. B. Ninhydrin).

**Kunststoffe (`sub:"kunststoff"`, seit 2026-12-03, Geometrie überarbeitet 2026-12-04):** eigener Katalog `POLY_DEFS`
mit festem Layout (nicht die Engine: deren Zickzack-Kandidaten setzen Klammern quer durch Atome). `R` = Kettenfortsetzung
(`polyEnd`: kein Symbol); `render` zeichnet bei `struct.polymer` eckige Klammern 0,3 Bindungslängen innen vom R, rechts
unten _n_. Gruppen `polymerisat`/`polyester` (`CLASS_GROUPS`).
- Lewis (`polyLewis`): Hauptkette waagerecht, H über `polyCrossH` exakt im 90°-Kreuz (O–H linear); stoßen Atome zweier
  Kettenatome zusammen (H am CH₂ ↔ H der Methylgruppe, Ring-H), wird die Kette dort auf Abstand 2 gestreckt (wie
  verzweigte Alkane). Ring-H danach über `fillHydrogens`. `lpAt:{Atom:[Grad]}` je Eintrag (PMMA-Ester-O: oben/rechts).
- Skelett (`polySkeletal`): Kette im 120°-Zickzack (±30°, wie Hexan), Ringbindungen waagerecht; Seitengruppen starr
  gedreht: eine auf der Außenwinkelhalbierenden (Methyl senkrecht wie bei verzweigten Alkanen), zwei ±45° (`skSpread`).
  `skPhase`/`skDir` überschreiben (PMMA: quartäres C unten, CH₃ hoch, Ester runter). Endbindungen behalten die
  Zickzack-Richtung (`zigzag`), nur bei weit ausladender Seitengruppe (t > 1,75) waagerecht.
- Summenformel „(C₂H₄)ₙ“: U+2099 fehlt in Helvetica → Anzeige über `polyN` (HTML `<sub class="poly-n">`) bzw.
  `polyNSvg` (Export-Beschriftung, tspan mit dy).
`parseSpec` kennt `[Cl]`; `VALENCE`/`LONE_PAIRS` mit F und Cl. Regression: alle Nicht-Kunststoff-Renderings identisch.

**Stabilisierte Radikalstarter (`sub:"radikalstarter"` 💥, seit 2026-12-04, Q1 Sitzung 20):** Dibenzoylperoxid, AIBN,
TPO-L als Engine-Einträge (eigene Klasse, weil keine gemeinsame funktionelle Gruppe). P über `[P]`, `VALENCE.P = 5`,
`LONE_PAIRS.P = 0` (nur Phosphinoyl-P in TPO-L; ältere P-Formeln haben eigene Koordinaten). Nicht-Peptid-Einträge
dürfen jetzt `flips` tragen (TPO-L: Ethoxy über P–O gespiegelt, sonst stößt CH₂ an den Phenylring). Regression: 0 Abweichungen.

**Säure-Base-Formen (Export-Modus, nur Lewis):** `protGroups` findet in `subst.full()` über Bindungsmuster
Carboxylgruppen (α / Rest), α-N und basische Seitenketten (Lys-NH₂, Arg-Guanidino =NH, His-Ring-N); `protApply`
deprotoniert (O⁻, 3 freie EP) bzw. protoniert (N⁺, H über `fillHydrogens` mit `vDelta`), Koordinaten bleiben.
`protResonance` = Grenzformeln je Zentrum (Ausgangsformel zuerst), `protSvg` setzt sie zeilenweise mit ↔ zusammen.
Schalter frei kombinierbar (`STATE.exportForms`, `STATE.exportMeso`); normale Exporte bleiben byte-identisch.
Peptide (`sub:"peptid"`, Gruppen di/tri/tetra/penta/oligo; u. a. Tyr-Gly-Gly, Gly-Phe-Ala, Gly-Trp-Gly, GHK, Tuftsin,
Endomorphin-1, FMRFamid, Enkephaline, Proctolin): Spec vom N- zum C-Terminus,
`peptideOrient` erzwingt N-Terminus links (sonst kippen Spiegel-Gleichstände je nach JS-Engine: Chrome ≠ Node!); `protGroups` nimmt C-terminale COOH und die
N-terminale NH₂ (N mit 2 H, nicht am Carbonyl-C), Amid-N bleibt neutral.
Vorauswahl `CLASS_GROUPS.peptid` (Substanz-Feld `group`: di/tri/tetra/penta/oligo): Übungs-/Klassenmodus Umschalter unter dem
Klassen-Grid (`STATE.classGroups`, abgewählte Gruppen), Export als Schritt „Art“ vor der Substanzliste (`STATE.exportGroup`).
Oxytocin (Ring über S–S als Baumpfad: Öffner α-C Cys1, Schluss β-C Cys1; C-terminales Amid ⇒ nur N-Terminus-Schalter):
`flips` im ENGINE_DEFS-Eintrag = offline gesuchte Spiegelungen von Seitenketten an ihrer Anbindungsachse
(`refineBranches`), Kriterium Skelett-/Lewis-Überlappungen + kein H im Inneren kleiner Ringe. Nicht zur Laufzeit suchen:
eine smarte Strukturformel kostet bei Oxytocin ≈ 250 ms. `relaxHydrogens`: einzelnes H an Atom mit zwei weiteren
Bindungen nie im kleineren Winkel dazwischen (Regression: 0 Abweichungen).
`layout:[Startrichtung°, sign, leave, mask]` im ENGINE_DEFS-Eintrag (alle seit 2026-11-17 ergänzten Peptide):
legt das Grundlayout fest, statt aus 192 Kandidaten zu wählen. Nötig, weil die H-Überlappungswertung (Rang 4) zwischen
Chrome und Node minimal anders rundet und dann ein anderes Layout gewinnt (Tuftsin, FMRFamid) – die offline gesuchten
`flips` passen nur zum Layout, für das sie gesucht wurden. Ablauf für neue große Peptide: in Node ohne `layout` bauen,
`buildSkeleton(...).layout` ablesen, Flips gierig suchen (Kandidaten = Bindungen außerhalb von Ringen, gespiegelte Seite
ohne Atom 0; Kriterium Paare < 0,75 im Skelett, < 0,6 in der Strukturformel), beides eintragen, dann in Chrome gegenprüfen
(Skelett identisch zu Node; Strukturformeln können in der H-Feinlage leicht abweichen – Sichtprüfung in Chrome zählt).

**Neues Molekül in der Engine:** Eintrag in `ENGINE_DEFS` (`spec` oder `chain`, Name/en/Formel/
Aliasse, `sub`), Kontext-Info in `CONTEXT_INFO`, ggf. Aggregatzustand in `STATE_AT_STP`.
Aggregatzustand in Anführungszeichen (`"„g“"`) = Reinstoff kommt so nicht vor (Imine, H₂SO₃ „g“, H₂CO₃ „s“).
Säuren: Dissoziationsstufen in `DISS_DATA` (Säureformel, Startzustand, Ionen de/en); die Ionen-Lewis-Formel
erzeugt `dissStruct` aus der Säure (saures H an O/Halogen/C bei HCN weg, Atom +1 LP und „−“). Neue Säure ⇒
`DISS_DATA`-Eintrag ergänzen. Optionales Atomfeld `lpAt:[Grad]` legt LP-Richtungen fest (nur nötig, wenn alle
Lücken gleich groß sind, z. B. S in trigonal-planar gezeichnetem H₂SO₃). Der Säuren-Trainer im Chemie-Repo
(`SEK-I/Klasse-9/saeuren-trainer.html`) enthält aus diesen Formeln gerenderte SVGs — bei Änderungen neu einspielen.
Prüfen: Valenzen/Atomzahlen (C/H/O-Bilanz), keine Paare < 0,6 im Lewis-Bild, Sichtprüfung gegen die
Vorlage-SVG (Carotinoid-Vorlagen liegen unter `Material SEK II/Chemie/LK/Q1/…/02-Chemische Bindung/
Carotinoide/stuff/`; sie sind reine Grafiken ohne Graph — nachgebaut, nicht eingebettet).

**Regressionstest (nicht im Repo):** Skript per `node:vm` laden (`renderApp()` am Ende abschneiden,
`document`/`window` stubben), alle Substanzen × {structural, skeletal} × {de, en} rendern und mit dem
Stand vor der Änderung vergleichen; muss 0 Abweichungen liefern.

**Bekannte Inkonsistenzen der älteren Generatoren (dokumentiert, nicht behoben):**
- Alkin-Skelette mit endständiger Dreifachbindung (Propin ab Pent-1-in): am C hinter dem linearen
  Segment 150° statt 120° (`nAlkyneSkeletal`, Zickzack startet mit 30° statt 60° Abknickung).
- Hydroxyl-H im Skelett: Alkanole gebogen (120°), Alkansäuren linear in Verlängerung der C–O-Achse.
- Verzweigte Alkane/Alkene/Alkine: Hauptkette in der Lewis-Formel mit Abstand 2, unverzweigte mit 1.

## Stoffklassen-Übersicht: Stufen-Info
`CLASS_LEVEL` (`grade` = SEK-I-Jahrgang, `sek2`, `deep` = Vertiefung) ist die einzige Quelle für das
aufklickbare Info-Feld („i") oben rechts an jeder Stoffklasse und für `YEAR_CLASSES`.
SEK I 7–8: Elemente/Nichtmetalle, Metalle, Salze, Molekülverbindungen. SEK I 9–10: Säuren, Basen,
Alkane … Ester. Vertiefung: Übergangsmetalle, Aromaten, Polyene 🌈, Polyole 🍬, Imine 🌌. `sek2` ist für alle
Klassen `true` (Wiederholung/Grundlagen) — bei Bedarf in `CLASS_LEVEL` ändern.

## Zusammenspiel
- ClassroomSpark/index.html verlinkt auf die Dateien hier
  (Play Online und Download). Neue Trainer dort ergänzen.
- Dateinamen nicht ändern, ohne die Links in ClassroomSpark anzupassen.

## Öffentlich — Vorsicht
- Public Repo mit GitHub Pages, von Schüler:innen einsehbar.
  Keine personenbezogenen Daten.

## Sprachregel: Lernen statt Arbeit
Bei Schülerinnen und Schülern nie „Arbeit“, „arbeiten“, „Arbeitsauftrag“, „Arbeitsblatt“ o. Ä. schreiben, sondern stets „lernen“, „Lernauftrag“, „Lernleistung“, „Lernfortschritte“, „Lernmaterial“ usw. (Nutzerwunsch, 21.12.2026). Gilt für alle Texte an oder über Lernende: Anschreiben, Lernpfade, Aufgabenblätter, Formulare, Feedback-Mails.
