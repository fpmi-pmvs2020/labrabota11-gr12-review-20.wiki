Use Case Log in

Main flow

Preconditions:
This use case is started when the process is started.

1. The application requests a name and a password.
2. User enters his login and password.
3. The application confirms the login and password and displays the main menu.

Alternative flows

3A. Incorrect login or password.

1. The login and password is incorrect.
2. The application provides an opportunity to try again or go back.
3. The user indicates his choice.
4. According to the user’s choice, the execution goes to the beginning of the main thread or the use case ends.

Post-conditions:
If executed successfully, the application provides access to the main menu.