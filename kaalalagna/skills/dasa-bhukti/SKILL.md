---
name: dasa-bhukti
description: Use when the user asks about Vimshottari Dasa/Bhukti (mahadasha, antardasha, life periods) on Kaala Lagna: which period is running now, when it ends, or which period was running on a past or future date.
---

# Dasa / Bhukti

1. Call `list_birth_profiles` and ask whose periods they mean. Never pick for them.
2. Call `get_dasha_details` with `profile_id`, and `at_date` (YYYY-MM-DD) if the user asked
   about a particular date. It is free.
3. Show the running Mahadasa and Bhukti with their start and end dates, and what comes next.
4. If the birth time is marked approximate, unknown or window, say that the period dates
   depend on it, and offer the find-birth-time skill.

What a period means for the person is a personal reading: offer the ask-astrologer skill
(uses credits).
