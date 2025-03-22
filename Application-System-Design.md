# Complete System Diagram

![Ritchie's Bus Schedule System Diagram](https://github.com/user-attachments/assets/0244f4d9-f95b-4d30-a4fc-851cc5b98938)

# Technical Details

## Dual system architecture(Vercel-cloudflare)

The application is broken down into two systems: Vercel(main system), Cloudflare(sub system). 

* Vercel handles the bulk of the work as it is responsible for the entire frontend layer and majority of API layer.
* Cloudflare handles the core functionality of the service info feature where the server scrapes the RIT transportation web site for data.

This was done to decouple the responsibility of the Vercel to only handling web app hosting and data management. The Cloudflare system is used to handle heavily coupled code to RIT transportation website and faster deployment for quick fixes in case the RIT website changes in unexpected ways. Currently, Cloudflare only handles service info feature, but it could be expanded to handle more data collection like real-time location data, non-RIT bus service data, and there are also ideas for potentially automating entire schedule collection for RIT bus schedules that are currently manually maintained. This usage of Cloudflare workers is highly beneficial and should always be prioritized if possible.

One major difference between the two is the pricing. While Vercel prices host services based on computation time, the Cloudflare prices its hosting service on request count this allows us to use Cloudflare for heavy computation work like data cleaning and parsing. Where Vercel is used for fast and short requests list web application requests.

## Server-less architecture

Both Vercel and Cloudflare uses what we call "Server-less architecture" popularized and functionally supported by AWS. The Server-less architecture relies on the core concept of containerization of application program such that any of the necessary system's container can be started up(some times called "cold start") and shutdown based on demand or user requests. This allows us to increase and decrease server runtime based on user demands and massively cut costs as well as completely automating server deployment with hands off approach(hints the name "server-less").

Downside of server-less: data persistence. Since any server can be shut down or spun backup, data stored in them can never be guaranteed to persist, and while some have challenged this by storing them in unique ways, it will almost never work and even if it does it can come with many limitations. However, data persistence is a crucial function of any application and can almost never be done without it, so we work around this by having separate specialized servers host data persistence. For example: Supabase, Redis Cache, KV workers. This is also why both systems, Vercel and Cloudflare, have their own data persistence systems for each functions.