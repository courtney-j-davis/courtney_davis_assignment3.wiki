# Temporarily storing and displaying a user’s information from transactions while logged in:

* Users should be able to select multiple products and quantities on any product page

* The selections must be stored in a “cart” where users can later view, add, or delete items from this cart and ultimately “check out” and create an invoice

* Keep in mind that the cart does not necessarily need exist on its own page
* * * For example, you may have a “conceptual cart” whose information is used to fill out the user-selected quantities on each product page as the pages are visited.

* Product pages will not longer automatically go to login after selecting items
* * * Therefore you will need to have some way to enable to user to stop shopping and “check out” the items in their cart

# Having multiple pages:

## There should be at least three **(3) separate pages of product options with at least six (6) items on each page in your main application for your user to choose from

acoustic_guitar.html
> 6 products with images
 
ukulele.html
> 6 products with images

electric_guitar.html
> 6 products with images

add products to products.json with item numbers.


# Site navigation:

## Must be able to navigate **easily back and forth between product pages using navigation **bar

## Must have a home page
I'd like to edit the homepage I have now. MInes is super ugly. 

## Must be able to login/register at any point while on the site
this is done on A2 from the products_display page. Referenced W3 schools for that one. 

# State: Personalize the pages

## The user’s identity, login status, and number of items in shopping cart, needs to be maintained even when the user is not currently at the site

### Each page (other than login and registration) should display the relevant personal information about the user - user name or name, login status, number of items in cart

### The invoice and email must make use of the user’s personal information (name, address, etc.). You may wish to add additional information to the registration or ask the user for this at checkout.
After using the application or making a purchase, the last page should say “Thank you, <user’s name> for your " and other relevant user info (e.g. shipping address for invoice).


> > This is done by using session cookies. 

//Define the user session in app.post (/login) using a defined variable like userSession
const userSession = request.session;

//Ask if the user is logged in already
if(!user session.lastlogin) {
userSession.lastlogin = "Welcome!"
console.log(first visit);
}else{
userSession.lastlogin = new Date().toLocaleString
}


### After logging in from the login page, save the user’s ID (e.g. user name) in the session array and/or cookie. NOT in a query string.

### If the user logged in previously without logging out, you will not make them log in again (unless they were away for an extended period of time) and their shopping cart will contain the items they had selected on the previous visit.


### This information needs to be displayed on every page

# Other Requirements:

## Fix any shortcomings in assignment #2 (all the things that should have worked in #2 must now work in #3

## The site must be navigable to any page at any time
* * * For example, the user should be able to go to product page 1 when they are on product page 3

* * * You will likely want to enable this by adding a navigation bar. Think about what you are used to seeing on a web application

* * * You will need to provide a reasonable index page that “starts” the user into your site

* * * The user should not be forced to start here, but if they don’t know where to go, it starts here and enables them to go to where they might want to be
* * * Use index.html as your home page

Unlike Assignment 2, you must allow your user to login or register any time before showing an invoice, not just after or before selecting products

Your application should be designed in a way that it is easy to add, change, remove products and product pages

Well-designed user interface. You are expected to improve the design of your application significantly
High usability, easy to learn. For usability you may use different form elements such as select boxes for quantity selections instead of textboxes

## You must still validate any data submitted by the user even if the interface “guards” against the user inputting something invalid

Realistic e-commerce site (should seem real)





# You must implement some way to enable the user to logout without checking out. After checking out the user is always logged out and their shopping cart is emptied or destroyed.
Security

## A customer should not be able to checkout without first logging in. If a user registers, automatically log them in.

## A user should automatically be logged out after some reasonable period of inactivity (no less than 5 mins and no more than 30 mins). This is to avoid enabling someone to access a users account if they left their machine/phone for an extended period of time or if they are using a shared/public machine.

## Use sessions or cookies this time to keep the customer from doing a checkout without being logged in. It should not matter if the customer came from the login or registration page or any other page. The user should be able to login or register at any time before checking out. If they try to checkout without being logged in, redirect them to login.

# All passwords should be stored encrypted.

# Sending email using Javascript
> You will likely want to use the nodemailer module (https://nodemailer.com/about/). You are welcome to find and use other mail functions or examples from the net. Whatever works!

> When mailing from Javascript you must specify a valid SMTP server. For computers on the UH network (like [itm-vm.shidler.hawaii.edu](http://itm-vm.shidler.hawaii.edu/)) you can always use mail.hawaii.edu but when your server is not running on the UH network this SMTP server will likely be blocked and your email will fail to send. It is possible to use Gmail’s SMTP server ([smtp.gmail.com](http://smtp.gmail.com/)) but it would need to use your gmail (or UH) username and password to authorize and access.
You may also need to set the “From:” mail header. If you get a warning saying that mail could not be sent due to missing “From” header, then add it to your mail command.

> > Hint: to send your receipt via email, use the same receipt that you print now. Create the receipt as a string rather than printing directly to the screen and then print this string then you can also use it as the message parameter for mail().

> > Make sure you test sending email on both your local machine and the itm-vm server!
Shopping cart use-cases:

# Your shopping cart must be able to do the following:

1. View the cart’s contents and total cost (list of items bought, tax, and other charges)
2. Add items to a shopping cart
3. Remove items from the cart
4. Check out and purchase

> > There is no requirement in how the above are done. Just that it is possible. You do not need a separate cart editor page. For example, you may allow the user to edit the invoice page. Note that many of the cart functions will already be handled in the product pages.

# Check-out use-case scenario:

1. Display the contents of the cart along with the tax and total cost breakdown in an invoice page and ask the customer if they accept_before completing a transaction._

2. If the customer accepts the terms, send them to a confirmation page (with all the user’s information and the invoice) and automatically send the customer the confirmation in an email using the mail function.
Finally, destroy all variables in the session so that when the user returns, the cart is empty.




