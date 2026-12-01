# Nancy Histological Index - Guida Rapida v2.4.0

## 🎯 Cos'è il Nancy Index?

Sistema di scoring validato **(0-4)** per valutare l'attività istologica della **colite ulcerosa**.

**Riferimenti**: 
- **Validazione**: Marchal-Bressenot A et al. *Gut* 2017;66(1):43-49 (PMID: 26464414)

---

## ⚠️ IMPORTANTE v2.4.0: Nancy Solo per Colon

**Nancy Index è validato ESCLUSIVAMENTE per UC colica.**

Il tool **disabilita automaticamente** Nancy se:

| Condizione | Motivo |
|------------|--------|
| **Almeno 1 campione ileale** | Nancy non validato per ileo |
| **Granulomi presenti** | Pattern Crohn, non UC |
| **Score Crohn >70%** | Diagnosi Crohn probabile |

**Se Nancy è disabilitato**, il tool mostra:
```
Nancy Index: Non applicabile
Motivo: [Campioni ileali presenti / Granulomi / Pattern Crohn]
```

**Rationale**: Applicare Nancy a Crohn o ileite non ha senso clinico e genera confusione.

---

## 📊 Scoring System

| Score | Interpretazione | Definizione (Marchal-Bressenot 2017) |
|-------|-----------------|--------------------------------------|
| **0** 🟢 | Assenza di malattia istologica significativa | Nessuna ulcerazione né infiltrato acuto; infiltrato cronico assente o lievemente aumentato ("no or mild increase") |
| **1** 🔵 | Infiltrato cronico senza infiltrato acuto | Infiltrato cronico moderatamente o marcatamente aumentato ("moderate or marked increase"), senza infiltrato acuto |
| **2** 🟡 | Attività lieve | Infiltrato acuto (neutrofili) lieve |
| **3** 🟠 | Attività moderata | Infiltrato acuto moderato o severo |
| **4** 🔴 | Attività severa con ulcerazione | Ulcerazione ("visible epithelial injury and regeneration and/or fibrin and neutrophils and/or tissue granulation") |

**Fonte verificata sul PDF** (Marchal-Bressenot et al., Gut 2017;66:43-49, versione Online First 2015): algoritmo in **Figure 2**; definizioni degli item in **Table 1**; tabella dei punteggi in **Table 3**.
- *Chronic inflammatory infiltrate* = quantità di linfociti e plasmacellule nel campione (0 no increase · 1 mild but unequivocal increase · 2 moderate · 3 marked).
- *Acute inflammatory cell infiltrate* = presenza di neutrofili, graduata per **quantità** (none/mild/moderate/severe), **non per sede**: "Neutrophils in epithelium" e "Neutrophils in lamina propria" erano item candidati non selezionati, e nella Discussion gli autori osservano che definire l'infiltrato acuto in base alla sede dei neutrofili complica la valutazione. Una criptite lieve è quindi grado 2, non 3.
- La plasmocitosi basale è stata testata e non migliorava l'indice; la distorsione architetturale non è fra gli item.
- **Convenzione locale dello strumento** (non della fonte): gli ascessi criptici portano a grado 3.

**Nancy 0 non equivale a mucosa normale**: tollera un lieve aumento dell'infiltrato cronico e non valuta l'architettura (una RCU con distorsione criptica residua può essere grado 0). Lo strumento non scrive "mucosa nella norma" se l'infiltrato cronico è registrato come lieve.

*v3.4.0: rimossa la colonna "rischio di recidiva a 1 anno" attribuita a Battat et al. 2019: la citazione (PMID 31128305) non corrisponde a quel lavoro e le percentuali non hanno una fonte verificata.*

---

## 🔬 Come si Calcola

Nancy si calcola **automaticamente** dai reperti colon:

### Parametri Valutati

| Parametro | Derivato da |
|-----------|-------------|
| **Ulcerazioni** | Campo "ulcerazione" → Se presente → Nancy 4 |
| **Neutrofili** | Worst case: neutrofili_epitelio, ascessi_criptici |
| **Ascessi criptici** | Campo dedicato |
| **Infiltrato cronico LP** | Campo "infiltrato_cronico_lp": moderata/marcata → grado 1; assente/lieve → grado 0 (v3.4.0). Casi salvati senza il campo: proxy distorsione_architettura OR plasmacellule_basale, segnalato |

### Algoritmo

```
SE (ulcerazioni presenti) → Nancy 4
ALTRIMENTI SE (neutrofili moderati/severi OR ascessi) → Nancy 3
ALTRIMENTI SE (neutrofili lievi) → Nancy 2
ALTRIMENTI SE (infiltrato cronico LP moderato/marcato) → Nancy 1
  (la distorsione architetturale NON è un item del Nancy)
ALTRIMENTI → Nancy 0
```

---

## 🎨 Visualizzazione nel Tool

### Nancy ABILITATO (solo campioni colon, no granulomi)

```
┌─────────────────────────────────────┐
│ Nancy Histological Index      ┌───┐ │
│ Scoring attività UC (0-4)     │ 3 │ │ ← Badge colorato
│                               └───┘ │
│                                     │
│ Attività infiammatoria moderata     │
│                                     │
│                                     │
│ Dettagli:                           │
│ Ulcerazioni: No | Ascessi: Sì      │
│ Neutrofili: moderata                │
└─────────────────────────────────────┘
```

### Nancy DISABILITATO (ileo presente o granulomi)

```
┌─────────────────────────────────────┐
│ Nancy Histological Index            │
│                                     │
│ ⚠️ Non applicabile                  │
│                                     │
│ Motivo: Campioni ileali presenti    │
│                                     │
│ Nancy Index è validato solo per     │
│ UC colica (Marchal-Bressenot 2017)  │
└─────────────────────────────────────┘
```

---

## 💡 Casi d'Uso

### Caso 1: UC Sigma + Retto (Nancy ABILITATO)

**Input**:
- Campioni: sigma, retto (NO ileo)
- Granulomi: assenti
- Neutrofili intraepiteliali: moderata
- Ascessi criptici: presenti
- Ulcerazioni: assenti

**Output**:
- ✅ Nancy **3** (Attività moderata)
- Raccomandazione: Step-up terapeutico

---

### Caso 2: Ileo + Colon (Nancy DISABILITATO)

**Input**:
- Campioni: ileo, cieco, sigma
- Erosioni aftose ileo: presenti

**Output**:
- ❌ Nancy **Non applicabile** (campione ileale presente)
- Scoring IBD: Crohn XX%, UC YY%

---

### Caso 3: Colon con Granulomi (Nancy DISABILITATO)

**Input**:
- Campioni: sigma, retto
- Granulomi: presenti

**Output**:
- ❌ Nancy **Non applicabile** (pattern Crohn)
- Scoring IBD: Crohn alto

---

### Caso 4: UC in Remissione Completa

**Input**:
- Campioni: retto, sigma (NO ileo)
- Tutti reperti: assenti
- Architettura: normale

**Output**:
- ✅ Nancy **0** (Assenza di malattia istologica significativa)

---

## 📈 Nancy e Decisioni Terapeutiche

### Target: Nancy 0-1

| Score | Azione |
|-------|--------|
| **0** | ✓ Target raggiunto, mantenere terapia |
| **1** | ✓ Remissione, monitoraggio |
| **2** | ⚠️ Ottimizzare dose/compliance |
| **3** | ⚠️ Step-up terapeutico |
| **4** | 🚨 Escalation urgente |

### Follow-up Longitudinale

```
T0:   Nancy 4 → Inizio biologico
T3m:  Nancy 3 → Risposta parziale
T6m:  Nancy 1 → Remissione
T12m: Nancy 0 → Target raggiunto
```

---

## ⚠️ Limitazioni

1. **Solo UC colica** - Non usare per Crohn o IBDU
2. **Solo biopsie colon** - Disabilitato se c'è ileo (v2.4.0)
3. **Richiede biopsia adeguata** - Almeno 2 frammenti/sito
4. **Variabilità inter-osservatore** - κ=0.60-0.75
5. **Non sostituisce giudizio clinico**

---

## ❓ FAQ

**Q: Posso usare Nancy se ho ileo + colon?**  
A: **No**, dalla v2.4.0 Nancy è automaticamente disabilitato se c'è almeno 1 campione ileale. Nancy è validato solo per UC colica.

**Q: Perché Nancy è nascosto quando ci sono granulomi?**  
A: Granulomi = pattern Crohn. Nancy è specifico per UC, non ha senso applicarlo a Crohn.

**Q: Nancy 0 ma paziente sintomatico?**  
A: Possibili cause: sampling bias, IBS overlap, drug-induced symptoms. Nancy misura istologia, non clinica.

**Q: Nancy 4 = sempre escalation?**  
A: Non automaticamente. Valutare: durata terapia, compliance, dose/livelli. Ma Nancy 4 indica necessità di azione.

**Q: Differenza Nancy vs Geboes?**  
A: Nancy (0-4) è semplificato per uso clinico. Geboes (0-5.4) è più granulare per trial.

---

## 📚 Bibliografia

1. **Marchal-Bressenot A** et al. Development and validation of Nancy histological index for UC. *Gut* 2017;66:43-49. **PMID: 26464414**

2. **Mosli MH** et al. Histologic scoring indices for UC. *Inflamm Bowel Dis* 2017;23:1108-19. **PMID: 28445246**

---

## 🔄 Changelog Nancy

| Versione | Modifica |
|----------|----------|
| v2.2.0 | Nancy Index integrato |
| v2.2.2 | Nancy condizionale (no se granulomi/Crohn >70%) |
| **v2.4.0** | **Nancy disabilitato se campioni ileali** |

---

## 📞 Contatti

- **Email**: [filippo.bianchi@asst-fbf-sacco.it](mailto:filippo.bianchi@asst-fbf-sacco.it)
- **GitHub**: [github.com/infingardo/IBD](https://github.com/infingardo/IBD)
- **Istituzione**: SC Anatomia Patologica, ASST Fatebenefratelli-Sacco, Milano

---

<div align="center">

**Nancy Histological Index: 0-4 (5 livelli)**

Validato: Marchal-Bressenot 2017

**v2.4.0: Solo colon, disabilitato automaticamente se ileo presente**

</div>
