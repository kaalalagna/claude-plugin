---
name: panchang
description: Use when the user asks for the Panchang (panchangam) for today or a date on Kaala Lagna: tithi, nakshatra, yoga, karana, Rahu kalam and other daily timings, for a place or a family member's birth place.
---

# Panchang

1. Work out the date (default today) and the place: a place the user named, a family member's
   birth place (then use their `profile_id`), or Chennai by default.
2. Call `get_panchang` with `date` (YYYY-MM-DD), and `place` or `profile_id`. It is free and
   needs no profile choice unless the user wants a family member's place.
3. Show the tithi, nakshatra, yoga and karana and the day's timings (such as Rahu kalam) as
   returned, saying which place and date they are for.
