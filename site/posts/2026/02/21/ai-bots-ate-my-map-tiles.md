title: (AI) Bots Ate My Map Tiles
slug: ai-bots-ate-my-map-tiles
date: 2026-02-21 16:18:37 UTC
type: text
tags: geotagged,ai,vaguely,rude,map,maps,woeid,woeplanet,scraper,bot,cloudflare
category: blog
geo_place: home
geo_lng: -0.333344
geo_lat: 51.427051
preview_image: /images/AccountLimitExceeded.png

Since February 2013 the [Vaguely Rude Places Map](https://www.vaguelyrudeplacesmap.com/) has been through a lot. It's gone viral, several times. It's lost one hosting provider (GB Net) and after a brief hiatus in 2019 found another one thanks to the kind generosity of Ed and Marc at [OpenCage](https://opencagedata.com/) (please consider them for your next geocoding project) which has hosted the site ever since.

In the same vein, [WOEplanet](https://www.woeplanet.org/) has been hosted on the same server since 2018. While it's never gone viral, it's gone through several periods of being rebuilt and redeployed.

But despite all these changes there's been one constant for both sites and that's [Stamen's Toner](https://maps.stamen.com/#toner/12/37.7706/-122.3782) map tiles. It's still one of the most beatiful and effective pieces of digital cartography I've even seen and even though Stamen stopped hosting Toner in 2023, [Stadia Maps](https://stadiamaps.com/) picked it up and with their generous free plan of 200,000 map tiles per month both my sites have continued to use Toner.

![Vaguely Rude Places Map](/images/VaguelyRudePlacesMap.png)

And then the bots came.

<!-- TEASER_END -->

On the 1st of the month traffic across all my sites _surged_. The Vaguely Rude Places Map alone went from a daily average of 8.3K hits to 335K hits in less than 24 hours. A look at the server log's user agent strings showed this wasn't another viral resurgence. I could see crawlers and agents from Meta, OpenAI, ByteDance, Amazon, Apple, Anthropic and Huawei repeatedly hitting the sites. Either requesting the same URLs _over and over again_, or trying to walk the identifiers which form part of the URLs, increasing the sequence number one by one.

And that generous 200K map tile allowance? Gone and still not to return until the end of the month when it resets.

With hindsight I'm surprised this didn't happen sooner but even though the sites remained up and responsive, any maps were all but useless.

![Stadia Maps Account Limit Exceeded](/images/AccountLimitExceeded.png)

For now two things have changed. Firstly I've swapped over to [Carto's](https://carto.com/basemaps) Positron map tiles. But I don't want to outstay my welcome and so all my sites are now behind CloudFlare with AI Crawl Control enabled and LLM related `robots.txt` files in place.

It's worked. Traffic has dropped by 75% and most but not all bots and crawlers are no longer reaching my servers. Search engine spiders are still allowed through but even then some (and I'm looking at you BingBot) still ignore `robots.txt`.

![Vaguely Rude Places Map with Positron tiles](/images/WOEPlanetPositron.png)

The sites are still up and serving map tiles but I'm mourning the death of my little section of the open internet ... and the map tiles look a little different than those you may have been used to.

![Vaguely Rude Places Map with Positron tiles](/images/CartoPositron.png)
