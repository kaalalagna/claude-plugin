---
name: find-birth-time
description: Use when a person's birth time on Kaala Lagna is unknown or uncertain and the user wants to find or correct it (birth time rectification) from dated happy life events such as marriage, children's births, or buying a house, land or vehicle.
---

# Find the birth time

1. Call `list_birth_profiles` and ask whose birth time to find. Never pick for them.
2. Ask for the part of the day if known (dawn, morning, afternoon, evening, night, late night),
   then the dates of happy life events: marriage, each child's birth, buying a house or land,
   buying a vehicle, other very happy events. Dates as exact as they know.
3. Call `find_birth_time` with `profile_id` and the events. It is free and does not change the
   profile.
4. Show the best time, how confident it is, and the close alternatives.
5. Only if the user agrees, call `apply_birth_time` with the chosen time. The originally entered
   time is kept on the profile.
