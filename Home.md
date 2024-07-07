Welcome to the spotipark wiki!

## Summary of the task

Create a basic application that integrates with the Spotify API to allow users to search for songs by title, display the search results in a grid or list format, provide pagination to load more results, and enable users to create custom ‘Top 20’ recommended playlists.

Choose a language you prefer and what you're comfortable with, keeping a focus on simple, idiomatic code. We recommend that you spend no more than 2-3 hours on this task.

## Basic initial plan
* Utilise the [Spotify Web API Typescript SDK](https://github.com/spotify/spotify-web-api-ts-sdk) to take the heavy lifting out of the authentication piece
* Build a search component that will allow the user to type in a search string 
* Build in some API code that will use the SDK auth to retrieve results from the API and return them when using the search component (above)
* Scaffold a simple search results component that will display the first 20 results
* Build a single result component for a single search result that should allow adding this track to a playlist
* Build a component to handle the actual adding of this result
* Build a component to show the results of a search with pagination - 20 results per page initially
* build a component that will allow loading of 20 more results.

...WIP.