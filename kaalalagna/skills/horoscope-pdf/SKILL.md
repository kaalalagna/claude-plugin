---
name: horoscope-pdf
description: Use when the user wants a horoscope PDF (jathagam, kundli, birth chart PDF) from Kaala Lagna for themselves or a family member, in Tamil, English, Hindi, Telugu, Malayalam or French, with a South or North Indian chart.
---

# Horoscope PDF

1. Call `list_birth_profiles` and ask whose horoscope they want. Never pick for them.
2. Call `get_horoscope_pdf` with `profile_id` and, if asked, `language` (ta, en, hi, te, ml,
   fr) and `chart_style` (south or north). Leave `chart_style` out unless the user asks: the
   default follows their Kaala Lagna language (North Indian for Hindi, South Indian otherwise).
   It is free.
3. Give the returned link as a clickable link and say it expires (download it soon).
