# Carpooling

A PHP and MySQL carpooling prototype with forms for registering an account, signing in, and offering a ride. The interface uses Bootstrap 5 and JavaScript.

## Screenshots

| Log in | Sign up |
| --- | --- |
| [![Login form with email and password fields](screenshots/login.jpg)](screenshots/login.jpg) | [![Registration form with contact and identification fields](screenshots/signup.jpg)](screenshots/signup.jpg) |

Select a screenshot to view it at full size.

## Preview locally

With PHP installed, run this command from the repository root.

```sh
php -S 127.0.0.1:8000
```

Open [Log in](http://127.0.0.1:8000/login.php) or [Sign up](http://127.0.0.1:8000/signup.php). Both forms can be viewed without a database. The page styles and icons use external services.

## Project status

- Login and registration submissions require MySQL, the MySQLi extension, and a `car-owner` table. The repository does not include a database setup script.
- The ride form requires a database connection. The location selectors in `getdata.js` use placeholder credentials.
- The Home link points to `home.php`, which is missing.

Use sample data only. This prototype is intended for local exploration.
