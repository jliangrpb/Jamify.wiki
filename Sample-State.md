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
                title: "DECIMATE",
                album_id: 1
            },
            2: {
                id: 2,
                title: "CUPID",
                album_id: 2
            }
        },
        playlists: {
            1: {
                id: 1,
                title: "STUCK",
                creator_id: 1
            },
            2: {
                id: 2,
                title: "YELLOW",
                creator_id: 2
            }
        },
        playlist_tracks: {
            1: {
                id: 1,
                playlist_id: 1,
                track_id: 1
            },
            2: {
                id: 2,
                playlist_id: 1,
                track_id: 2
            }
            3: {
                id: 3,
                playlist_id: 2,
                track_id: 1
            }
        },
        albums: {
            1: {
                id: 1,
                title: "GABRIEL",
                artist_id: 1,
                year: 2022,
                songs: [1]
            },
            2: {
                id: 2,
                title: "bleeding in sunset blvd.",
                artist_id: 2,
                year: 2021,
                songs: [1]
            }
        },
        artists: {
            1: {
                id: 1,
                name: "keshi",
                albums: [1]
            },
            2: {
                id: 2,
                name: "John OFA Rhee",
                ablums: [2]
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