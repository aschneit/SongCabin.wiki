```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "randy"
      },
      2: {
        id: 2,
        username: "dave"
      },
    },
    artists: {
      11: {
        id: 11,
        band_name: "death turtle",
        description: "This is the band death turtle",
        img_url: "http://band1.image.jpg"
      }
      23: {
        id: 23,
        band_name: "rock turtle",
        description: "Rocking like a turtle rocks",
        img_url: "http://band2.image.jpg"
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