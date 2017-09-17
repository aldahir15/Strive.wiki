* Functional Component Hierarchy
    * Root
        * App
            * NavBar
            * MainPage
            * Footer
* NavBar
    * Components
* Calendar
    * CalendarContainer + Calendar
        * Route: /#/home (for current day view) & /#/train (for full month view)
        * State: 
* Workouts
    * WorkoutContainer + Workout
        * Route : /#/:dateId/workouts/:workoutId
        * State: 
* Routes
    * RoutesContainer + Routes
        * Route: /#/explore/ & /#/:dateId/routes/:routeId 
* Events
    * EventsContainer + Events
        * Route: /#/explore &  /#/explore/:eventId (for specific events)
* Session
    * SessionFormContainer + SessionForm
        * Route: /#/login & /#/signup
        * State: errors.login
* Route Search
    * RouteSearchContainer + RouteSearch
        * Route: /#/explore
* BONUS: UserSearch
* BONUS: Friends/FriendsSearch