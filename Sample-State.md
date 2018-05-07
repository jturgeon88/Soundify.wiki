# Sample State

        {
          entities: {
            songs: {
              1: {
                id: 1,
                title: "Rocket Man",
                artist_id: 1
              },
              2: {
                id: 2,
                title: "Everlong",
                artist_id: 3,
              },
              3: {
                id: 3,
                title: "Over The Rainbow",
                artist_id: 2
              }
            },
            artists: {
              1: {
                id: 1,
                name: "Elton John"
              },
              2: {
                id: 2,
                name: "Hawaiian Dude"
              },
              3: {
                id: 3,
                name: "Foo Fighters"
              }
            },
            playlists: {
              1: {
                id: 1,
                title: "groovefunkistan",
                author_id: 2
              },
              2: {
                id: 2,
                title: "funky monkey chilla gorilla",
                author_id: 1
              }
            },
            users: {
              1: {
                id: 1,
                username: "type_master_flash"
              },
              2: {
                id: 2,
                username: "devtron3000"
              }
            },
            genres: {
              1: {
                id: 1,
                title: "Blues"
              },
              2: {
                id: 2,
                title: "Rock"
              }
            }
          },
          ui: {
            loading: true/false
          },
          errors: {
            login: ["Incorrect username/password combonation"],
            playlistForm: ["Playlist title cannot be blank"]
          },
          session: { id: 57 }
        }