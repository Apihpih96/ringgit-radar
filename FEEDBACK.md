# CMC API feedback from Ringgit Radar (#BuildwithCMC)

Ringgit Radar shows live crypto prices in Malaysian Ringgit, with simple English and Bahasa Melayu notes for beginners. It refreshes automatically through GitHub Actions.

## Endpoints used

- `GET /v1/cryptocurrency/listings/latest` (`convert=MYR`)
- `GET /v1/global-metrics/quotes/latest` (`convert=MYR`)
- `GET /v3/fear-and-greed/latest`

## What worked well

- **`convert=MYR`.** Every price and the market total show in Ringgit without a separate exchange-rate API. This is what makes the app possible for Malaysian beginners.
- **Fear and Greed.** One number turns "is the market scared?" into something a beginner can read in a second.
- **`tags` in listings.** These let me find stablecoins and keep them out of the "biggest moves" list.

## Where it got in the way

- **No stablecoin flag.** I had to search a long `tags` list. A simple `is_stablecoin` true/false field would remove the guesswork.
- **`error_code` comes in two types.** Some endpoints return it as a string (`"1022"`) and others as a number (`1022`), so every success check has to handle both.
- **Keyless limits on cloud IPs.** The keyless API hit its anonymous limit very quickly from shared cloud servers, so I couldn't reliably prototype without a key.
- **No logo URL.** Listings don't include a logo link, so I had to build one from the static image pattern. A `logo` field would be safer.
- **Mixed versions.** Listings and global metrics are on v1 but Fear and Greed is on v3, so it takes extra reading to know which version to use for what.
- **English-only labels.** The Fear and Greed classification (for example "Extreme fear") only comes in English, so I translated it to Bahasa Melayu myself. Localized labels would help non-English apps.
- **Credit planning.** It was hard to work out in advance how many credits a 15-minute refresh of three endpoints uses in a month on the free tier. A per-call credit cost shown in each response would make this easy.

Thanks for the `convert` parameter in particular. It did most of the work.

Mohammad Afif Bin Mohd Saberi (GitHub: Apihpih96)
