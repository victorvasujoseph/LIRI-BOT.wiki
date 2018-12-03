Welcome to the LIRI-BOT wiki!

# node liri.js concert-this <artist/band name here>

This will search the Bands in Town Artist Events API ("https://rest.bandsintown.com/artists/" + artist + "/events?app_id=codingbootcamp") for an artist and render the following information about each event to the terminal:


Name of the venue
Venue location
Date of the Event (use moment to format this as "MM/DD/YYYY")

# node liri.js spotify-this-song '<song name here>'

This will show the following information about the song in your terminal/bash window

Artist(s)
The song's name
A preview link of the song from Spotify
The album that the song is from

# node liri.js movie-this '<movie name here>'

This will output the following information to your terminal/bash window:

   * Title of the movie.
   * Year the movie came out.
   * IMDB Rating of the movie.
   * Rotten Tomatoes Rating of the movie.
   * Country where the movie was produced.
   * Language of the movie.
   * Plot of the movie.
   * Actors in the movie.

# node liri.js do-what-it-says

Using the fs Node package, LIRI will take the text inside of random.txt and then use it to call one of LIRI's commands.

It would run spotify-this-song for "I Want it That Way," as follows the text in random.txt.
Edit the text in random.txt to test out the feature for movie-this and concert-this.

Sample Screen Shots:

![](https://github.com/victorvasujoseph/LIRI-BOT/blob/master/images/Screen%20Shot%202018-12-02%20at%203.21.01%20PM.png)

![](https://github.com/victorvasujoseph/LIRI-BOT/blob/master/images/Screen%20Shot%202018-12-02%20at%203.21.09%20PM.png)

![](https://github.com/victorvasujoseph/LIRI-BOT/blob/master/images/Screen%20Shot%202018-12-02%20at%203.22.10%20PM.png)

![](https://github.com/victorvasujoseph/LIRI-BOT/blob/master/images/Screen%20Shot%202018-12-02%20at%203.21.23%20PM.png)

![](https://github.com/victorvasujoseph/LIRI-BOT/blob/master/images/Screen%20Shot%202018-12-02%20at%203.22.10%20PM.png)