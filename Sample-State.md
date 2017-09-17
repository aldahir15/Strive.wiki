```{
  entities: {
    calendar: {
      40: {
        id: 40,
        author_id: 1,
        date: 1-15-2017,
        workouts: {

        },
        routes: {

        }
      }
    },
    workouts: {
      15: {
        id: 15,
        author_id: 1,
        title: "Morning workout",
        dscription: "sdfjsdf”,
        calendar_id: 40
        from_time: ’10:30am',
        to_time: ’11:30am'
      },
      29: {
        id: 29
        author_id: 1,
        title: "Evening workout",
        dscription: "oieuofklj”,
        Calendar_id: 40,
        from_time: ‘4:00pm',
        to_time: ‘4:30pm'
      }
    },
    routes: {
      1: {
        id: 1,
        author_id: 1,
        calendar_id: 40,
        title: "SF Marathon Run",
        route: {

        },
        description: "Only the best run here"
      }
    },

    friends: {
      23: {
        id: 23,
        username: "coolguy23",
        image_url: '#',
        level: 1
      },
      50: {
        id: 50,
        username: "IWorkoutALot",
        image_url: '#',
        level: 100
      }
    },

    events: {
      4: {
        id: 4,
        route_id: 1,
        author_id: 50,
        Calendar_id: 40,
        description: 'sdlfhkjsdhf'
      }
    }
  },

  ui: {
    loading: false
  },

  errors: {
    login: [],
    routeErrors: []
  },

  session: {
    currentUser: {
      id: 1,
      username: "aldahir",
      img_url: '#',
      level: 5
    }
  }
}```