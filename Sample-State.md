```{
  entities: {
    users: {
      1: {
        id: 1,
        band_name: "ThunderTurtle",
        email: "randy@randy.com",
        band_description: "We rock in so many ways",
        band_location: "Boise, Idaho",
        band_website: "www.thunderturtle.com",
        albums = [5, 6, 7]
      }
    },
    albums: {
      7: {
        id: 7,
        title: "another turtle album",
        description: "we did it again",
        img_url: "http://album1.image.jpg",
        tracks = [6, 7, 10]
        artist_id: 23
      }
      3: {
        id: 3,
        title: "this is this",
        description: "so good",
        img_url: "http://album3.image.jpg",
        tracks = [5, 8, 19]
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
    id: 57
  }
}