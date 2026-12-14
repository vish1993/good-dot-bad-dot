---
title: Privacy policy
---

# Privacy policy

This policy covers Good Dot Bad Dot, an Android game published on Google Play by Happy King Games (the developer).

In short: the game has no ads and no accounts, and it never sends anything that identifies you. It sends a few anonymous gameplay statistics, which you can turn off.

## What stays on your phone

Your scores (with the exact numbers) and the nicknames typed for top-10 scores are stored only on your phone and are never sent. Your settings are stored there too; when you change one, the game sends only which switch changed and its new setting (the `settings_changed` event below). None of this is included in Android's cloud backup or copied when you move to a new phone.

Uninstalling the game, or clearing its storage in Android's settings, deletes your scores, nicknames and settings from your phone. Statistics already sent can't be deleted, because they can't be tied to you (see [Where it is kept](#where-it-is-kept-and-for-how-long)).

Everything the game does send is described in the next section: four anonymous events, the details Aptabase adds to them, and the connection's IP address, which Aptabase uses but doesn't store.

## Anonymous usage statistics

The game sends the four events below to [Aptabase](https://aptabase.com), an analytics service that processes them for the developer.

| Event | What it includes | When |
|---|---|---|
| `game_started` | The difficulty: `easy`, `medium` or `hard` | When the countdown ends and a round's clock starts (not when a paused round resumes) |
| `round_completed` | The difficulty, and a score range rather than the exact score: `<0`, `0-19`, `20-39`, `40-59`, `60-79`, `80-99` or `100+` | When a round's 30 seconds run out |
| `game_abandoned` | The difficulty, the whole seconds played, and the reason: `quit` (you quit the round) or `killed` (the game was closed while the round was paused, by you or by Android) | When you tap Quit round, or when the game next opens and finds a round that was closed while paused (by you or by Android) |
| `settings_changed` | Which switch (`sound`, `vibration` or `usage_stats`) and whether it is now `on` or `off`. `usage_stats` is only ever sent as `on`. | When you flip a switch in Settings. For usage stats, only turning them back on is sent; turning them off sends nothing. |

### What Aptabase adds

Aptabase adds these to each event on its own ([Aptabase's documentation](https://aptabase.com/docs)):

- the app version and build number;
- the operating system and its version;
- the device model;
- the language and region setting of the phone (locale);
- a timestamp;
- whether the app is a debug (test) build;
- the version of Aptabase's code in the app;
- a random session ID, replaced by a new one each time the game starts and after an hour without any event.

Aptabase also uses the connection's IP address for two things: to work out the country and region, and to make an anonymous code from the IP address, the phone's user agent and a random value that Aptabase changes every 24 hours. Because that random value changes daily, the code can't link your use of the game from one day to the next. Aptabase says it doesn't store the IP address.

### What is never sent

- No name, nickname or email.
- No account, advertising ID, device ID or any other identifier that follows you.
- No location beyond the country and region above.
- No exact scores.

## Where it is kept, and for how long

The statistics are kept in Aptabase's EU region, hosted in Germany, for up to 5 years.

The data can't be tied to a person, so the developer can't find or delete one player's data.

## Turning statistics off

Statistics are on by default. To turn them off:

1. In the game, open **Settings** (the gear on the home screen).
2. Turn off **Share anonymous usage stats**.

From then on, nothing is sent, not even the change itself.

## Google Play

Google Play gives the developer its own install numbers and crash reports. The game contains no Google analytics code. [Google's privacy policy](https://policies.google.com/privacy) applies to that data.

## Children

The game is meant for ages 13 and over.

## Changes and contact

Changes to this policy are posted on this page with a new date.

Questions: [contact@example.com](mailto:contact@example.com)

Last updated: 14 December 2026
