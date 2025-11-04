---
id: "servizi.codroipo"
title: "Servizi comunali – Schede (Codroipo)"
category: "servizi"
tags: ["codroipo","servizi","uffici","prenotazioni"]
language: "it"
timezone: "Europe/Rome"
owner: "Comune di Codroipo – Redazione servizi"
source_of_truth: false
updated_at: "2025-11-03"
visibility: "public"
priority: 1
canonical_questions:
  - "Qual è l'ufficio competente per la CIE?"
  - "Come si fa il cambio di residenza a Codroipo?"
  - "Chi gestisce la TARI a Codroipo?"
  - "Dove richiedo i certificati anagrafici?"
  - "A chi rivolgersi per il trasporto scolastico?"
abstain_if_not_found: true
office_refs:
  office.demografici:
    name: "Servizi Demografici – Anagrafe"
    url: "https://www.comune.codroipo.ud.it/it/amministrazione-223994/aree-amministrative-223995/amministrativa-e-servizi-demografici-239137/anagrafe-239156"
  office.tributi:
    name: "Tributi Comunali"
    url: "https://www.comune.codroipo.ud.it/it/amministrazione-223994/uffici-224001/tributi-comunali-243167"
  office.istruzione:
    name: "Ufficio Istruzione"
    url: "https://www.comune.codroipo.ud.it/it/amministrazione-223994/uffici-224001/istruzione-239243"
---

> **Uso previsto**: questo file è consultato dall’agente quando deve capire **quale ufficio** gestisce un determinato **servizio** e le **modalità principali** per richiederlo (specie per fissare appuntamenti).

## Carta d'Identità Elettronica (CIE)
**Ufficio competente:** `office.demografici` — Servizi Demografici – Anagrafe  
**Canali:** Sportello **su appuntamento** (rilascio/rinnovo in presenza).  
**Come si fa (sintesi):** si prenota un appuntamento e ci si presenta con i documenti richiesti; il rilascio avviene a cura del Ministero dell'Interno (consegna a domicilio).  
**Note per l’agente:** verifica eventuale **prenotazione obbligatoria** e la disponibilità slot; per smarrimento/furto è necessaria denuncia.  
**Fonti ufficiali:**  
- Scheda servizio CIE: https://www.comune.codroipo.ud.it/it/servizi-224003/carta-identita-elettronica-cie-241620  
- Modulistica/“Cosa serve” CIE: https://www.comune.codroipo.ud.it/it/amministrazione-223994/documenti-e-dati-224013/modulistica-224015/carta-identita-elettronica-cie-cie-allegati-cosa-serve-261683  
- Prenotazione appuntamento (CIE fra i servizi prenotabili): https://comune.codroipo.ud.it/it/servizi-224003/prenotazione-appuntamento-246821

### Metadati servizio
- `service_id`: service.cie
- `office_id`: office.demografici
- `appointment_required`: true
- `online_available`: false
- `source_urls`:
  - https://www.comune.codroipo.ud.it/it/servizi-224003/carta-identita-elettronica-cie-241620
  - https://www.comune.codroipo.ud.it/it/amministrazione-223994/documenti-e-dati-224013/modulistica-224015/carta-identita-elettronica-cie-cie-allegati-cosa-serve-261683
  - https://comune.codroipo.ud.it/it/servizi-224003/prenotazione-appuntamento-246821

---

## Cambio di residenza
**Ufficio competente:** `office.demografici` — Servizi Demografici – Anagrafe  
**Canali:** Online tramite **ANPR** (per cittadini maggiorenni registrati) **oppure** sportello **su appuntamento**.  
**Come si fa (sintesi):** presentare richiesta via portale ANPR oppure prenotare e presentare la dichiarazione allo sportello con i documenti previsti.  
**Note per l’agente:** per nuclei familiari o convivenze è spesso richiesto appuntamento; verifica eventuali tempi di definizione pratica.  
**Fonti ufficiali:**  
- Scheda servizio: https://www.comune.codroipo.ud.it/it/servizi-224003/cambio-di-residenza-239618  
- Informativa ANPR (servizio online nazionale): https://suap.regione.fvg.it/portale/cms/it/informazioni/notizie/Anagrafe-nazionale-attivo-in-tutta-Italia-il-cambio-di-residenza-online/  
- Prenotazione appuntamento: https://comune.codroipo.ud.it/it/servizi-224003/prenotazione-appuntamento-246821

### Metadati servizio
- `service_id`: service.residenza
- `office_id`: office.demografici
- `appointment_required`: true
- `online_available`: true
- `source_urls`:
  - https://www.comune.codroipo.ud.it/it/servizi-224003/cambio-di-residenza-239618
  - https://suap.regione.fvg.it/portale/cms/it/informazioni/notizie/Anagrafe-nazionale-attivo-in-tutta-Italia-il-cambio-di-residenza-online/
  - https://comune.codroipo.ud.it/it/servizi-224003/prenotazione-appuntamento-246821

---

## Certificati anagrafici
**Ufficio competente:** `office.demografici` — Servizi Demografici – Anagrafe  
**Canali:** Sportello; alcuni certificati possono essere ottenuti **online via ANPR** (firma digitale e bollo virtuale ove previsto).  
**Come si fa (sintesi):** richiedere allo sportello o tramite ANPR i certificati (residenza, cittadinanza, stato di famiglia, stato libero, ecc.).  
**Note per l’agente:** verifica se il certificato richiesto è disponibile **online** per evitare appuntamenti non necessari.  
**Fonti ufficiali:**  
- Scheda servizio: https://www.comune.codroipo.ud.it/it/servizi-224003/certificati-anagrafici-239616

### Metadati servizio
- `service_id`: service.certificati-anagrafici
- `office_id`: office.demografici
- `appointment_required`: false
- `online_available`: true
- `source_urls`:
  - https://www.comune.codroipo.ud.it/it/servizi-224003/certificati-anagrafici-239616

---

## TARI – Tassa sui rifiuti
**Ufficio competente:** `office.tributi` — Tributi Comunali  
**Canali:** Ufficio Tributi; per aspetti operativi del servizio rifiuti e **TARIC** è coinvolto il gestore **A&T2000 SpA**.  
**Come si fa (sintesi):** iscrizione/variazione/cessazione posizioni TARI presso l’Ufficio Tributi; pagamento secondo scadenze comunali.  
**Note per l’agente:** per rifiuti puntuali (TARIC) e calendari operativi rinvia a comunicazioni del Comune e del gestore.  
**Fonti ufficiali:**  
- Scheda servizio TARI: https://www.comune.codroipo.ud.it/it/servizi-224003/tari-tassa-sui-rifiuti-241589  
- Ufficio Tributi (pagina ufficio): https://www.comune.codroipo.ud.it/it/amministrazione-223994/uffici-224001/tributi-comunali-243167  
- Nota su TARIC (comunicazione): https://www.comune.codroipo.ud.it/it/novita-224004/comunicati-224006/taric-tassa-sui-rifiuti-puntuale-corrispettiva-291686

### Metadati servizio
- `service_id`: service.tari
- `office_id`: office.tributi
- `appointment_required`: false
- `online_available`: false
- `source_urls`:
  - https://www.comune.codroipo.ud.it/it/servizi-224003/tari-tassa-sui-rifiuti-241589
  - https://www.comune.codroipo.ud.it/it/amministrazione-223994/uffici-224001/tributi-comunali-243167
  - https://www.comune.codroipo.ud.it/it/novita-224004/comunicati-224006/taric-tassa-sui-rifiuti-puntuale-corrispettiva-291686

---

## Trasporto scolastico
**Ufficio competente:** `office.istruzione` — Ufficio Istruzione  
**Canali:** Ufficio Istruzione; iscrizioni **annuali** con modulistica e scadenze; pubblicazione orari linee scuolabus per anno scolastico.  
**Come si fa (sintesi):** presentare domanda di iscrizione nei termini; consultare gli **orari** pubblicati e le comunicazioni ufficiali.  
**Note per l’agente:** evidenzia sempre le **finestre di iscrizione** e rinvia alla pagina ufficiale per modulistica aggiornata; per informazioni telefoniche/email usare i contatti dell’Ufficio Istruzione.  
**Fonti ufficiali:**  
- Scheda servizio Trasporto scolastico: https://www.comune.codroipo.ud.it/it/servizi-224003/trasporto-scolastico-241657  
- Orari a.s. 2025/26 (avviso): https://www.comune.codroipo.ud.it/it/novita-224004/avvisi-224007/orari-trasporto-scolastico-as-2025-2026-310263  
- Informativa iscrizioni a.s. 2025/26 (PDF): https://comune.codroipo.ud.it/media/files/030027/attachment/ISCRIZIONI_A.S_2EKEsOC._2025-2026.pdf

### Metadati servizio
- `service_id`: service.trasporto-scolastico
- `office_id`: office.istruzione
- `appointment_required`: false
- `online_available`: false
- `source_urls`:
  - https://www.comune.codroipo.ud.it/it/servizi-224003/trasporto-scolastico-241657
  - https://www.comune.codroipo.ud.it/it/novita-224004/avvisi-224007/orari-trasporto-scolastico-as-2025-2026-310263
  - https://comune.codroipo.ud.it/media/files/030027/attachment/ISCRIZIONI_A.S_2EKEsOC._2025-2026.pdf

---

### Avvertenze per l’agente
- In caso di **informazioni mancanti** o dubbi (es. costi, requisiti specifici), **astieniti** e proponi di consultare la pagina ufficiale del servizio o contattare l’ufficio competente.
- Evita date relative; usa sempre riferimenti **assoluti** (es. “A.S. 2025/26”).
- Indica chiaramente se è richiesta la **prenotazione**.
- Preferisci i **canali online** quando disponibili (es. ANPR per certificati/residenza).