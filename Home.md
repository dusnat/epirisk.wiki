A lot of teams are working on contact tracing apps to help slow down COVID19. The thing is, a contact tracing app would only be successful if it is adopted by a huge mass of population, which isn't very likely to happen given the amount of apps with the same idea. 

_However_, if all these apps agree to use the same server-side API to store data, the govt will still be able to access all that data in one place, making management easier. More importantly, because all these apps will communicate with the same datastore, they will be able to work _with_ each other instead of competing against each other.

With this in mind, I wrote epirisk - a fast API meant for efficient retrieval of information about who met whom, for how long and when. The service also supports storage of additional data like weather conditions around users, approximate location (should the user allow it), etc. This API can be instrumental for generating data sets for coronavirus and also for developing other applications like statistics portals, density analysis, etc.

So if you're working on a contact tracing app, I request you to consider integrating your app with epirisk instead of writing your own backend (https://github.com/dush-t/epirisk). This way, your app can work with other apps instead of 'competing' with them.

Thanks!


