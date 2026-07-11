# AMA i tuoi capelli — sito web

Sito statico (HTML + CSS, nessun build) per il salone di parrucchiera
**AMA i tuoi capelli** di Antonella Masiero — Via Torre Belfredo 91, Mestre (VE).

Lo stile riprende il biglietto da visita del salone: carta avorio, logotipo
serif antracite, "i tuoi capelli" in corsivo calligrafico e fiori di magnolia
ad acquerello nei toni rosa antico.

## Struttura

```
index.html        pagina unica (hero, salone, servizi, galleria, orari, contatti)
css/style.css     stili
images/           foto del salone, biglietto da visita, logo estratto, favicon
robots.txt        direttive per i crawler + link alla sitemap
sitemap.xml       sitemap per i motori di ricerca
```

## Pubblicazione su https://amadiantonella.github.io

1. Creare l'account (o organizzazione) GitHub chiamato **amadiantonella**.
2. In quell'account creare un repository **pubblico** chiamato esattamente
   `amadiantonella.github.io`.
3. Caricare il contenuto di questa cartella nel branch `main`:
   ```bash
   git init
   git add .
   git commit -m "Sito AMA i tuoi capelli"
   git branch -M main
   git remote add origin https://github.com/amadiantonella/amadiantonella.github.io.git
   git push -u origin main
   ```
4. Per le repo `<utente>.github.io` Pages si attiva da solo: dopo qualche
   minuto il sito è online su https://amadiantonella.github.io
   (verificare in **Settings → Pages** che la source sia branch `main`, root).

I riferimenti SEO (canonical, og:url, sitemap, robots) puntano già a
`https://amadiantonella.github.io/`. Se in futuro si passa a un dominio
personalizzato (es. `amadiantonella.it`), aggiornare quegli URL in
`index.html`, `robots.txt` e `sitemap.xml`.
