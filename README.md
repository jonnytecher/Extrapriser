# Grön Deal – GitHub Pages-projekt

## Viktigt om datainsamlingen
Projektet innehåller en färdig webbplats, ett konservativt ingrediensfilter och en veckoschemalagd GitHub Actions-körning. Det finns däremot ingen verifierad, fri och publik API-feed som levererar samtliga aktuella extrapriser från ICA, Coop, Willys, Hemköp, Lidl och City Gross i ett gemensamt format.

Därför måste `FEED_URL` kopplas till en faktisk datakälla innan automatisk insamling kan fungera. Programmet hittar inte på priser och visar inte exempeldata. Det är avsiktligt bättre att visa noll erbjudanden än att visa påhittade eller osäkert kontrollerade produkter.

Fyndkartan är ett öppet projekt med arbete kring butiks- och erbjudandedata för sex kedjor. Dokumentationen anger att erbjudandeflöden finns för ICA, Willys, Hemköp och Coop, medan Lidl saknar färdig erbjudandeadapter. Projektets README innehåller samtidigt olika statusuppgifter om hur långt erbjudande-API:et kommit. Kontrollera därför aktuell kod och licens innan det används som dataleverantör:
https://github.com/Armandur/fyndkartan

## Filer
- `index.html` – själva webbplatsen.
- `data/offers.json` – godkända extrapriser som sidan visar.
- `scripts/update_offers.py` – hämtar en JSON-feed, filtrerar ingredienser och skriver offers.json.
- `.github/workflows/update.yml` – kör uppdateringen varje måndag och vid manuell start.

## Publicera på GitHub Pages
1. Skapa ett nytt GitHub-repository, exempelvis `gron-deal`.
2. Ladda upp alla filer och mappar från projektet. Behåll mappstrukturen.
3. Öppna repositoryts **Settings → Pages**.
4. Under **Build and deployment**, välj **Deploy from a branch**.
5. Välj branch `main` och folder `/ (root)`, spara.
6. När GitHub Pages är klar får du en webbadress som slutar på `github.io/gron-deal/`.

## Koppla datakällan
1. Öppna **Settings → Secrets and variables → Actions → Variables**.
2. Skapa en repository variable med namnet `FEED_URL`.
3. Som värde ska du ange en HTTPS-adress som returnerar JSON enligt exemplet nedan.
4. Öppna **Actions → Uppdatera Grön Deal → Run workflow** för att testa.

Förväntat feed-format:
```json
{
  "offers": [
    {
      "store": "Willys",
      "product": "Exempelprodukt",
      "price": 19.9,
      "old_price": 25.9,
      "ingredients": "havre, vatten, rapsolja, salt",
      "url": "https://butikens-erbjudande-länk",
      "valid_from": "2026-12-01",
      "valid_to": "2026-12-07",
      "source": "Butikens kampanjfeed"
    }
  ]
}
```
Detta är bara ett schemaexempel – inte ett verkligt erbjudande.

## Om ingrediensfiltret
Filtret är avsiktligt strikt:
- vassle, löpe, gelatin, animaliskt fett, betakaroten/E160a och alkoholrelaterade ingredienser avvisas.
- E471, E472, E470, E570, E322/lecitin, aromer, enzymer och andra osäkra ämnen markeras som osäkra.
- Produkter utan ingredienslista godkänns inte.
- Okända ingrediensord gör att produkten inte publiceras.
- Endast erbjudanden med både kampanjpris och ett högre jämförelsepris publiceras.

Filtret kan inte bevisa frånvaro av processhjälpmedel som inte deklareras på förpackningen. Därför är "godkänd" en försiktig automatisk bedömning utifrån den tillgängliga ingredienslistan, inte en garanti från tillverkaren. Även godkända produkter bör kontrolleras mot aktuell förpackning.

## Gratisnivå och drift
GitHub Pages och GitHub Actions har kostnadsfria användningsnivåer, men gränser och villkor kan ändras. Följ GitHubs aktuella kvoter. Undvik att lägga privata API-nycklar i HTML eller i en publik JSON-fil. Om datakällan kräver hemlig nyckel ska den hanteras som GitHub Actions Secret och skriptet behöver anpassas för det.
