* Users 
    * GET /api/users - returns all uses (BUT WILL USE TO FIND ONLY FRIENDS)
    * POST /api/users - SIGN UP
* Calendar
    * GET /api/:userId/calendar - since signing up records a day object every day that can hold workouts and routes
    * POST /api/:userId/calendar - Will create a day object that will contain workout or routes
* Workouts
    * GET /api/:userId/workouts - Will return all workouts that have not been deleted
    * SHOW - /api/:userId/workout/:workoutId 
    * POST - api/:userId/workout - adds a new workout
    * PATCH - /api/workout/:workoutId - edits workout
    * DELETE /api/workout/:workoutId - Will delete certain workout
* Routes
    * GET /api/routes - Will return all routes
    * SHOW - /api/:userId/routes/ - Will show routes by a user
    * POST - /api/:userId/routes - adds a new route
    * PATCH - /api/routes/:routesID  - edits route
    * DELETE /api/routes/:routesID - Will delete certain route
* Events
    * GET /api/events - Will return all events
    * POST - /api/:userId/events - adds a new event
    * DELETE /api/events/:eventID - Will delete certain event
* Friends