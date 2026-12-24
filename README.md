# Universal TV Remote

Progressive Web App in italiano, installabile da Chrome su Android.

## Pubblicazione
Il workflow GitHub Actions pubblica il sito su GitHub Pages a ogni push su `main`. Se necessario, vai in **Settings → Pages** e scegli **Build and deployment → Source: GitHub Actions**.

URL previsto: https://gennaropalomba14-source.github.io/Universal-TV-Remote/

## Installazione
Apri l'URL pubblicato con Chrome → menu ⋮ → **Installa app** oppure **Aggiungi a schermata Home**. È una PWA, non un APK e non viene pubblicata automaticamente sul Play Store.

## Limiti tecnici
Non esiste un protocollo unico per tutte le TV. Una PWA non può scandire liberamente la rete locale né inviare infrarossi senza hardware e supporto specifico. Web Bluetooth richiede la selezione esplicita di un dispositivo e non garantisce che una TV esponga un profilo di controllo remoto. Alcune TV richiedono rete condivisa, pairing o conferma sul televisore. L'app non aggira autorizzazioni e non dichiara collegamenti non verificati.