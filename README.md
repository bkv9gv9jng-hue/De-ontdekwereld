# De Ontdekwereld

Een offline-first webapp/PWA voor iPad, ontworpen voor Safari op iPadOS 16.7.16.

## Publiceren met GitHub Pages
1. Maak op GitHub een nieuwe repository aan (bijvoorbeeld `de-ontdekwereld`).
2. Upload alle bestanden en mappen uit deze map naar de hoofdmap van de repository.
3. Ga naar **Settings → Pages**.
4. Kies **Deploy from a branch**, selecteer `main` en `/(root)`, en sla op.
5. Open de getoonde GitHub Pages-URL één keer in Safari op de iPad terwijl internet beschikbaar is.
6. Tik op **Deel → Zet op beginscherm**.

## Offline gebruik
De service worker bewaart de appbestanden in de cache. Open de gepubliceerde app eerst online en wacht even voordat je offline gaat. iPadOS kan websitegegevens bij opslagdruk opruimen; offline opslag is daarom niet absoluut gegarandeerd.

## Belangrijk
- Dit is een PWA, geen native App Store-app.
- Voorlezen gebruikt de Nederlandse stem die op de iPad beschikbaar is. De stem kan per apparaat verschillen.
- Voortgang en pincode worden lokaal in Safari opgeslagen; er is geen cloudback-up of synchronisatie.
- De pincode is een eenvoudige ouderlijke toegangsdrempel, geen sterke beveiliging tegen iemand die technisch de browseropslag of broncode kan aanpassen.
- Voor updates moet je de bestanden in GitHub aanpassen. Verhoog dan in `sw.js` de cacheversie (`ontdekwereld-v1` naar `ontdekwereld-v2`).
