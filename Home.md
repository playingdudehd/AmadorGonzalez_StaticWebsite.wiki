[Link to the website,](https://csweb01.csueastbay.edu/~kp7597/Project1/home.html) discussion of what CSS , JavaScript you created
# CSS:
Charset and Body Styling:
* Specifies character encoding.
* Sets font family, background color, and removes default margin and padding for the body.

Navbar Styling:
* Creates a fixed navigation bar at the top with a dark background.

Navbar Links Styling:
* Styles navigation links with a left float, centered text, and padding.
* Provides a hover effect with background color change.

Main Content Styling:
* Adds padding and margin to the main content area.

Container Styling:
* Styles a container element with a white background.

Header Styling:
* Styles the header with a specified height, background color, and a bottom border.

About Section Styling:
* Styles a text column in the "About" section with width, text alignment, line height, and color.

Gallery Styling:
* Creates a gallery section with a white background.

Thumbnail Styling:
* Styles thumbnail images with a specific width, alignment, background color, and border.

More Info and Introduction Styling:
* Styles an introduction section with a white background.
# Javascript

validateForm Function:

* Purpose:
** Collects login information including username, password, and email.
**  Allows for optional fields such as street, city, state, zip, email, and phone.
**  Validates the form data.

* Process:
** Uses event.preventDefault() to prevent the default form submission behavior.
** Retrieves values from the form fields.
** Checks if the required fields (username, password, and email) are filled.
** If filled, checks optional fields and displays an alert message with the form data.
** Redirects to "shop.html" after successful submission.

myFunction Function:

* Purpose:
**  Collects login information including username and password.
**  Validates the form data.

* Process:
** Uses event.preventDefault() to prevent the default form submission behavior.
** Retrieves values from the login form fields.
** Checks if both username and password are filled.
** Displays an alert message for successful login.
** Redirects to "shop.html" after successful login.

myCart Function:

* Purpose:
** Collects information about items added to the shopping cart.
** Calculates and displays the total based on quantity and price per item.

** Process:
** Uses event.preventDefault() to prevent the default form submission behavior.
** Retrieves values from the quantity and price fields.
** Calculates the total price by multiplying quantity and price per item.
** Displays an alert message with the total items added, price per item, and total price.