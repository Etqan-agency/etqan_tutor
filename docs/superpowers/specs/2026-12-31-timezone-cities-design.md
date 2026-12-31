# Pick a time zone by city — design

Date: 2026-12-31. Size: a small change. Status: approved by the owner on 2026-12-31.

## Why

Academy owners are not technical. They know their city, not `Africa/Cairo`. Today's list names about
30 cities and then some 400 official zones, and has no search box, so an owner in Jeddah, Mansoura or
Dammam finds nothing.

## What changes

Wherever the dashboard asks for a time zone, a person types their city and picks it. That is six
places: academy settings, own profile, adding or editing a person, registration, the consultation
booking page and the consultation request dialog.

- **Search** by city in Arabic, English or Spanish, whatever the screen's language. Spelling
  differences that people make do not matter: `اسكندرية` finds `الإسكندرية`, `el mansura` finds
  Al Mansurah. Typing a country shows its cities, the biggest first.
- **Cities:** every town over 15,000 people in the Arab countries, every city over 100,000 elsewhere,
  and at least one city per country. About 7,600.
- **Each result** shows the city, its country, and the time there now.
- **Before typing,** the list shows today's most used cities.
- **Nothing found:** "No city with this name. Try a bigger city near you, or your country."
- **The list does not load:** the picker says so, still finds the zones it knows, and tries again the next time
  it opens.

## What is stored

The zone, as today. No backend change. So after a reload the field cannot say "Jeddah"; it says
"Saudi Arabia (Riyadh time)". Until then it shows the city that was picked. Jerusalem is listed
once and shows without a country, as it does today.

## Approaches

| Approach | Trade-off | Verdict |
|---|---|---|
| A search box on today's list | Small, but Jeddah and Mansoura are still missing | No |
| **Our own city list, in the dashboard** | Works offline and is free. About 130 KB, loaded only when someone opens a picker | **Picked by the owner** |
| A map service on the internet | Every city in the world. Costs money, needs a key, sends what people type to another company | No |

City names and zones come from GeoNames (CC BY 4.0, credited in the picker), and missing Arabic names
from Wikidata (CC0). `scripts/build-cities.py` in the dashboard repo builds the list.

## Not in this change

The "start your academy" and demo forms on the official site, where a visitor types a zone by hand.
They come next, on their own. The names of time zones shown elsewhere (last sign-in, registrations,
system status) stay as they are.
