# StaffNOW Team

Dashboard interna With You Agency: mini eventi, staff per giorno e orario, check-in in location / da remoto / self check-in con QR. Nessun login: chi ha il link la usa.

## Stato (1 dic 2026)
- Google Sheet: "StaffNOW Team – dati" (agenziawithyou@gmail.com), script "StaffNOW Team API"
- API: https://script.google.com/macros/s/AKfycbxDmxYnZDRq4piNMVA0rFkWWZuqQ-oAiRG87BugPzaT1PB3i1STAUY_iGOZhee3uk2ngQ/exec
- DNS Aruba: CNAME team → clamaxroy.github.io

## 1. Backend (Google Sheet + Apps Script)
1. Con `agenziawithyou@gmail.com` crea un Google Sheet "StaffNOW Team – dati".
2. **Estensioni → Apps Script**, incolla `Code.gs`, salva.
3. Seleziona la funzione `setup` → **Esegui** → autorizza.
4. Imposta il fuso: ⚙️ Impostazioni progetto → Fuso orario **(GMT+01:00) Roma**.
5. **Esegui il deployment → Nuovo deployment → App web** — Esegui come: *Me* · Chi ha accesso: *Chiunque*.
6. Copia l'URL `/exec` e incollalo in `index.html`: `const API_URL = 'https://script.google.com/macros/s/.../exec';`

## 2. Frontend (GitHub Pages)
1. Repository: **github.com/clamaxroy/staffnow-team** (pubblico).
2. Carica `index.html` e `CNAME`.
3. **Settings → Pages** → Source: *Deploy from a branch* → `main` / root → Save.
4. Custom domain: `team.checkfast.it` → dopo la verifica DNS spunta **Enforce HTTPS**.

## 3. DNS su Aruba
Pannello Aruba → checkfast.it → **Gestione DNS** → aggiungi record:

| Tipo  | Nome | Valore                 |
|-------|------|------------------------|
| CNAME | team | clamaxroy.github.io    |

La propagazione richiede da pochi minuti a qualche ora. Gli altri sottodomini (staffnow.checkfast.it) e le caselle email non vengono toccati.

## Link
- Dashboard: `https://team.checkfast.it`
- Evento: `https://team.checkfast.it/#/e/<id>` (pulsante 💬 Condividi)
- Self check-in staff: `https://team.checkfast.it/#/c/<id>` (pulsante 📱 QR)

## Note
- Senza `API_URL` l'app gira in modalità prova (dati solo nel browser).
- Si aggiorna da sola ogni 20 secondi: più colleghi possono lavorare sullo stesso evento.
- I dati si vedono e si correggono anche direttamente nel Google Sheet.
- La pagina non è indicizzata dai motori di ricerca (`noindex`), ma chi conosce l'indirizzo può aprirla.
