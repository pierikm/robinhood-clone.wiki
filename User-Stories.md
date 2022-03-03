# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * After submitting the form the website should log me in
      * So that I can access the site's whole functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can access the site's whole functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Dashboard + Portfolio

### Viewing dashboard + Portfolio

* As a logged in user I want to be able to view my dashboard + portfolio
  * When I'm on the '/' page
    * So that I can see the stocks I own, the value of my assets, the buying power I have, and the watchlists I own

### Update Dashboard + Portfolio

* As a logged in user I want to be able to add money to my buying power
  * Anywhere I can view the portfolio or dashboard
    * So that I can increase my buying power and buy more stonks

## Watchlist

### Create Watchlist

* As a logged in user, I want to be able to create a new watchlist.
  * When I'm on the `/new_watchlist` page:
    * I can name and submit a new watchlist.
      * So that I can organize and see the stocks I'm interested in.

### Viewing Watchlist

* As a logged in user, I want to be able to view all my watchlists.
  * When the dashboard is visible:
    * I can view all the watchlists I've created.
* As a logged in user, I want to be able to view a watchlist
  * When I click on a watchlist in the dashboard
    * I am taken to a page that lists all the stocks in the watchlist
      * So I can add, remove, buy, and sell stocks on the watchlist

### Updating Watchlist

* As a logged in user, I want to be able to edit a Watchlist's name by clicking an Edit button associated with the watchlist on the watchlist page.
  * When I'm on the `/watchlists/:id` page:
    * I can click "Edit" to change the name of the watchlist.
      * So that I can fix any errors I make creating my watchlist.

* As a logged in user i want to be able to add or remove stocks from a watchlist I own.
  * Anywhere a stock appears
    * So that I can organize stocks I'm interested in into watchlists

### Deleting Watchlist

* As a logged in user, I want to be able to delete my Watchlist by clicking a Delete button associated with the Watchlist on the watchlist page.
  * When I'm on the `/watchlist/:id` page:
    * I can click "Delete" to permanently delete a Watchlist I have posted.
      * So that my dashboard isn't cluttered with Watchlists I no longer need.

## Stocks

### Viewing Stocks

* As a logged in user I want to be able to view Stocks and their prices and associated company details.
  * When I'm on the '/stocks/:id' page or the dashboard
    * So that I can buy and sell the stock or add or remove the stock from a watchlist

## Asset/Stock Search

### Viewing Search

* As a logged in user I want to be able to search assets/stocks by symbol or company name
  * Anywhere the navbar is visible
    * So that I can easily find a stock I am looking to buy/sell or add/remove from watchlist

## Linked Accounts

### Create a Linked Account

* As a logged in user I want to be able to link a bank account to my profile to pull funds from
  * On my profile page
    * So that I can pull money from my bank account

### View Linked Account

* As a logged in user I want to be able to see the linked accounts and their nicknames I associated with them
  * On my profile page
    * So that I can see what linked accounts I have connected to my account

### Edit Linked Account

* As a logged in user I want to be able to edit the names of the linked accounts I have added to my account
  * When I'm on my profile page
    * In case I make a mistake in creation or just want to change the name

### Delete Linked Account

* As a logged in user I want to be able to delete a linked account from my account
  * When I'm on my profile page
    * So that I can clear out accounts I no longer use or don't want on my profile anymore




