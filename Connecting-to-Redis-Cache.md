Redis(REmote DIctionary Server) is an open source, in-memory, NoSQL key/value store that is used primarily as an application cache or quick-response database. We use this to store repetitive query done on the database and allocating work for less common or difficult requests. We mainly use this for things like retrieving bus and stop descriptions, and scheduled time.

Recently Redis became a more close sourced software and resulted in several alternate forked products that offer identical features for higher support and generous free tiers. One of these solution is [Upstash](https://upstash.com/docs/redis/overall/getstarted). They have several other products that are very useful and are worth exploring, but for this doc we are only going to cover the setup and a few details on how we  use redis on the application.

Table of content
1. Setup
2. How to use Redis

# Setup

## Step 1
Create an account on [Upstash](https://console.upstash.com/).

## Step 2
Create Redis project on Upstash.
![image](https://github.com/user-attachments/assets/440099ee-5712-4e84-b4ca-2448c3771e71)

Database Name: Enter a name for your database.
Primary Region and Read Regions: Pick the closest region(N. Virginia for RIT)

## Step 3
Hook up the db to the project
![Upstash Dashboard REST API section](https://github.com/user-attachments/assets/b328d160-6a7e-410a-bd54-b3567c4718ae)

Once the project is created and setup, scroll down the project dashboard until you see "REST API".
Below the description, click on the button to copy the value for "UPSTASH_REDIS_REST_URL". You will come back for the other one, so keep this tab open.
Open the `.env` file and paste into the string for `UPSTASH_REDIS_REST_URL`.
Do the same for "UPSTASH_REDIS_REST_TOKEN".

## Finish
Start the project by running `pnpm dev`. When everything else is running the page should load on localhost:3000 with no errors.

# How to use Redis
As mentioned above, Redis is a low-latency dictionary hosted on another server. Similar to how a dictionary works Redis allows us to store data to a key of string. This is useful for storing quickly processing requests for data query, so we use this at the API layer. We embed this into the tRPC routers. An example of this can be found in the Bus router([src/server/api/routers/bus.ts](https://github.com/hiromon0125/ritchie-bus-schedule/blob/d419ba8c2a95c7b51ad2b29d45b9a614a3560e5f/src/server/api/routers/bus.ts)). For easier use of the cache, I've created a few helper method/obj that is accessible to every request method on tRPC Router that is stored on ctx.

Here is the list of them
1. cacheGet
2. cacheSetReturn
3. cache(redis client)

## Get and Set method
![image](https://github.com/user-attachments/assets/c5aa6560-b383-422d-9f34-9a3af70f7988)
Functions declared in the plain object passed into the createTRPCRouter is a function that is available to be requested to run and receive the result on the frontend via tRPC call. In the first function we have the `getAll` request method, this method is used for retrieving all buses. This can easily be cached as this data is not likely to change between request unless a manager changes the buses(we will get into invalidating cache below). In the function you may be able to see that we create the key to which we will assign the cache to. We then go on to run the ctx.cacheGet function this is a getter for caches. If the cache is not found it will return null in which we will process the request. Once the query to the db is made and result comes back we will return the result, but before that we will call another function to cache the result for future requests. We do this by calling the `ctx.cacheSetReturn` function. As the name suggests this function will set the cache and return the value. At the same time we also pass in the cacheKey and the duration of the cache.

## Invalidate
![image](https://github.com/user-attachments/assets/b1030c62-8ce0-4429-b1ff-185b19ba17a6)
Invalidation is needed whenever the data changes and this is usually when we change anything related to the data of the cache. This is the case for the `AddBus` method found further down the file. The invalidation is slightly annoying to do as we can't just reference all of the keys with the string, we need to actually retrieve all of the keys. This is probably done for protection and ability to check before deleting the caches, but for us we just delete anything that could be related. It is best to delete more data than less, if there is a possibility of the data being stored you should delete it. Its much harder to debug caching problems and that is usually something that occurs when we forget to delete some old cache. However, we also can't just delete all the data as that would be a waste of resources and make caching pointless. This is also why we have a nice formatting we use for keys. I'm not going to explain all of this naming scheme for keys, bus if you are interested I recommend reading this [article](https://medium.com/nerd-for-tech/unveiling-the-art-of-redis-key-naming-best-practices-6e20f3839e4a). With this naming convention we can use wildcard syntax to search for any related queries easily. To delete the cache we use the `cache.keys` and query for any keys matching the string with wildcards. We then use the returned keys to the `ctx.delete` function to drop the cache. We will probably make this into its own helper method to reduce the repetition. 