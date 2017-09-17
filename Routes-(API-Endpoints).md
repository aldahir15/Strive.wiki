* API Endpoints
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
        * PATCH - /api/:userId/workout/:workoutId - edits workout
        * DELETE /api/:userId/workout/:workoutId - Will delete certain workout
    * Routes
        * GET /api/:userId/routes - Will return all workouts that have not been deleted
        * SHOW - /api/:userId/routes/:routesID 
        * POST - /api/:userId/routes - adds a new workout
        * PATCH - /api/:userId/routes/:routesID  - edits workout
        * DELETE /api/:userId/routes/:routesID - Will delete certain workout
    * Events
        * GET /api/:userId/events - Will return all workouts that have not been deleted
        * SHOW -/api/:userId/events/eventID
        * POST -/api/:userId/events - adds a new workout
        * PATCH - /api/:userId/events/eventID  - edits workout
        * DELETE /api/:userId/events/eventID - Will delete certain workout
    * Friends
        * GET /api/:userId/events - Will return all workouts that have not been deleted
        * SHOW -/api/:userId/events/eventID
        * POST -/api/:userId/events - adds a new workout
        * PATCH - /api/:userId/events/eventID  - edits workout
        * DELETE /api/:userId/events/eventID - Will delete certain workout