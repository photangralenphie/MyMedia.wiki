# Tagging
All information about the movie/TV show/episode must be embedded in the file.
I recommend [Subler](https://github.com/SublerApp/Subler) for tagging.
All other programs have not been testet for compatibilty.

When tagging with Subler required tags should automatically be set when fetching the information from an online source.

## Required Tags
* Name
* Release date

## Supported Tags
### Movies
* Artwork (see Artwork)
* Name
* Genres
* Release date
* Short description
* Long description
* Cast
* Producers
* Executive producers
* Directors
* Co-Directors
* Screenwriters
* Composer
* Studio
* Content Rating
* Spoken Language
* Quality (eq: SD, HD, 4K)

### TV Show
When importing an the first episode, a TV Show will be created be reading the following tags from the Episode
* Name
* Year
* Genres
* Show description
* Artwork (see Artwork)

### Episode:
* Artwork (see Artwork)
* Season Number
* Episode Number
* Name
* Release date
* Short description
* Long description
* Cast
* Producers
* Executive producers
* Directors
* Co-Directors
* Screenwriters
* Composer
* Studio
* Content Rating
* Spoken Language

## Artwork
* Prefer landscape artwork over portrait version.
* TV show will use the first artwork of the first imported episode.
* Episodes with two embedded images will display the second as episode image.