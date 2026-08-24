# CS-465
Architecture

The frontend site uses express with handlebars, the server renders html pages and navigating between pages reloads the site, the admin side on the other hand runs with angular, the site renders each component individually from one another, and the router swaps pages without needing to reload the site

MongoDB was used because the user data fit more naturally as we didn't need relational tables, and it's format being similar to that of a json matched the rest of the app, making the transition of data more seamless

Functionality

JavaScript is a programming language while JSON is a text based data format using javascript's object syntax, mongoDB stores json documents and then express returns the json from our API, and angular shows it as regular objects for the user interface.

Testing

I tested each endpoint using postman first before connecting angular, so i could make sure the backend functions worked properly before implementing the frontend interfaces, I also used the network tab to see if the token was sent correctly, and i also checked both logged in and out interfaces to make sure any logged in elements disappeared when logged out and vice versa.

Reflection

This course gave me a lot of experience working with the full MEAN stack. using it to build both a Server rendered site and a modern SPA, then integrating authentication, this process taught me how to use these tools but it also offered me a lot of insight on why these tools were chosen and when they should be chosen over others, which i think will be a critical skill to have when laying out the foundations for future application projects
