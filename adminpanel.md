# Admin panel

The admin panel is made in Express JS

## Structure

## Routes

### User routes

Down here you see the different routes that are used by the client app:

| Name | Type | Route | Description|
| ------ | ------ | ------ | ------ |
| Login | POST | /api/login | Logs the user in |
| Register | POST | /api/register | Submits the users info to register |
| Logout | POST | /api/logout | Logs a user out |
| Mail checking | POST | /api/email_check | Route to check if a email is already in use |
| Random name | GET | /api/random_name | Gets a randomly generated nickname |
| Game status | GET | /api/game_status | Returns if a game is currently active |
| Leaderboard | GET | /api/leaderboard | Returns leaderboard data |
| Points | GET | /api/points | Gets a users points |

### Game routes

### Admin routes