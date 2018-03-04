```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "randy",
        email: "randy@randy.com",
        is_artist?: true,
        band_name: "ThunderTurtle",
        band_description: "We rock in so many ways",
        band_image_url: "www.turtleimages.jpg",
        band_location: "Boise, Idaho",
        band_website: "www.thunderturtle.com"
      },
      2: {
        id: 2,
        username: "dave",
        email: "dave@dave.com",
        is_artist? false
      },
    },
    albums: {
      7: {
        id: 7,
        title: "another turtle album",
        description: "we did it again",
        img_url: "http://album1.image.jpg",
        artist_id: 23
      }
      3: {
        id: 3,
        title: "this is this",
        description: "so good",
        img_url: "http://album3.image.jpg",
        artist_id: 11
      },
    },
    tracks: {
      5: {
        id: 5,
        title: "turtle time",
        length: "4:56",
        file: "http://tracks.turtle_time.mp3"
        album_id: 15
      }
      6: {
        id: 6,
        title: "hard-shelled and loving it",
        length: "5:13",
        file: "http://tracks.hard_shelled.mp3"
        album_id: 17
      },
    },
    tags: {
      1: { 
        id: 1,
        name: "hard rock"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    trackUpload: ["Track title cannot be blank"],
  },
  session: {
    id: 57,
    username: "randy"
  }
}```