# Welcome to the Ritchie's Bus Schedule wiki!

* [coming soon] Here is the documentation for the entire application from the backend to the frontend.
* Read the [how to contribute doc](https://github.com/hiromon0125/ritchie-bus-schedule/wiki/How-to-contribute-to-the-bus-app)
* Use our [discussions](https://github.com/hiromon0125/ritchie-bus-schedule/discussions) for any questions or features you wanted to talk about.


## Related Repositories

### RIT Schedule Scrapers
[rit-schedule-scraper](https://github.com/hiromon0125/rit-schedule-scraper) is meant to be run locally, for scraping RIT's bus schedules into a csv format. This is useful for quickly changing entire routes for a bus on the management tool on development as well as on production.

[rit-service-info-scraper](https://github.com/hiromon0125/rit-service-info-scraper) is a version of this that is specifically made to be hosted on the cloud (like cloudflare). It was made partly as a learning project to try out cloudflare services and partly to keep different aspects of this project separated.

## Setups
The entire setup guide can be found [here](https://github.com/hiromon0125/ritchie-bus-schedule/wiki/How-to-contribute-to-the-bus-app#1-getting-started).

Follow each guide below to setup your project on your machine:
* [Clerk auth](https://github.com/hiromon0125/ritchie-bus-schedule/wiki/Connecting-to-Clerk-Authentication-Service)
* [Supabase db](https://github.com/hiromon0125/ritchie-bus-schedule/wiki/Connecting-to-Supabase)
* [Redis cache](https://github.com/hiromon0125/ritchie-bus-schedule/wiki/Connecting-to-Redis-Cache)

### Can I skip this if I am just working on the very small section of the app?
No, this is not optional as pretty much every part of the app is needed for the entire application to work. While we have some CI setup to test the code, this is purely for checking formatting and type errors. This does not prevent us from deploying accidentally malformed page. This could be a different answer if we actually have an automated tests to check our code, but we do not, so visual and manual testing is needed for all features related to every section of this project.

### Why can't we add testing?
While we can add testing, it is not very practical as we only use them for methods that have many edge cases and intricate requirements about how it should process requests, but this is absolutely not the case for react components. While it could be complex, it usually has one result and most of the time, it just needs to run and produce a single result. This is just one of many reason why, but for a mainly frontend project like this it is not very practical. You can also find more reasons from [the original creator of this tech stack](https://youtu.be/pvBHyip4peo?si=5IBsSC04C-5xXQb_). However, we can't just write some code and push to production and see if it works, so I require every contributor of this project to at least set up the three services above as they are very crucial component of this project, and best of all, you actually can test how these services work in development. 