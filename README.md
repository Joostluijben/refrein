# Refrein: scan je Hitster-kaarten, speel vanaf het refrein

Een kleine webapp voor aan tafel. Scan de QR-code van een kaart en het nummer start via **jouw Spotify Premium**, direct bij het refrein. Het volume zwelt rustig aan en de titel komt nergens in beeld.

## Wat hij doet
- **Doorscannen.** De camera blijft aan, dus de volgende kaart vervangt het nummer meteen.
- **Refrein-schatting.** De app gebruikt de tijdstempels van songteksten (LRCLIB) en zoekt het eerste herhaalde blok. Vindt hij niets, dan start hij op ongeveer een derde van het nummer.
- **Bijsturen.** Gebruik −10 s / +10 s en tik op **📌 Refrein is hier**. De app onthoudt die plek per nummer.
- **Knoppen.** Pauze, terug naar het refrein, vanaf het begin.
- **Afspelen op elk Spotify-apparaat.** Telefoon, laptop, Sonos of slimme speaker: kies het in ⚙.
- **Edities.** Werkt met het basisspel en de uitbreidingen, via Jumbo's eigen kaartendatabase. Gewone Spotify-links in een QR-code werken ook.

## Eenmalig instellen (±10 minuten)

### 1. Zet de app online (GitHub Pages)
1. Maak op github.com een nieuwe **public** repository, bijvoorbeeld `refrein`.
2. Upload `index.html` via *Add file → Upload files*.
3. Ga naar *Settings → Pages* en kies *Deploy from a branch*, branch `main`, map `/ (root)`. Sla op.
4. Na een minuut staat hij op `https://<jouw-gebruikersnaam>.github.io/refrein/`.

### 2. Maak een Spotify-ontwikkelaarsapp
1. Ga naar <https://developer.spotify.com/dashboard> en log in met je Premium-account.
2. Kies **Create app**. Naam en omschrijving mag je zelf verzinnen.
3. Vul bij **Redirect URI** precies het adres van stap 1.4 in, inclusief de `/` aan het eind. De app laat dit adres ook zelf zien, met een kopieerknop.
4. Vink **Web API** aan en sla op. Kopieer de **Client ID**.
5. Wil iemand anders ook met een eigen account inloggen? Voeg die toe onder *User Management*. Sinds 2026 kunnen er maximaal 5 accounts per app inloggen.

### 3. Spelen
1. Open de app op je telefoon, plak de Client ID en log in.
2. Open Spotify op het apparaat waar het geluid uit moet komen en speel kort iets af. Kies dat apparaat daarna in ⚙.
3. Tik op **Camera aan** en scan.

## Goed om te weten
- **Kaartendatabase.** Lukt het ophalen bij Jumbo niet, dan zoekt de app de kaart op in de openbare kaartlijsten van [SongSeeker](https://github.com/andygruber/songseeker-hitster-playlists) (MIT-licentie) en zoekt hij het nummer daarna op via Spotify. Voor het Nederlandse basisspel (kaarten 1–308) werkt dat zeker. Het originele nummer krijgt voorrang boven live-versies, remixes en covers.
- **Jumbo-database handmatig laden.** De app probeert ook Jumbo's eigen database op te halen. Werkt dat niet in jouw browser, open dan via ⚙ de link naar de database, bewaar het bestand en kies het in de app.
- **Edities.** Komt een kaartnummer in meerdere edities voor, dan vraagt de app één keer welke editie je hebt.
- **Spoiler via Spotify.** Het vergrendelscherm of de Spotify-app laat de titel wél zien. Leg die telefoon dus omgekeerd neer, of speel af op een speaker.
- **Volume aanzwellen.** Werkt niet op elk apparaat. iPhones staan vaak niet toe dat Spotify van buitenaf het volume regelt.
- **Wat er bewaard wordt.** Alles blijft in je eigen browser. Er is geen server.
