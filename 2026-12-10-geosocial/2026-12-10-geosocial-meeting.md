# Geosocial Task Force, 2026-12-10

## Present

- Jeremiah Lee <acct:Jeremiah@alpaca.gold> (he/they)
- [Ted Thibodeau Jr](https://www.linkedin.com/in/TallTed/) (he/him) (OpenLinkSw.com) // GitHub:[@TallTed](https://github.com/TallTed) // Mastodon:[@TallTed](https://mastodon.social/@TallTed)
- Mike Waggoner @herebox@social.coop

## Agenda

1. [#34: Connecting a social network page to a location](https://github.com/swicg/geosocial/issues/34)

2. [#35: Connecting a social network page to a location](https://github.com/swicg/geosocial/issues/35)

3. Mike: ATproto spaces and location lexicon - https://lexicon.garden/browse?prefix=community.lexicon.location

4. Ted: Virtuoso GeoSPARQL Demo Server - https://community.openlinksw.com/t/virtuoso-geosparql-demo-server/223

5. Ted: https://dbpedia.org/resource/Paris

## Notes

- Previously - 2026-11-12 - https://hedgedoc.socialweb.coop/Q_viLC4qQu-40VzOPfSYFw
    - Canonical source for meeting note archives: https://github.com/swicg/meetings

- [#35: Connecting a social network page to a location](https://github.com/swicg/geosocial/issues/35)
    - An entire HTML doc could be linked to a location
    - Ted: Also https://dbpedia.org/resource/Paris
    - Mike: Added comment: https://github.com/swicg/geosocial/issues/35#issuecomment-7595448107
    - Jeremiah: Mastodon fediverse:author https://blog.joinmastodon.org/2024/10/mastodon-4.3/ 
        - https://github.com/mastodon/mastodon/discussions/32328
        - <meta name="fediverse:creator" content="@user@example.com" />
            - Anyone know the origin of this? or official spec location? Probably inspired by [OpenGraph Protocol](https://ogp.me/).
        - `<meta name="author" content="someone">`
        - But we don't need to continue this pattern given there are other approaches more common. 
    - Jeremiah: Google Shopping structured data approach: https://developers.google.com/search/docs/appearance/structured-data/product-snippet#product-reviews
    - Mike: Maybe a "yes and", link or embed the data, option described in #35.
        - https://developers.google.com/search/docs/appearance/structured-data/sd-policies
    - Mike: What about multiple ``<link>`s?
        - Jeremiah: Permitted, Web Monetization does this for content when it scrolls into viewport
 
- Mike: [ATproto spaces and location lexicon](https://lexicon.garden/browse?prefix=community.lexicon.location)
    - Launched in beta on PDSes. Now possible to have private date for themselves and with specific other users
    - Jeremiah: They previewed this at DWeb Camp in July
    - Mike: Mike is experimenting with sharing more sensitive location data with people. The Garden link is the format the ATproto community is structuring. Has already seen an exploration with sharing route sharing (like walks).
    - h3 and lat/long

- Mike: Is schema.org still updated?
    - Jeremiah: Yes, last update in September.
    - Mike: the location stuff seems lacking
    - Mike: Wants to see if there is any compatibility work being done with ATproto to be compatible with any JSON-LD location schemas already in use

- Ted: Virtuoso GeoSPARQL Demo Server - https://community.openlinksw.com/t/virtuoso-geosparql-demo-server/223
    - Jeremiah: Interesting prior for querying RDF/JSON-LD location data

- Ted: https://dbpedia.org/resource/Paris
    - Open Link provides the Virtuoso server as a demo
    - RDF version of Wikipedia page for Paris
    - Site having some down time during meeting
    - Would be interesting to see the schema used

- Jeremiah: Shall we continue this group? The calendar event has ended.
    - Mike: Agreed to continue. Cadence and time work.

- Events
    - Mike: Went to Commotion Conference, public transit geosocial GTFS transit feed specifications
        - Interesting discussion on self-driving car companies, possibly public busses feeding datasets back to cities. Data format under discussion.
    - FOSDEM coming up in January. Social Web room back for a half-day


## Action items

- Jeremiah: Will contact SWICG chairs to get the event series continued

