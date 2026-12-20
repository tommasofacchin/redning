# REDNING: note per l'implementazione

Cose da fare quando si sviluppa l'app. Dove serve una decisione di Alessandro è indicato con **Da decidere**.

## Blind booking

- [ ] Il server non restituisce le scelte del partner finché il round non è chiuso. La regola sta nei permessi del database, non nell'interfaccia: se i dati arrivano al telefono, si leggono dalle richieste di rete.
- [ ] Modellare il round come macchina a stati: aperto, inviato da uno, chiuso, scaduto.
- [ ] Scadenza del round gestita dal server, così il round si chiude anche se un partner non risponde. **Da decidere:** cosa succede alla scadenza.

## Compiti e bilanciamento

- [ ] Compiti con ricorrenza e assegnazione fissa o a rotazione.
- [ ] Scambio di una singola istanza di un compito durante la settimana.
- [ ] Punti per compito e proporzione obiettivo come campi configurabili della coppia, non costanti nel codice. **Da decidere:** chi assegna i punti e chi segna un compito come fatto.
- [ ] Nella schermata principale mostrare l'andamento nel lungo periodo, non il punteggio della settimana.

## Domande e matching

- [ ] Domande a risposta chiusa (sì, no, forse). I no non vengono mai mostrati al partner. **Da decidere:** se resta anche il testo libero, che richiede un'AI.
- [ ] Se si usa l'AI: fornitore con elaborazione nell'UE, accordo sul trattamento dei dati e nessun uso dei dati per l'addestramento.

## Permessi e dati

- [ ] Ogni contenuto ha una visibilità: privato, condiviso con il partner, visibile al terapeuta.
- [ ] Una tabella dei consensi verso il terapeuta, revocabili voce per voce.
- [ ] Un'impostazione per servizio sulla riservatezza dei messaggi al terapeuta (alcuni servizi lavorano con la regola "niente segreti").
- [ ] Cifrare i campi sensibili, come le risposte e i motivi dei rifiuti.
- [ ] Niente contenuti nei log e negli strumenti di analisi.
- [ ] Accesso ai dati di produzione limitato e registrato.
- [ ] Ogni dato ha un proprietario. Prevedere la cancellazione, lo scollegamento della coppia e l'esportazione dei propri dati. **Da decidere:** cosa succede ai dati comuni se la coppia si separa.

## Sicurezza degli utenti

- [ ] Notifiche push con testi generici ("Hai un aggiornamento"). Nessun dato sensibile nella notifica, che passa anche dai server di Apple e Google: l'app scarica il contenuto dopo l'apertura.
- [ ] Uscita discreta: scollegarsi senza notifica all'altro partner e cancellare i propri dati in un passaggio.
- [ ] Data di nascita in registrazione, con un minimo di 18 anni.
- [ ] Consenso esplicito per i dati sulla vita sessuale e sulla salute (art. 9 GDPR), in una schermata separata dall'accettazione dei termini.
- [ ] Solo se ci sono premi: un account per numero di telefono, e premi solo dopo alcune settimane d'uso.

## Calendari

- [ ] Primo passo: un feed .ics in sola lettura (dall'app al calendario), con titoli neutri e link revocabile.
- [ ] Più avanti: sincronizzazione completa. Google Calendar richiede un'app OAuth verificata da Google; il calendario di Apple si legge solo dal telefono.

## GDPR, parte tecnica

- [ ] Backend e backup ospitati nello Spazio economico europeo.
- [ ] Accettare gli accordi sul trattamento dei dati con ogni fornitore (backend, email, notifiche, analisi).
- [ ] Scrivere una pagina per la DPIA: quali dati, dove sono ospitati, chi li vede, come sono cifrati, quanto restano, quali fornitori li ricevono.
- [ ] Tenere aggiornato il registro dei trattamenti quando si aggiunge un dato o un fornitore.
- [ ] Avere un modo per capire quali dati sono coinvolti in caso di violazione o fuga di dati, da notificare a Datatilsynet entro 72 ore.
