# Finavia Flights for Home Assistant

Home Assistant integration that turns the departures and arrivals at Finavia's airports into departure board sensors.

[![GitHub Release][releases-shield]][releases] [![GitHub Release Date][release-date-shield]][releases] [![Downloads][downloads-shield]][releases] [![Marketplace][marketplace-shield]][marketplace] [![License][license-shield]](LICENSE)

<img src="https://raw.githubusercontent.com/jesmak/finavia_flights/main/docs/images/dashboard-light.png#gh-light-mode-only" width="1032" alt="An airport's departures and arrivals side by side on two departure boards, the next flight of each large with its countdown, a cancelled departure, two landed arrivals dimmed, and each flight's delay and its gate or area at the end of its line">
<img src="https://raw.githubusercontent.com/jesmak/finavia_flights/main/docs/images/dashboard-dark.png#gh-dark-mode-only" width="1032" alt="An airport's departures and arrivals side by side on two departure boards, the next flight of each large with its countdown, a cancelled departure, two landed arrivals dimmed, and each flight's delay and its gate or area at the end of its line">

## What is it?

A custom component that lists the next flights leaving and landing at any of Finavia's airports in Finland, from
Helsinki-Vantaa to Ivalo. An airport's departures are one sensor and its arrivals another, with each flight's number,
destination or origin, scheduled and estimated time, gate or baggage hall, and status. It's for seeing what is leaving
and what is coming in, a departure board on your dashboard, not for keeping track of a flight of your own.

Show the flights with [departures-card](https://github.com/jesmak/departures-card), which draws them as a departure
board, the next flight large with a countdown and the ones after it below, and can show an airport's departures and
arrivals side by side or as one list. Arrivals need departures-card 1.2.0 or newer, as an older card shows them as
departures. The sensors follow the
[departures format](https://github.com/jesmak/departures-card/blob/main/docs/departures-format.md), the same as the
stops of [Digitransit Live](https://github.com/jesmak/digitransit_live) and the stations of
[Digitraffic Live](https://github.com/jesmak/digitraffic_live), so one card can show an airport next to a bus stop.

The data comes from Finavia's Public Flights API, which needs a free API key of your own.

## Installation

### With the Marketplace

1. Open Settings › Marketplace and search for Finavia Flights
2. Open it and choose Install
3. Restart Home Assistant
4. Get an API key (below), add the integration in Settings › Devices & services, then add airports from its page

### Manual

1. Download the source code from the latest release
2. Copy the `custom_components/finavia_flights` folder to your Home Assistant installation's
   `config/custom_components` folder
3. Restart Home Assistant
4. Get an API key (below), add the integration in Settings › Devices & services, then add airports from its page

### An API key

1. Sign up on [Finavia's API portal](https://apiportal.finavia.fi/)
2. Subscribe to the **Public Flights** API, which is free
3. Copy the key from the portal's **Profile** page

## Settings

### Integration

| Name    | Type     | Description                                                   | Default  |
| ------- | -------- | ------------------------------------------------------------- | -------- |
| API key | password | Your key for Finavia's Public Flights API, checked when saved | required |

The key is asked for once. To change it, choose **Reconfigure** on the integration page. If Finavia stops accepting
it, Home Assistant asks for a new one there.

### Airport

Add with **Add airport** on the integration page. An airport's departures are a sensor named after it, and its arrivals
one with "arrivals" after the name, in Finnish when Home Assistant is in Finnish and in English otherwise:
`sensor.helsinki` and `sensor.helsinki_arrivals` in English, `sensor.helsinki_vantaa` and
`sensor.helsinki_vantaa_saapuvat` in Finnish. Each of an airport's directions can be added once.

| Name              | Type   | Description                                                                                | Default  |
| ----------------- | ------ | ------------------------------------------------------------------------------------------ | -------- |
| Airport           | choice | One of Finavia's 19 airports                                                               | required |
| Flights           | choice | Departures, arrivals or both, which makes the two sensors from one request                 | both     |
| Number of flights | number | How many flights not cancelled each sensor lists, 1–30, with the cancelled ones among them | 10       |

Changing an airport changes only the number of flights. To follow another airport or direction, remove the old one
first, then add it.

## Sensors

A departures sensor's state is the time of the next departure that isn't cancelled, an arrivals sensor's the next
arrival that isn't cancelled and hasn't landed. Both are Finavia's estimate when it has one and otherwise the
scheduled time.
The attributes follow the [departures format](https://github.com/jesmak/departures-card/blob/main/docs/departures-format.md):

| Attribute            | Description                                   |
| -------------------- | --------------------------------------------- |
| `departures_version` | Version of the departures format, `1`         |
| `direction`          | `departures` or `arrivals`                    |
| `stop_id`            | The airport's IATA code, e.g. `HEL`           |
| `stop_name`          | The airport's name                            |
| `departures`         | The next departures or arrivals, soonest first |
| `attribution`        | Data credit                                   |

Each flight has:

| Key         | Description                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------------ |
| `id`        | The scheduled date and flight number, the same on every update                                   |
| `line`      | Flight number, e.g. `AY9001`                                                                     |
| `mode`      | Always `plane`                                                                                   |
| `headsign`  | A departure's destination, or an arrival's origin, with any stops on the way, such as `Kittilä, Ivalo` |
| `scheduled` | Scheduled time of departure or arrival                                                           |
| `estimated` | Finavia's time when it has one, a landed flight's landing time first, otherwise the scheduled time |
| `realtime`  | Whether `estimated` comes from Finavia rather than the timetable                                 |
| `delay`     | Seconds late, negative when early, when `estimated` comes from Finavia                           |
| `platform`  | A departure's gate once one has been given, or an arrival's baggage hall at Helsinki-Vantaa      |
| `cancelled` | `true` when the flight is cancelled                                                              |
| `arrived`   | `true` when the flight has landed                                                                |
| `notice`    | The flight's status, such as Go to gate, Final call, Gate closed or Approaching                  |

Destinations and origins are in Finnish when Home Assistant is in Finnish and Finavia has a Finnish name, otherwise in
English. Statuses are in Finnish, Swedish or English, following Home Assistant's language, and in English when Finavia
has no text in that language. A cancelled or landed flight has no notice, because the card says so itself, and neither
has a delayed flight whose status only says its time is estimated, since the card shows the new time and the delay.
Keys with no value are left out.

Departures that have left are not listed. A departure more than a minute past its time is left out, as departures-card
would hide it anyway, cancelled ones included, as Finavia keeps them in its data for a day and a half. An arrival stays
until half an hour past its time, for a landed flight its landing time when Finavia gives one, long enough to meet
someone at the hall. A cancelled flight is listed as cancelled for as long, even when Finavia gives it a departure or
landing time. The number of flights counts those not cancelled, still to come for arrivals, and the cancelled ones among
them are listed too, so a run of cancellations doesn't push the next flight off the list. The latest two arrivals that
are over, landed or cancelled and past their time, are listed besides them. Only the next flight's time is stored in the
recorder, not the list.

Flights are fetched every 10 minutes, both directions of an airport in one request. Finavia's data covers the whole
day and a half every time, about 400 KB for Helsinki-Vantaa's departures and as much again for its arrivals, so
fetching more often would mostly move the same data again. If a fetch fails the sensors become unavailable until the
next one works.

## Examples

### A departure board

```yaml
type: custom:departures-card
entities:
  - sensor.helsinki
```

### Departures and arrivals in one list

Each flight then shows whether it is leaving or landing.

<img src="https://raw.githubusercontent.com/jesmak/finavia_flights/main/docs/images/one-list-light.png#gh-light-mode-only" width="510" alt="An airport's departures and arrivals as one list by time, each flight with a takeoff or landing icon, the next departure large, landed arrivals dimmed and a cancelled departure with an outlined badge">
<img src="https://raw.githubusercontent.com/jesmak/finavia_flights/main/docs/images/one-list-dark.png#gh-dark-mode-only" width="510" alt="An airport's departures and arrivals as one list by time, each flight with a takeoff or landing icon, the next departure large, landed arrivals dimmed and a cancelled departure with an outlined badge">

```yaml
type: custom:departures-card
combine: true
entities:
  - sensor.helsinki
  - sensor.helsinki_arrivals
```

### An airport beside a bus stop

```yaml
type: custom:departures-card
entities:
  - entity: sensor.oulu
  - entity: sensor.lentoasema_0001
    subtitle: Bus to the centre
```

## Data

The flight data comes from [Finavia](https://www.finavia.fi/)'s Public Flights API. Finavia's API portal states no
terms or licence for it, and the sensors credit it as "Finavia".

This is an unofficial integration. It isn't made, endorsed or supported by Finavia, and has no connection to it. Each
user signs up for an API key of their own on Finavia's API portal. The icon is Finavia's logo, a trademark of Finavia,
and is used only to show where the data comes from.

### How it is fetched

One request per airport every 10 minutes, to `apigw.finavia.fi/flights/public/v0/flights/<kind>/<airport>` with the
key in an `app_key` header, `dep` for departures, `arr` for arrivals and `all` for both. The answer is XML with every
flight from the previous evening to the next morning. Checking a
key fetches the departures of Enontekiö, one of the smallest airports.

Finavia's status codes differ between airports, so statuses are read by their English text instead. Helsinki-Vantaa
calls a departed flight `DEP` and a cancelled one `CNL`, where the others say `D` and `C`, and an estimate is `DLU`
leaving and `EST` landing. A flight counts as departed or landed when its status says so or it has an actual time,
unless it is cancelled, since a small airport's status can stay empty. An arrival's route lists the places the flight
has been to. When the airport itself is among them, only the places after it are the arrival's origin.

## Translating

The integration's UI texts are in `translations/<language>.json`. To add a language, copy `en.json` to the new
language's code and translate the values. Airport names are in `AIRPORTS` in `const.py`, and destinations and statuses
come from Finavia in Finnish, Swedish and English.

## Development

Requires Python 3.14.

```
python3.14 -m venv .venv
.venv/bin/pip install -r requirements_test.txt
.venv/bin/pytest
.venv/bin/ruff check .
```

| Path                           | What it contains                                        |
| ------------------------------ | ------------------------------------------------------- |
| `__init__.py`                  | Setup: one coordinator per airport                      |
| `config_flow.py`               | The API key, adding an airport and changing it          |
| `api.py`                       | The Public Flights API client                           |
| `flights.py`                   | Finavia's XML → departures in the departures format     |
| `coordinator.py`               | Fetching an airport's flights every 10 minutes          |
| `sensor.py`                    | The departures sensors                                  |
| `const.py`                     | Finavia's airports and the settings                     |
| `translations/<language>.json` | Home Assistant UI texts                                 |

## Contributing

Pull requests are welcome. Open them against the `dev` branch, where the work for the next release is collected.
`main` holds the latest release and moves only when a new one is made, so this README always describes the released
version.

## Support

Hey dude! Help me out for a couple of :beers: or a :coffee:!

<a href="https://www.buymeacoffee.com/jesmak"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-black.png" height="40" alt="Buy me a coffee"></a>

## License

MIT, see [LICENSE](LICENSE). The Finavia logo in `brand/` is Finavia's trademark and isn't covered by the licence.

[releases-shield]: https://img.shields.io/github/release/jesmak/finavia_flights.svg?style=for-the-badge
[release-date-shield]: https://img.shields.io/github/release-date/jesmak/finavia_flights?style=for-the-badge
[releases]: https://github.com/jesmak/finavia_flights/releases
[downloads-shield]: https://img.shields.io/github/downloads/jesmak/finavia_flights/total.svg?style=for-the-badge
[marketplace-shield]: https://img.shields.io/badge/Marketplace-Default-green.svg?style=for-the-badge
[marketplace]: https://my.home-assistant.io/redirect/marketplace_repository/?owner=jesmak&repository=finavia_flights&category=integration
[license-shield]: https://img.shields.io/github/license/jesmak/finavia_flights.svg?style=for-the-badge
