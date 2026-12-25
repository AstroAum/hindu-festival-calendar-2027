# Hindu festival calendar 2027, city by city

The day each major Hindu festival of 2027 is kept in **234 cities** in India and abroad — worked out from each city's own sunrise and time zone, the way the panchang does it. Diwali 2027 is **Thursday 28 October** in New York, London and Toronto, and **Friday 29 October** in India.

Made by [AstroAum](https://www.astroaum.in/hindu-festivals-2027). Free to use under CC BY 4.0 — see [Credit](#credit). Archived with a DOI on Zenodo: [10.5281/zenodo.25628788](https://doi.org/10.5281/zenodo.25628788) · also on [Kaggle](https://www.kaggle.com/datasets/astroaum/hindu-festival-dates-2027-by-city-234-cities) and [Hugging Face](https://huggingface.co/datasets/AstroAUmin/hindu-festival-dates-2027).

## Files

| File | What it holds |
|---|---|
| `data/all-cities.json` | Every city: name, country, time zone, coordinates, and its festivals (`key`, `name`, `date`) |
| `data/all-cities.csv` | The same, one row per city and festival: `city_slug, city, country, festival_key, festival, date` |
| `data/cities.csv` | The cities: slug, name, state or country, latitude, longitude, time zone, calendar page |

Dates are local calendar dates (YYYY-MM-DD) in the city's own time zone.

## Live API and calendar files

The same data, kept current, one city at a time:

- JSON: `https://www.astroaum.in/api/festival-calendar?city=new-york&format=json`
- CSV: `https://www.astroaum.in/api/festival-calendar?city=new-york&format=csv`
- Calendar (.ics, for Google Calendar, Outlook, Apple): `https://www.astroaum.in/api/festival-calendar?city=new-york`

Use any slug from `data/cities.csv`. For a website, the [free festival widget](https://www.astroaum.in/widgets) shows the coming festivals for a city and updates itself.

## How the dates are worked out

Each festival is kept on the day its tithi (lunar day) covers the festival's own time of day — sunrise, midday, pradosh (evening) or midnight — by the city's local clock. The tithi changes at one moment worldwide, but that moment falls on different local days, so many festivals come a day earlier in the Americas and Europe and a day later in Australia and New Zealand. The positions are sidereal (Lahiri ayanamsha).

Checked against Drik Panchang's own 2027 lists for 38 cities: 1,252 of 1,268 festival-days match. The 16 that did not are left out of the data rather than guessed. The other cities use the same engine and rules. Family and temple traditions sometimes keep a different day; where they do, theirs is the one to follow.

More: [why festivals fall on another day abroad](https://www.astroaum.in/hindu-festivals-2027/why-dates-differ) · [the study, city by city](https://www.astroaum.in/newsroom/hindu-festival-dates-abroad-2027) · [all open data](https://www.astroaum.in/open-data)

## Credit

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use, change and publish the data, including commercially, with credit. A line like this is enough:

```html
Festival dates: <a href="https://www.astroaum.in/hindu-festivals-2027">AstroAum</a> (CC BY 4.0)
```

Found a date your temple keeps differently? Open an issue or write to support@astroaum.in.
