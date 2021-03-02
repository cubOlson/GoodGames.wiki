&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# Day 1  - Objectives Punch List:

[Project Planning Reading](https://open.appacademy.io/learn/js-py---dec-2020-cohort-1-online/week-12-dec-2020-cohort-1-online/group-project-planning)
- Choose name / theme for project

[Github Repo Setup](https://open.appacademy.io/learn/js-py---dec-2020-cohort-1-online/week-12-dec-2020-cohort-1-online/setting-up-your-group-s-repository)
- Setup Github repo
- Set up group express progress scorecard
- Setup Github KanBan board

[Roles And Responsibilities Reading](https://open.appacademy.io/learn/js-py---dec-2020-cohort-1-online/week-12-dec-2020-cohort-1-online/roles-and-responsibilities)
- Review roles and responsibilities across team members

[Feature List Reading](https://open.appacademy.io/learn/js-py---dec-2020-cohort-1-online/week-12-dec-2020-cohort-1-online/feature-list)
- Build out & review feature list

[User Stories Reading](https://open.appacademy.io/learn/js-py---dec-2020-cohort-1-online/week-12-dec-2020-cohort-1-online/feature-list)
- Build out user stories
- Define user story acceptance criteria
- Breakdown life of a user story


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

----------------

# Required MVP Features:
- Games (Books)
- Game Categories (Bookshelves)
- Reviews
- Played Status (will play, playing now, played)
  - Bonus: Search across multiple models
  - Bonus: Tags


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

----------------

# Web Page Frameworks and Mockups

## Index.pug - Framework Template (1)
- Navbar Top (everywhere)
    -logo & header (branding / link to home)
    -login & join
    -search bar
- Footer
   - Company Contacts Link
   - CopyWrite info
   - Link to Github Repo
   - Link to help FAQ
- Use this template to extend to other pages

## Main Page (2) 
- Featured games banner -> links to product pages
- Most -> links to category rankings

![Main page screenshot](https://github.com/cubOlson/GoodGames/blob/main/resources/Main%20Page.png?raw=true)

## Review Rankings by Category Page (3)
  - Shows top 20 games for each category
  - Games rated by combo of (i) number of ratings and (ii) average rating score
  - Hovering over a games product display card shows a summary pop up with rankings and 
  - Each product has a dropdown below it with "Want to play" "Currently playing" and "Played" 
    - If user selects the "played option" they are prompted to rate and review the game

![Review Ranking Page screenshot](https://github.com/cubOlson/GoodGames/blob/main/resources/Review%20Rankings%20Page.png?raw=true)

## Single Product Page (4)
  - Displays photos or videos showcasing the product (game)
  - 1-2 paragraph description of the game
  - Shows game details like Publisher, release date, platforms
  - Displays total number of ratings and avg score
  - Displays user reviews and review box for comments
  - Provides link to purchase game
  - *includes LFG nav bar for discord links* << potential bonus

![Single Product Page screenshot](https://github.com/cubOlson/GoodGames/blob/main/resources/Product%20Page.png?raw=true)

## Users Products Page (5)
  - Shows a list of games/products the user has engaged with on the site (favorites, 'has played', etc)

![User Products Page screenshot](https://github.com/cubOlson/GoodGames/blob/main/resources/Users%20Products%20Page.png?raw=true)

## User Account Preferences Page (6)
  - Shows the games the user has saved, played or otherwise interacted with

![Users Preferences Page screenshot](https://github.com/cubOlson/GoodGames/blob/main/resources/User%20Account%20Preferences%20Page.png?raw=true)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


---------
# User Story Drafts (WIP)

## User story - New User
  - As a new user I would arrive visit the website to find a new action RPG
  - from the home page I see a list of best Action RPG games and click the link
  - the link brings me to a page with the top 20 Action RPG games filtered and ranked
  - I hover over the 2nd card and a summary pops up.
  - I licking on the card brings me to a product page populated with reviews and links to purchase

## User story - Logged-in user
  - A registered user would arrive at the home page after deciding to write a review for a game
  - Upon logging in the site takes them directly to their own games library
  - They select the game they want to leave a review for which brings them to the game's product page
  - The user scrolls down to the comment section and selects a rating out of 5 starts and writes into the provided text box if they're logged in, or prompts user to log in or register if not.