```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "jerbear",
                email: 'jer@bear.com'
            },
            2: {
                id: 2,
                username: "mohmoh",
                email: "moh@handsome.com"
            }
        },
        songs: {
            1: {
                id: 1,
                name: "DECIMATE",
                album_id: 1
            },
            2: {
                id: 2,
                name: "CUPID",
                album_id: 2
            }
        },
        playlists: {
            1: {
                id: 1,
                title: "HEADBANG",
                creator_id: 1
            },
            2: {
                id: 2,
                title: "UWU",
                creator_id: 2
            }
        },
        playlist_songs: {
            1: {
                id: 1,
                playlist_id: 1,
                song_id: 1
            },
            2: {
                id: 2,
                playlist_id: 1,
                song_id: 2
            }
        },
        albums: {
            1: {
                id: 1,
                title: "ONYX",
                artist_id: 1,
                songs: [1]
            },
            2: {
                id: 2,
                title: "The Beginning: Cupid",
                artist_id: 2,
                songs: [1]
            }
        },
        artists: {
            1: {
                id: 1,
                name: "Excision",
                albums: [1]
            },
            2: {
                id: 2,
                name: "FIFTY-FIFTY",
                ablums: [1]
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect login credentials"],
        searchBar: ["The entity you are looking for cannot be found"]
    },
    session: { currentUserId: 10 }
}
```