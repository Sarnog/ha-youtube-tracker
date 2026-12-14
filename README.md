  <a href="#nl">NL</a> | <a href="#en">EN</a>

<div align="center">
  <!-- align="center" centreert alles binnen deze div -->
  <h1>
    <!-- h1 = grootste kop, standaard al dikgedrukt en groot -->
    <ins>YouTube Tracker</ins>
    <!-- ins = onderstreepte tekst op GitHub -->
  </h1>
</div>


##### <ins>NL</ins>

Houdt per YouTube-kanaal bij hoeveel video's je nog niet bekeken hebt, met een lijst
van die video's als attribuut zodat je ze direct op je dashboard kunt zetten.

<table>
  <tr>
    <td>Integratie toevoegen:</td>
    <td><a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=Sarnog&amp;repository=ha-youtube-tracker&amp;category=integration"><img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Open your Home Assistant instance and open this repository in the Marketplace (or HACS on older versions)."></a></td>
  </tr>
</table>

**Te installeren via de Marketplace (HA 2026.11+) of HACS (oudere versies) als eigen repository, of handmatig - zie [Installatie](#installatie).**

### Wat doet dit

Je voegt per kanaal een integratie-entry toe. Elk kanaal krijgt een sensor waarvan de
waarde het aantal ongeziene video's is, met de video's zelf als attribuut.

- Databron is de publieke RSS-feed van YouTube: geen API-key, geen quota
- Gebruikt de `UULF`-playlist, dus **zonder Shorts**
- Attribuut `videos` bevat titel, URL, thumbnail, publicatiedatum en twee klik-links
- Bekeken video's worden persistent opgeslagen en overleven een herstart
- Eén klik markeert een video als bekeken, met of zonder hem te openen

**Meer dan vijftien video's.** YouTube toont in de feed maar zo'n vijftien video's per
kanaal. Dat is een venster, geen archief: video nummer zestien verdwijnt eruit. Deze
integratie schrijft daarom bij elke ronde op wat ze ziet en bewaart dat zelf. Het
venster van YouTube schuift op, jouw lijst niet - een video verdwijnt pas als jij hem
afvinkt.

Vereist Home Assistant **2025.6.0** of nieuwer.

### Installatie

**Via de Marketplace** (aanbevolen, Home Assistant 2026.11 of nieuwer): klik de badge
bovenaan dit bestand, of voeg deze repository handmatig toe via **Instellingen >
Marketplace > Add from link** (rechtsboven), vul deze GitHub-URL in en kies zo nodig
type "Integratie".

**Via HACS** (Home Assistant ouder dan 2026.11): klik dezelfde badge, of voeg deze
repository handmatig toe als **custom repository** in HACS (HACS > drie puntjes >
Aangepaste repositories > deze GitHub-URL, categorie "Integratie").

**Handmatig**, als alternatief:

1. Kopieer de map `custom_components/youtube_tracker` naar de `custom_components`-map
   van je Home Assistant-configuratie.
2. Herstart Home Assistant.

Voeg daarna kanalen toe via **Instellingen > Apparaten & diensten > Integratie
toevoegen > YouTube Tracker**. Je kunt een channel-ID (`UC...`), een `@handle` of een
volledige kanaal-URL invullen.

### Instellingen per kanaal

| Optie | Standaard | Uitleg |
| --- | --- | --- |
| Tel video's mee vanaf | Begin vorige maand | Peildatum, rollend per maand |
| Aantal dagen terug | 30 | Alleen bij modus "aantal dagen", maximaal 365 |
| Verversen elke | 30 minuten | Minimaal 10 minuten |

De peildatum wordt berekend in de tijdzone van je Home Assistant, dus "begin van de
vorige maand" is echt middernacht bij jou en niet in UTC.

### Services

| Service | Uitleg |
| --- | --- |
| `youtube_tracker.mark_watched` | Markeer één video (`video_id` of `url`) |
| `youtube_tracker.mark_unwatched` | Zet één video terug op ongezien |
| `youtube_tracker.mark_all_watched` | Vink alles af, optioneel per sensor via `entity_id` |

### Op je dashboard

Elke video in het `videos`-attribuut heeft twee links:

| Link | Wat hij doet |
| --- | --- |
| `kijk_url` | Markeert de video als bekeken **en** opent hem op YouTube |
| `markeer_url` | Vinkt de video alleen af; je blijft op je dashboard |

Die tweede is handig als je een video buiten Home Assistant om al hebt gezien. Hij
antwoordt met een lege HTTP 204, waardoor je browser niet wegnavigeert. De sensor
verandert, dus de kaart werkt zichzelf bij.

**[`DASHBOARD.md`](DASHBOARD.md) bevat drie uitgewerkte kaarten**, van een
markdown-versie die overal werkt tot een raster van tegels met de thumbnail als
achtergrond, waarbij tikken de video opent en lang indrukken hem afvinkt.

Beide links werken zonder login, want anders zouden ze niet werken vanuit een
notificatie. In plaats van een wachtwoord zit er per video een handtekening in de URL,
die alleen jouw Home Assistant kan maken. Een onderschepte link geldt dus alleen voor
die ene video, nooit voor je hele lijst.

### Meldingen op je telefoon

Er zit een blueprint bij die een melding stuurt zodra er een nieuwe video verschijnt,
met de titel, de thumbnail en hoeveel je er nog open hebt staan. Tikken op de melding
opent de video en vinkt hem meteen af.

<table>
  <tr>
    <td>Blueprint importeren:</td>
    <td><a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSarnog%2Fha-youtube-tracker%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fyoutube_tracker%2Fnieuwe_video_notificatie.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Open your Home Assistant instance and show the blueprint import dialog for the new video notification blueprint."></a></td>
  </tr>
</table>

Je hoeft alleen je notificatiedienst in te vullen, bijvoorbeeld
`notify.mobile_app_telefoon`. De rest is optioneel: beperken tot bepaalde kanalen,
thumbnail aan of uit, wel of niet afvinken bij het openen, en groeperen per kanaal.

**Heb je een eigen notificatiescript?** Onder **Eigen verzendwijze** kun je dat
aanroepen in plaats van een notify-dienst. De blueprint zet dan `kop`, `bericht`,
`kanaal`, `titel`, `ongezien`, `gepubliceerd`, `video_id`, `thumbnail`, `doelurl`,
`meldingsacties` en `melding_tag` voor je klaar, zodat je ze op de veldnamen van je
eigen script kunt plakken:

```yaml
action: script.mijn_notificatiescript
data:
  ontvanger: telefoon
  message_title: "{{ kop }}"
  message_text: "{{ bericht }}"
  image: "{{ thumbnail }}"
  clickaction: "{{ doelurl }}"
  actions: "{{ meldingsacties }}"
  tag: "{{ melding_tag }}"
```

Vul daarnaast **Zelf de melding wissen** in, dan verdwijnt de melding ook netjes van
je scherm zodra je op *Afvinken* tikt:

```yaml
action: script.mijn_notificatiescript
data:
  ontvanger: telefoon
  message_text: clear_notification
  tag: "{{ melding_tag }}"
```

Dat werkt met elk script dat `message` en `tag` doorgeeft aan de companion-app: die
wist een melding zodra de tekst precies `clear_notification` is en de tag klopt. Geef
`melding_tag` dus ook mee bij het versturen, anders is de melding later niet terug te
vinden.

### Event

Bij een nieuwe, nog ongeziene video wordt `youtube_tracker_nieuwe_video` afgevuurd.
Het event bevat alles wat een automatisering nodig heeft, zodat je de sensor niet hoeft
op te zoeken:

| Veld | Inhoud |
| --- | --- |
| `kanaal` | Naam van het kanaal |
| `channel_id` | Het YouTube channel-ID |
| `video_id` | Het video-ID |
| `titel` | Titel van de video |
| `url` | Gewone YouTube-link |
| `thumbnail` | Miniatuur |
| `gepubliceerd` | Publicatiemoment |
| `kijk_url` | Afvinken én openen |
| `markeer_url` | Alleen afvinken |
| `ongezien` | Aantal ongeziene video's van dit kanaal, deze meegeteld |

### Beperkingen

- **Het archief werkt alleen vooruit.** Zodra je een kanaal toevoegt krijg je de
  vijftien video's die op dat moment in de feed staan; wat daarvóór is gepost, is niet
  meer op te halen. Vanaf dat moment mis je niets meer
- Staat Home Assistant lang uit en post het kanaal ondertussen meer dan vijftien
  video's, dan mis je het verschil alsnog
- Home Assistant kan **niet** zien dat je een video op youtube.com bekijkt; markeren
  gebeurt via `markeer_url`, `kijk_url` of een service
- De `UULF`-prefix is een niet-gedocumenteerde YouTube-truc; afgelopen livestreams
  kunnen er soms nog in zitten
- Bij het toevoegen van een kanaal wordt de eerste ronde stil verwerkt, anders krijg je
  vijftien meldingen ineens. Daarna levert elke nieuwe video een event op, ook video's
  die verschenen terwijl Home Assistant uit stond
- Het attribuut toont maximaal 50 video's; de teller zelf telt er wel meer
- Markeringen en het archief worden na 400 dagen opgeruimd

### Hoe het in elkaar zit

Wil je weten hoe de integratie is opgebouwd, of wil je eraan meesleutelen? De
opzet per laag en per bestand staat in [`ARCHITECTURE.md`](ARCHITECTURE.md).

### Ideeën en geschiedenis

Toekomstige uitbreidingen en ideeën staan in [`ROADMAP.md`](ROADMAP.md). De
wijzigingsgeschiedenis per versie staat in de
[release notes](https://github.com/Sarnog/ha-youtube-tracker/releases).

### Merken

YouTube en het YouTube-logo zijn handelsmerken van Google LLC. Deze integratie is
een hobbyproject en heeft geen enkele band met Google of YouTube; ze wordt er niet
door gemaakt, gesteund of goedgekeurd.

### Steun dit project ☕

Vind je deze integratie nuttig? Een kleine bijdrage houdt de koffie warm
en de commits komend. Volledig vrijblijvend natuurlijk!

<!-- Ko-fi badge via shields.io, geen externe tracking -->
[![Koop me een koffie op Ko-fi](https://img.shields.io/badge/Ko--fi-Koop%20me%20een%20koffie-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/sarnog)

<!-- GitHub Sponsors badge, toont live het aantal sponsors -->
[![Sponsor via GitHub](https://img.shields.io/github/sponsors/sarnog?style=for-the-badge&logo=github&label=Sponsors&color=EA4AAA)](https://github.com/sponsors/sarnog)


---



##### <ins>EN</ins>

Tracks how many videos you have not watched yet, per YouTube channel, with a list of
those videos as an attribute so you can put them straight on your dashboard.

<table>
  <tr>
    <td>Add integration:</td>
    <td><a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=Sarnog&amp;repository=ha-youtube-tracker&amp;category=integration"><img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Open your Home Assistant instance and open this repository in the Marketplace (or HACS on older versions)."></a></td>
  </tr>
</table>

**Install through the Marketplace (HA 2026.11+) or HACS (older versions) as a custom repository, or manually - see [Installation](#installation).**

### What this does

You add one integration entry per channel. Every channel gets a sensor whose value is
the number of unwatched videos, with the videos themselves as an attribute.

- The data source is YouTube's public RSS feed: no API key, no quota
- Uses the `UULF` playlist, so **without Shorts**
- The `videos` attribute holds the title, URL, thumbnail, publication date and two click links
- Watched videos are stored persistently and survive a restart
- One click marks a video as watched, with or without opening it

**More than fifteen videos.** YouTube's feed only shows about fifteen videos per
channel. That is a window, not an archive: video number sixteen drops out of it. This
integration therefore writes down what it sees on every round and keeps that itself.
YouTube's window moves on, your list does not - a video only disappears once you clear
it yourself.

Requires Home Assistant **2025.6.0** or newer.

### Installation

**Through the Marketplace** (recommended, Home Assistant 2026.11 or newer): click the
badge at the top of this file, or add this repository manually through **Settings >
Marketplace > Add from link** (upper-right corner), enter this GitHub URL and pick type
"Integration" if asked.

**Through HACS** (Home Assistant older than 2026.11): click the same badge, or add this
repository manually as a **custom repository** in HACS (HACS > three dots >
Custom repositories > this GitHub URL, category "Integration").

**Manually**, as an alternative:

1. Copy the `custom_components/youtube_tracker` folder into the `custom_components`
   folder of your Home Assistant configuration.
2. Restart Home Assistant.

Then add channels through **Settings > Devices & services > Add integration >
YouTube Tracker**. You can enter a channel ID (`UC...`), an `@handle` or a full
channel URL.

### Per-channel settings

| Option | Default | Explanation |
| --- | --- | --- |
| Count videos starting from | Start of last month | Cut-off date, rolling per month |
| Number of days back | 30 | Only in "number of days" mode, 365 at most |
| Refresh every | 30 minutes | 10 minutes at minimum |

The cut-off date is calculated in your Home Assistant's time zone, so "the start of
last month" really is midnight where you are, not in UTC.

### Services

| Service | Explanation |
| --- | --- |
| `youtube_tracker.mark_watched` | Mark a single video (`video_id` or `url`) |
| `youtube_tracker.mark_unwatched` | Put a single video back to unwatched |
| `youtube_tracker.mark_all_watched` | Clear everything, optionally per sensor through `entity_id` |

### On your dashboard

Every video in the `videos` attribute carries two links:

| Link | What it does |
| --- | --- |
| `kijk_url` | Marks the video as watched **and** opens it on YouTube |
| `markeer_url` | Only clears the video; you stay on your dashboard |

The second one is handy when you already watched a video outside Home Assistant. It
replies with an empty HTTP 204, which keeps your browser from navigating away. The
sensor changes, so the card updates itself.

**[`DASHBOARD.md`](DASHBOARD.md) holds three worked-out cards**, from a markdown
version that works everywhere to a grid of tiles with the thumbnail as background,
where tapping opens the video and holding clears it.

Both links work without a login, because otherwise they would not work from a
notification. Instead of a password, the URL carries a per-video signature that only
your Home Assistant can produce. An intercepted link therefore only covers that one
video, never your whole list.

### Notifications on your phone

A blueprint is included that sends a notification as soon as a new video shows up,
with the title, the thumbnail and how many you still have open. Tapping the
notification opens the video and clears it right away.

<table>
  <tr>
    <td>Import blueprint:</td>
    <td><a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSarnog%2Fha-youtube-tracker%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fyoutube_tracker%2Fnieuwe_video_notificatie.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Open your Home Assistant instance and show the blueprint import dialog for the new video notification blueprint."></a></td>
  </tr>
</table>

All you have to fill in is your notification service, for example
`notify.mobile_app_phone`. The rest is optional: limiting it to certain channels,
thumbnail on or off, clearing on open or not, and grouping per channel.

**Got your own notification script?** Under **Eigen verzendwijze** you can call it
instead of a notify service. The blueprint then hands you `kop`, `bericht`,
`kanaal`, `titel`, `ongezien`, `gepubliceerd`, `video_id`, `thumbnail`, `doelurl`,
`meldingsacties` and `melding_tag`, ready to map onto your own script's field names:

```yaml
action: script.my_notification_script
data:
  ontvanger: phone
  message_title: "{{ kop }}"
  message_text: "{{ bericht }}"
  image: "{{ thumbnail }}"
  clickaction: "{{ doelurl }}"
  actions: "{{ meldingsacties }}"
  tag: "{{ melding_tag }}"
```

Also fill in **Zelf de melding wissen**, and the notification disappears from your
screen the moment you tap *Afvinken*:

```yaml
action: script.my_notification_script
data:
  ontvanger: phone
  message_text: clear_notification
  tag: "{{ melding_tag }}"
```

This works with any script that passes `message` and `tag` through to the companion
app: it clears a notification as soon as the text is exactly `clear_notification` and
the tag matches. So do pass `melding_tag` when sending too, otherwise the
notification cannot be found again later.

### Event

When a new, still unwatched video shows up, `youtube_tracker_nieuwe_video` is fired.
The event carries everything an automation needs, so you do not have to look up the
sensor:

| Field | Contents |
| --- | --- |
| `kanaal` | Name of the channel |
| `channel_id` | The YouTube channel ID |
| `video_id` | The video ID |
| `titel` | Title of the video |
| `url` | Plain YouTube link |
| `thumbnail` | Thumbnail |
| `gepubliceerd` | Publication moment |
| `kijk_url` | Clear and open |
| `markeer_url` | Clear only |
| `ongezien` | Number of unwatched videos on this channel, this one included |

### Limitations

- **The archive only works going forward.** The moment you add a channel you get the
  fifteen videos that happen to be in the feed; anything posted before that is out of
  reach. From that point on you miss nothing
- If Home Assistant stays down for a long time and the channel posts more than fifteen
  videos meanwhile, you still miss the difference
- Home Assistant **cannot** tell that you are watching a video on youtube.com; marking
  happens through `markeer_url`, `kijk_url` or a service
- The `UULF` prefix is an undocumented YouTube trick; finished livestreams can still
  turn up in it occasionally
- When you add a channel the first round is processed silently, otherwise you would get
  fifteen notifications at once. After that every new video produces an event, including
  videos that appeared while Home Assistant was down
- The attribute shows 50 videos at most; the counter itself does count beyond that
- Markings and the archive are cleaned up after 400 days

### How it fits together

Want to know how the integration is built, or fancy tinkering with it? The setup
per layer and per file lives in [`ARCHITECTURE.md`](ARCHITECTURE.md).

### Ideas and history

Future additions and ideas live in [`ROADMAP.md`](ROADMAP.md). The per-version change
history lives in the
[release notes](https://github.com/Sarnog/ha-youtube-tracker/releases).

### Trademarks

YouTube and the YouTube logo are trademarks of Google LLC. This integration is a
hobby project with no connection to Google or YouTube whatsoever; it is not made,
endorsed or approved by them.

### Support this project ☕

Do you find this integration useful? A small contribution keeps the coffee warm and
the commits coming. Entirely optional, of course!

<!-- Ko-fi badge via shields.io, no external tracking -->
[![Buy me a coffee on Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/sarnog)

<!-- GitHub Sponsors badge, shows the sponsor count live -->
[![Sponsor via GitHub](https://img.shields.io/github/sponsors/sarnog?style=for-the-badge&logo=github&label=Sponsors&color=EA4AAA)](https://github.com/sponsors/sarnog)
