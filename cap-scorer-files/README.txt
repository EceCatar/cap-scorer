CaP scorer (25-item version)

Web app for scoring CaP questionnaire data. Runs in the browser, can be
installed on phone or laptop (Share > Add to Home Screen on iPhone,
Install app in Chrome/Edge).

Live: https://ececatar.github.io/cap-scorer/

Model: logit(rating) ~ 1 + source + (1 | participant) + (1 | item) + (1 | design),
REML, same as the R scoring script. Results match lme4::lmer.

When updating: change the cache name in sw.js (cap-scorer-v6 -> v7),
otherwise installed versions keep the old files.
