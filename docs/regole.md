# Regole di lavoro

Queste regole valgono per chiunque lavori sul progetto, persone o Claude.

## Segreti e dati
1. Password, chiavi API e token non vanno mai nel codice o nei documenti. Si usano `.env.local` (ignorato da Git) e `.env.example` (solo nomi, senza valori).
2. La chiave `SUPABASE_SERVICE_ROLE_KEY` si usa solo sul server, mai nel browser.
3. Ogni utente vede solo i propri dati. La protezione va nel database (Row Level Security), non solo nell'interfaccia.
4. I dati personali degli utenti non compaiono in log, test, screenshot o esempi pubblicati.

## Codice
5. Una modifica per commit, con messaggio chiaro in italiano (es. "Aggiunge calcolo delle ricorrenze mensili").
6. Ogni regola di calcolo (date, ricorrenze, totali, stati) ha un test in `lib/*.test.ts`.
7. Prima di chiudere un lavoro: `npm test` e `npm run build` devono passare.
8. La logica di dominio sta in `lib/`, separata dalle pagine in `app/`.

## Decisioni e documentazione
9. Ogni scelta non ovvia (stack, prezzi, limiti dei piani, dati raccolti, provider) va registrata in `docs/decisioni.md` con data e motivo.
10. Quando una funzione cambia, si aggiorna `docs/funzioni.md`.
11. Quando si completa una fase o si cambia priorità, si aggiorna `docs/roadmap.md`.
12. Ogni sessione di lavoro lascia una riga in `docs/sessioni.md`: cosa è stato fatto e cosa resta aperto.

## Prodotto e legale
13. Privacy policy, termini di servizio, IVA e fatturazione non sono scritti dal codice. Vanno verificati con un professionista prima del lancio di piani a pagamento.
14. Il prototipo in `prototipo/` è di riferimento: non va pubblicato così com'è.

## Lingua
15. Interfaccia, commenti di prodotto e documentazione sono in italiano. I nomi tecnici nel codice seguono la convenzione del linguaggio.
