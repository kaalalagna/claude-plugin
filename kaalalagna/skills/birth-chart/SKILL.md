---
name: birth-chart
description: Use when the user wants to see a birth chart (jathagam, kundli, rasi chart) for themselves or a family member on Kaala Lagna: Lagna, Moon sign (rasi), birth star (nakshatra) and where each planet is.
---

# Birth chart

1. Call `list_birth_profiles` and ask the user whose chart they mean. Never pick for them.
   If the person isn't there yet, use the add-family-profile skill.
2. Call `get_birth_chart` with that `profile_id`. It is free.
3. Show, for that person (say whose chart it is):
   - Lagna (ascendant), Moon sign (rasi) and birth star (nakshatra with pada);
   - each planet's sign, as a short list or table.
4. Offer the next steps in one line: current Dasa/Bhukti (dasa-bhukti), a horoscope PDF
   (horoscope-pdf), or a personal question (ask-astrologer, uses credits).

Don't interpret the chart yourself; readings come from Kaala Lagna.
