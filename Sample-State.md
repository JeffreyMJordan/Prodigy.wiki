# Sample State 

```{ 
 entities: {

  artists: {
    name: "Artist's name",
    albums: ["Array containing the artist's album ids"],
    image_url: "self-explanatory",
    description: "Description of the artist's background"
  },

  albums: {
    name: "Album name",
    songs: ["Array containing the song_ids"],
    image_url: "self-explanatory",
    description: "Album description"
  },

  songs: {
    referents: ["Array of a song's associated referents"],
    artist_id: "self-explanatory",
    album_id: "self-explanatory",
    lyrics: "Text of the song's lyrics"
  },

  referents: {
    fragment: "This is the lyric snippet that the referent is attached to",
    start_idx: "Starting index in the corresponding lyrics",
    end_idx: "Ending index in the corresponding lyrics",
    annotator_id: "The user_id who created the referent",
    song_id: "ID of the song the referent is attached to",
    annotations: ["An array containing associated annotation objects"]
  },

  annotations: {
    referent_id: "The referent_id that the annotation is associated with",
    author_id: "ID of the author",
    text: "Body of the annotation",
    vote_total: "(upvotes - downvotes)" 
  },

  users: {
   user_id: {
    id: 14 
    username: "lil_pump"
    profile_img: 'url' 
   }
  }
 }

 errors: {}

 ui: {}

 session: {
  current_user: (user_id)
 }

}
```