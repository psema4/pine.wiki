## What is a Package?

The idea is to have a game described by it's associated package. This should be a simple JSON file containing some or all available fields to fully describe a game. The initial download of a game package will be directly from the [Marketplace](https://github.com/jeremyckahn/pine/wiki/Marketplace). After initial download the local process on each Pine will be able to hit the Marketplace API to get the most recent package for a game and then determine if there are available updates that need downloaded.

## Package Structure
disclaimer: I'm imagining this being stored using Mongo so id's I'm calling String's because they are hash's and anywhere that another schema will come into play I'm using the [Schema] notation that [mongoosejs](http://mongoosejs.com) uses.
<pre>
{
  name: String
  developer_id: String
  package_id: String
  published: Boolean
  published_date: Date
  last_updated_date: Date
  updates: [UpdateSchema]
  reviews: [ReviewSchema] //probably much further down the road
  meta: { //not sure that this really needs to be separated into meta
    average_rating: Number //probably won't come until reviews
    description: String
    marketplace_url: String 
    version: Float
    ratings:[RatingSchema]
  }
  media: {
    images: {
      thumbnail: String
      cover: String
      icon: String
      wallpaper: String
      gallery: Array
    }
    videos: {
      trailer: String
      other: Array
    }
  }
  achievements: [AchievementSchema]
  leaderboards: [LeaderboardSchema]
}
</pre>

## Rating
This may be a big enough topic to warrant another page, but I just want to outline it for now. The rating should contain a unique identifier (probably a letter or 2), a short description and some sort of identifiable image. I don't see any reason why a game can't have multiple ratings attached to it (for example gore & sex could be 2 ratings in our system, vs just getting an R or MA). This will allow us to do content filters easier for parental blocking if necessary. 