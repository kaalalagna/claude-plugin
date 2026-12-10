---
name: add-family-profile
description: Use when the user wants to add a person to their Kaala Lagna account (themselves, spouse, child, parent or friend) to see their chart, or to correct or remove a birth profile.
---

# Add or change a birth profile

Add:
1. Ask for the name, gender, birth date and birth place, and the birth time with how sure they
   are: exact, about (within 30 minutes), only the part of the day, or unknown.
2. Call `search_birth_place` with the place (and `birthdate`), show the matches, and let the
   user pick one. Never guess the place.
3. Confirm all the details with the user, then call `create_birth_profile` with the chosen
   place's lat, lng and timezone. With an unknown time or only the part of the day, pass that as
   the time accuracy; offer the find-birth-time skill afterwards.

Change: `update_birth_profile` with only the fields that change (a new place needs its lat, lng
and timezone from `search_birth_place`). Confirm first.

Remove: only when the user asks. `delete_birth_profile` needs the user to type the profile's
name as `confirm_name`; it also deletes that person's readings. Confirm first.
