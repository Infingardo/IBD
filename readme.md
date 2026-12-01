# IBD Diagnostic Tool v3.2.0

**Strumento di supporto decisionale per la diagnosi istologica delle malattie infiammatorie croniche intestinali (IBD)**

> *"Il vetrino non mente, il reagente sì."*

---

## 🎯 Scopo

Questo tool **non fa diagnosi**. Formalizza il ragionamento del patologo esperto, rendendo espliciti:
- I criteri morfologici valutati
- Il peso diagnostico di ogni reperto
- Le contraddizioni e i limiti del campionamento
- Quando l'istologia da sola non basta

**Target**: Patologi esperti e patologi in formazione sotto supervisione diretta.

---

## 📋 Funzionalità Principali

### Workflow Clinico
1. **Selezione sedi** — Griglia visiva per mapping endoscopico (7 sedi standard + pouch/anastomosi)
2. **Wizard multi-sede** — Compilazione guidata sede per sede con step indicator, salvataggio intermedio e navigazione avanti/indietro
3. **Diagnosi veloce** — Pre-compilazione automatica per casi tipici (RCU, Crohn, SCAD, coliti microscopiche); chiede Nancy Index o misure specifiche quando rilevante
4. **IHC opzionale** — p53 (con pattern wild-type / overespressione / perdita completa), CD68, CMV
5. **Referto automatico** — Con interpretazione graduata, nota metodologica e supporto copia/stampa

### Scoring Orientativo
- Score Crohn / RCU / IBDU con etichette qualitative (Basso, Borderline, Compatibile, Forte)
- **Nessuna percentuale mostrata all'utente** (scoring interno usato solo per la logica)
- IBDU emerge da contraddizione morfologica, non da debolezza dello score
- Nota automatica quando granulomi trainano l'orientamento

### Nancy Histological Index
- Abilitato **esclusivamente** per RCU nota in follow-up (checkbox "IBD nota" + diagnosi "RCU")
- Disabilitato automaticamente in prima diagnosi, Crohn, IBDU, e per campioni ileali
- Riferimenti: Marchal-Bressenot et al., *Gut* 2017

### Pattern Topografico
- Distribuzione continua vs discontinua
- Skip lesions rilevate **solo se le sedi intermedie sono state campionate** (altrimenti: "indeterminabile")
- Warning specifici per retto risparmiato (con e senza terapia in corso), campionamento incompleto, sedi speciali post-chirurgiche (pouch/anastomosi)

### Colite Attiva Focale (FAC)
- Checkbox per sede nel wizard di compilazione
- Riportata in tabella referto e nel testo copiato
- Nota automatica: "Reperto aspecifico; correlazione clinico-endoscopica raccomandata"

### Alert Automatici
- 🏥 **Flag MDT** per casi complessi (pattern contraddittorio, IBDU elevato, displasia + p53 aberrante)
- ⚠️ **Granulomi epitelioidi senza cronicità** → DD infettiva obbligatoria (TBC, Yersinia, sarcoidosi)
- ⚠️ **Granuloma mucinoso** — peso ridotto se rottura criptale plausibile; conferma con PAS-D
- ⚠️ **Crohn senza granulomi** → nota su limite della biopsia mucosa (non dimostra transmuralità)
- ⚠️ **CMV positivo** → raccomandazione infettivologica

---

## 🧠 Filosofia di Design

### Principi Epistemici

1. **Incertezza dichiarata**
   - Il tool sa quando non sa
   - IBDU = contraddizione morfologica, non pattumiera diagnostica
   - Note metodologiche esplicite per pattern ambigui

2. **Morfologia al centro**
   - IHC come supporto, non sostituto
   - "Il grading displastico è MORFOLOGICO. p53 non lo definisce."
   - Granuloma mucinoso ≠ granuloma epitelioide di Crohn

3. **Limite dello strumento dichiarato**
   - "Biopsia mucosa NON è lo strumento per dimostrare transmuralità"
   - Campionamento incompleto → continuità non valutabile, non inventata

4. **Terminologia italiana corretta**
   - "Granuloma mucinoso" (non *mucin granuloma*)
   - "Overespressione" (non *overexpression*)
   - "Perdita completa/Null" (non *complete loss*)
   - "Reperti" (non *findings* nell'interfaccia)

### Scuola Rosai
- Pattern recognition > checklist automatica
- Correlazione clinica sempre richiesta
- Diagnosi differenziale ragionata, non algoritmica

---

## ⚠️ Disclaimer

```
STRUMENTO DI SUPPORTO DECISIONALE
NON VALIDATO CLINICAMENTE

- Non sostituisce il giudizio del patologo
- Non utilizzabile come unico criterio diagnostico
- Richiede sempre correlazione clinico-endoscopica
- Scoring orientativo, NON validato su casistica esterna
- Uso riservato a patologi esperti in IBD o in formazione supervisionata
```

---

## 🔧 Requisiti Tecnici

- Browser moderno (Chrome, Firefox, Safari, Edge)
- JavaScript abilitato
- Nessuna installazione richiesta (file HTML standalone)
- Funziona offline dopo il primo caricamento
- Dati salvati in `localStorage` (persistenti per browser/sessione)

---

## 📖 Guida Rapida

### Caso Nuovo — Prima Diagnosi
1. Aprire `index.html`
2. Selezionare le sedi campionate (griglia con checkbox)
3. Click **"Avanti"** → scegliere tra:
   - **Diagnosi veloce** → auto-compilazione + eventuale Nancy/IEL/banda collagene
   - **Compila manualmente i reperti** → wizard sede per sede
4. Tab **IHC** (opzionale) → p53, CD68, CMV, coliti microscopiche
5. Tab **Referto** → revisione, copia testo, stampa/PDF

### Caso Follow-up IBD Nota
1. Spuntare **"IBD nota (Follow-up)"**
2. Selezionare diagnosi (RCU / Crohn / IBDU)
3. Indicare se paziente in terapia immunosoppressiva/biologica (modula interpretazione retto risparmiato)
4. Compilare findings
5. Referto: se RCU, Nancy Index calcolato e incluso nel testo

### Sbloccare per Nuovo Caso
- Banner rosso → **"🔓 SBLOCCA NUOVO CASO"**
- Reset completo di tutti i dati (con conferma)

---

## 📊 Changelog

### v3.4.0 (Dicembre 2026) — *Cronicità, contraddizione IBDU, Nancy, displasia*

Fonti: ECCO-ESP 2013 (Magro et al., J Crohns Colitis 2013;7:827-51), Nancy Index (Marchal-Bressenot et al., Gut 2017;66:43-49), SCENIC (Laine et al., Gastroenterology 2015;148:639-51).

- **[FIX CRITICO] Senza criteri di cronicità non si nomina una IBD.** Criptite, ascessi e neutrofili in lamina propria su più sedi, senza distorsione né plasmocitosi basale, uscivano *"Colite cronica attiva, compatibile con RCU"* a confidenza **alta**: "cronica" era scritto fisso nell'intestazione. Ora l'esito è *"Flogosi attiva senza alterazioni istologiche di cronicità"*, con DD colite infettiva/da farmaci/esordio di IBD. Criteri di cronicità: distorsione, plasmocitosi basale, Paneth fuori dal colon destro, infiltrato cronico LP moderato-marcato; nell'ileo atrofia villosa e incremento plasmacellulare. La RCU richiede cronicità **colica**: colon con sola attività e cronicità solo ileale esce *"quadro non orientativo per rettocolite ulcerosa"*. Granulomi veri senza cronicità: Crohn al massimo *suggestivo*, con DD infettiva. Senza cronicità non scattano IBDU, note di orientamento IBD né flag MDT; l'avviso "granulomi senza alterazioni croniche" usa lo stesso predicato del motore.
- **[FIX CRITICO] Crohn con granulomi e cronicità non esce più IBDU.** "Granulomi + plasmocitosi basale/distorsione" valeva come contraddizione, ma quei reperti sono criteri di cronicità comuni a RCU e Crohn. Ora la contraddizione è fra un **orientamento istologico RCU** e reperti/distribuzione tipo Crohn: granulomi veri, skip lesions o retto risparmiato **in paziente non in terapia**. Una colite cronica discontinua con retto risparmiato, prima refertata *"compatibile con RCU"*, ora esce IBDU.
- **[FIX] Nancy Index: nuova voce "Infiltrato cronico LP"** (assente/lieve/moderata/marcata). Grado 1 = infiltrato cronico moderato-marcato senza attività acuta; la distorsione architetturale non è un item del Nancy e portava a grado 1 RCU in remissione. I campioni salvati senza la nuova voce usano ancora il proxy precedente (valutazione per campione), segnalato nel pannello alert. Un infiltrato cronico *lieve* (compatibile con Nancy 0) non è criterio di cronicità e non rende la sede coinvolta nella topografia, ma esclude "mucosa nella norma": Nancy 0 è remissione istologica, non mucosa normale. Rimossa dalla guida Nancy la citazione Battat 2019 (PMID errato) con le percentuali di recidiva prive di fonte verificata.
- **[FIX] Paneth nel cieco e nell'ascendente fisiologiche ovunque nel motore**: non danno più punti RCU, non rendono la sede "coinvolta" nella topografia, non impediscono "mucosa nella norma".
- **[FIX] Displasia secondo SCENIC 2015**: gestione per visibilità e resecabilità endoscopica della lesione; la colectomia non è più l'indicazione di default dell'HGD; eliminato l'intervallo fisso 3-6 mesi per la LGD.
- **[FIX] Colite microscopica**: con distorsione registrata non si scrive più "architettura ghiandolare conservata"; il livello scende a *suggestivo* con nota di DD verso IBD.
- Apoptosi criptica: DD estesa oltre i FANS (micofenolato, tacrolimus, inibitori dei checkpoint, rituximab, CAR-T, GVHD, processi infettivi; fonte: "News 2026 in GI", pp. 4-5). Ulcere a diaframma: "altamente caratteristico" invece di "patognomonico" (stenosi da FANS, rare, tenue distale).

### v3.2.0 (Settembre 2026) — *Forza dell'evidenza, Nancy, motore estratto e testato*

Il motore diagnostico è stato estratto in **`engine.js`** (nessuna dipendenza dal DOM: riceve lo stato esplicito) e coperto da una suite eseguibile con `npm test`. La UI non cambia: `index.html` conserva wrapper con gli stessi nomi.

- **[FIX CRITICO] La confidenza non nasce più dalla percentuale normalizzata.** I punteggi venivano divisi per il loro totale e le soglie interpretative applicate a quel rapporto — che non misura quanta evidenza c'è, ma solo da che parte pende. Conseguenze misurate: una singola metaplasia di Paneth usciva *"fortemente suggestiva"* per RCU (15 punti grezzi → 100%), mentre una RCU conclamata su quattro sedi si fermava a *"compatibile"* (460 grezzi → 66%, perché gli stessi reperti danno punti anche al Crohn). Ora il livello nasce da **sufficienza dell'evidenza** (punteggi grezzi, numero di reperti, numero di sedi) **× separazione** (distacco relativo Crohn/RCU); sotto una soglia minima non viene nominata alcuna entità. Le soglie sono convenzioni locali dichiarate come tali nel codice.
- **[FIX CRITICO] Nancy Index: gli ascessi criptici contano da soli.** Erano subordinati alla presenza di neutrofili intraepiteliali, per cui un retto con ascessi criptici e campo neutrofili non compilato usciva come *"remissione completa"* (grado 0). Ora danno grado 3.
- **[FIX] Nancy Index: l'item "infiltrato acuto" considera anche i neutrofili della lamina propria**, come da Marchal-Bressenot. Il campo, che esisteva solo per l'ileo, è stato aggiunto alla scheda colon. L'item "infiltrato cronico" resta approssimato da plasmacellulosi basale e distorsione architetturale: ora il referto lo dichiara.
- **[FIX] Le "altre coliti" non scartano più il ragionamento IBD.** Il ramo colite microscopica/ischemica/da FANS usciva con `return` immediato: un Crohn ileale conclamato (230 punti grezzi) spariva perché era spuntata la banda collagene. Ora l'interpretazione IBD viaggia come **reperto concomitante**, nel pannello e nel testo copiato.
- **[FIX] L'immunoistochimica non convive più con "mucosa nella norma".** Un CMV positivo con morfologia muta usciva sotto il titolo *"Mucosa ileo-colica nella norma"*. Ora produce un esito dedicato. Stessa cosa per CD68 e p53 aberrante.
- **[FIX] Nessun campione inserito ≠ mucosa normale.** Con zero campioni `specimens.every()` è vero e il tool dichiarava la mucosa nella norma.
- **[FIX] IBDU nasce dalla contraddizione morfologica**, come il readme già dichiarava, e non dalla vicinanza fra due percentuali.
- **[FIX] Unificate le due definizioni divergenti di "tutto normale"** e le quattro copie letterali dell'elenco delle voci per sede (aggiungere una voce a una sola copia la rendeva compilabile e mai salvata).
- **[FIX] Topografia**: la continuità non è più affermata con una sola sede coinvolta; la ricerca delle skip lesions non si ferma più al primo gap non campionato.

### v3.1.7 (Luglio 2026) — *Fix citazione Nancy Index*
- Rimossa citazione errata "Travis et al., Gut 2019" dal testo del referto (`generateReport()`) e dal readme: non esiste un lavoro di Travis con quel riferimento specifico al Nancy Index; la fonte associabile a quegli autori/anno (Lamb CA et al., BSG consensus guidelines, Gut 2019;68:s1–s106) tratta la gestione dell'IBD in generale, non la validazione dell'indice. Resta come unica referenza la fonte primaria: Marchal-Bressenot et al., Gut 2017

### v3.1.6 (Luglio 2026) — *Alert clinici a schermo + validazione input*
- **Pannello Alert Clinici** (`ClinicalAlertsPanel`): porta finalmente **a schermo** (mai nel referto stampato — `no-print`) i segnali di sicurezza che prima venivano calcolati in `generateReport()` e mai renderizzati: flag MDT, alert diagnostici (high/caution), note di pattern contraddittorio e granulomi epitelioidi "sospetti" per sede
- Validazione input `banda_collagene_um` / `iel_count` (range 0–100, arrotondamento, toast di warning su valore non valido)
- Badge 🔶 FAC visibile nella lista campioni
- Version check al caricamento di un caso salvato (warning in console se salvato con versione diversa dall'app)
- Pulizia: rimosso dead code residuo (`currentSite`, definizione orfana `calculateNancyPerSpecimen`, `topoPattern` non usato nel blocco RCU)

### v3.1.5 (Maggio 2026) — *Scoring live + UX*
- Pannello "Orientamento in tempo reale" nella tab Campioni: mostra Crohn/RCU/IBDU con etichette qualitative, headline interpretativo, warning topografico e nota granulomi — aggiornato ad ogni modifica, senza bloccare il caso
- Pannello collassabile (▲/▼) per non occupare spazio quando non serve
- Sostituiti tutti gli `alert()` bloccanti con toast non bloccanti (verde = successo, arancio = warning) che scompaiono automaticamente dopo 2.5 secondi

### v3.1.4 (Maggio 2026) — *Bug fix form di modifica*
- Fix: `erosioni_ulcerazioni` rimossa dai finding colonici in `EditSpecimenForm` e `updateSpecimen()` (campo ileale, non doveva apparire nei campioni colonici)
- Fix: `mucinGranulomaLikely` ora gestito manualmente tramite checkbox nel form di modifica (prima veniva auto-inferito perdendo l'impostazione manuale del wizard)
- Fix: label "→ chiede Nancy" nei bottoni di diagnosi veloce ora contestuale (mostra "chiede Nancy" solo se IBD nota = RCU, altrimenti "chiede grado attività")

### v3.1.3 (Febbraio 2026) — *Localizzazione italiana + fix tecnici*
- Terminologia italiana corretta: "granuloma mucinoso", "overespressione", "perdita completa/Null", "reperti"
- `N/A` → `—` nella colonna displasia del referto
- Ileo senza attività → "Nella norma" (non "Quiescente": l'ileo non è in remissione, è semplicemente non coinvolto)
- Fix: MDT flag ora abilitato anche per casi da diagnosi veloce (rimossa guardia `simulation` che lo sopprimeva)
- Fix: reset `altreColiti` completo in `generateSpecimensFromDiagnosi` (inclusi `banda_collagene_um` e `iel_count`)
- Fix: `facPresente: false` esplicito nei campioni auto-generati
- Fix: rimossa dead computation `calculateNancyPerSpecimen()` in `SpecimenList`

### v3.1.2 (Febbraio 2026) — *Fix WYSIWYG referto normale*
- Allineamento tra view e testo copiato per mucosa normale: bullet points e ordine sedi ora identici in entrambi
- Fix topografico pouch/anastomosi: escluse dall'analisi continua/discontinua
- FAC riportata per sede (sia in tabella che nel testo copiato)
- Versioning allineato tra header, footer e modal disclaimer

### v3.1.x (Gennaio–Febbraio 2026) — *Stabilizzazione*
- Fix minori workflow wizard (salvataggio intermedio, ripristino valori a navigazione avanti/indietro)
- Ottimizzazione `updateSiteSelectionUI()`: aggiornamento chirurgico senza `render()` completo alla prima spunta

### v3.0.9 (Gennaio 2026) — *Nancy solo RCU follow-up · Scoring qualitativo*
- Nancy Index abilitato **solo** se IBD nota = RCU in follow-up
- Rimosso warning "Nancy non applicabile se ileo presente" (ora semplicemente non mostrato)
- Scoring mostrato solo con etichette qualitative, nessuna percentuale visibile all'utente
- Fix ranking neutrofili Nancy (lieve → moderata → marcata)

### v3.0.8 (Gennaio 2026) — *Lean Expert*
- Rimozione watermark "SIMULAZIONE DIDATTICA" e checkbox `userConfirmedReview`
- MDT flag abilitato anche per casi da diagnosi veloce
- Semplificazione flusso diagnosi veloce

### v3.0.7 (Dicembre 2025) — *Epistemic Guard*
- Nancy con warning se pattern non UC-classico
- Skip lesions smart: campionamento parziale → "indeterminabile" anziché falsi skip
- Blocco copia referto se simulazione non confermata (poi rimosso in v3.0.8)

### v3.0.6 — *Simulation Safe*
- Watermark "SIMULAZIONE DIDATTICA" (poi rimosso)
- IBDU: rimosso trigger "low score = IBDU"
- Nota limite biopsia mucosa per Crohn senza granulomi

### v3.0.5 — *Quick Sites*
- Griglia visiva selezione sedi
- Diagnosi veloce con auto-compilazione
- Etichette qualitative scoring (Basso / Borderline / Compatibile / Forte)
- Flag MDT automatico
- Fix: `rectumSpared` bug, reset `altreColiti`

### v3.0.3 — *Enhanced UX · Workflow multi-sede bulk*
- Wizard multi-sede con step indicator e navigazione
- Salvataggio bulk di tutti i campioni in un'unica operazione
- Riduzione click stimata ~53% per caso con 5 sedi

### v3.0.2 e precedenti
- Architettura base: scoring Crohn/RCU/IBDU, Nancy Index, pattern topografico, displasia e p53, lock caso dopo referto

---

## 🏗️ Architettura

```
index.html (standalone)
├── State Management
│   ├── specimens[]
│   ├── ihcData{}
│   ├── ibdNota{}
│   ├── altreColiti{}
│   ├── diagnosiVeloce{}
│   ├── selectedSites[]
│   ├── multiSiteMode / siteSelectionDone
│   ├── wizardSiteIndex / wizardData{}
│   └── flags (caseLocked, reportGenerated, editingSpecimenIndex)
│
├── Scoring Engine
│   ├── calculateScoring() → Crohn/RCU raw + normalized (interno)
│   ├── calculateIBDUScore() → da contraddizione morfologica
│   ├── interpretScoringGraduated() → headline + level + epistemicNote
│   └── detectContradictoryPatterns() → note metodologiche
│
├── Nancy Engine
│   ├── shouldShowNancy() → bool
│   ├── calculateNancyIndex() → score + interpretation + details
│   └── calculateNancyPerSpecimen() → score per sede (tabella)
│
├── Topographic Engine
│   ├── analyzeTopographicPattern() → skip / continuity / warning
│   └── hasInflammatoryFindings() → per sede (esclude displasia)
│
├── Validation Engine
│   ├── validateClinicalLogic() → alert clinici per sede
│   └── shouldFlagMDT() → casi da discussione multidisciplinare
│
├── Report Generator
│   └── generateReport() → oggetto completo con metadata
│
└── UI Components (template literals)
    ├── TabNavigation
    ├── IbdNotaPanel
    ├── SpecimenForm → SiteSelectionWithDiagnosi → MultiSiteWorkflow (wizard)
    ├── SpecimenList / EditSpecimenForm
    ├── IHCPanel
    ├── ScoringDisplay
    └── ReportTab
```

---

## 📁 Documentazione Correlata

| File | Contenuto | Versione indicata |
|------|-----------|-------------------|
| `NANCY_INDEX_QUICK_GUIDE.md` | Guida rapida al Nancy Index (0–4), criteri, FAQ | v2.4.0 |
| `PREREQUISITES.md` | Requisiti per utenti, test autovalutazione, linee guida per responsabili | v3.0.2 |
| `MANIFESTO_USO.md` | Piano introduzione tool, prevenzione automation bias, KPI | v3.0.2 |
| `CASI_DIDATTICI.md` | 5 casi dove il tool sbaglia (o ha ragione a essere indeciso) | v3.0.2 |

> **Nota**: i file di documentazione secondari riportano versioni precedenti nell'header. Il contenuto è ancora valido; gli screenshot di output si riferiscono a versioni precedenti.

---

## 🔮 Roadmap

- [ ] Export JSON per casistica e audit
- [ ] Log decisionale per teaching (tracciabilità ragionamento)
- [ ] Modalità lettura referto (solo testo, senza UI diagnostica)
- [ ] Scoring ECCO aggiornato con pesi revisionati
- [ ] Validazione su casistica esterna
- [ ] Paper metodologico (*Virchows Archiv* / *Histopathology*)

---

## 👤 Autore

**Dr. Filippo Bianchi**  
Direttore SC Anatomia Patologica  
ASST Fatebenefratelli-Sacco, Milano  
GitHub: [@infingardo](https://github.com/infingardo)  
Email: filippo.bianchi@asst-fbf-sacco.it

---

## 📄 Licenza

Uso interno e didattico. Non validato per uso clinico autonomo.

---

## 🙏 Ringraziamenti

- Duccio Petrella (collaborazione PDTA colorettale/gastrico)
- Claude AI — Anthropic (sviluppo iterativo)
- Scuola Rosai (metodo)

---

*"Questo strumento riduce il rischio di overdiagnosis nei giovani. È raro. Ed è il massimo complimento possibile."*
