---
name: daily-rasi-palan
description: Use when the user asks for today's rasi palan, rashifal or horoscope for a Moon sign (rasi), e.g. "Kadagam rasi palan", "கடக ராசி பலன்", "aaj ka rashifal Kark", "today's horoscope for Cancer". General for everyone with that sign; no profile and no credits.
---

# Daily rasi palan

A daily rasi palan is general for everyone born with that Moon sign. It is not a personal reading.

1. Find the sign in the request, or one the user gave earlier in the conversation. Any spelling
   works: Kadagam, கடகம், Karka, Kark, Cancer, कर्क, కర్కాటకం, കർക്കടകം, or 1-12.
2. Call `get_daily_rasi_palan` with `rashi` and, if the user wrote or asked in one,
   `language` (ta, en, hi, te, ml, fr). Do not list or select birth profiles first.
3. Show the tone and every line as returned, plus Chandrashtamam or the Sade Sati period when
   they are present. For Malayalam or French the tool returns English: translate it faithfully,
   starting with "Translated from Kaala Lagna's English reading".
4. No sign named and none known: ask "Which rasi?". Do not ask whose horoscope.

For a question about one person's own chart or life, use the ask-astrologer skill instead.
