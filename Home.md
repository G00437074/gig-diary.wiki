Welcome to the gig-diary wiki!

This guide explains how to use Gig Diary to keep track of the gigs you've been to and the ones you have tickets for.

<img width="1392" height="675" alt="Screenshot 2026-11-24 at 19 38 57" src="https://github.com/user-attachments/assets/8c8ecf76-fdfd-4bf5-8361-d3831e352f82" />

To get the app running on your computer first, follow the steps in the README on the main page of this repository.

## Moving around the app

At the top of every page there's a menu with three links:

- **My Gigs**: your list of gigs (this is the home page)
- **Add Gig**: the form for adding a new gig
- **Stats**: numbers and a chart about your gigs

Clicking **Gig Diary** in the top left also brings you back to My Gigs.

## Adding a gig

1. Click **Add Gig** in the menu.
2. Fill in the artist, venue, city and date. These four are required.
3. If you've already been to the gig, click the stars to give it a rating out of 5. Click the same star again if you want to remove the rating.
4. Click **Save gig**.

You'll be brought back to My Gigs and your new gig will be in the list.

<img width="648" height="588" alt="gig form" src="https://github.com/user-attachments/assets/58ce1871-ecc6-4273-8330-7a890caf1cab" />

## Viewing your gigs

My Gigs has two tabs:

- **Upcoming** shows gigs that haven't happened yet, with the soonest first. Each one has a countdown, like "12 days to go", "Tomorrow" or "Tonight!".
- **Past gigs** shows the gigs you've been to, with the most recent first, along with your star rating.

The number next to each tab tells you how many gigs are in it. You don't need to move gigs between the tabs yourself. Once a gig's date has passed, it moves to Past gigs automatically.

<img width="1117" height="621" alt="past gigs" src="https://github.com/user-attachments/assets/6ad36d03-a862-4444-8296-eafc1ee6069a" />


<img width="1017" height="592" alt="Screenshot 2026-11-24 at 19 45 45" src="https://github.com/user-attachments/assets/31ac92a7-b7ce-422f-8504-ea9a7a3c12a0" />


## Searching

Type in the search box on My Gigs to filter your gigs by artist, venue or city. The list updates as you type. Clear the box to see everything again.

## Editing a gig

1. Find the gig on My Gigs and click **Edit**.
2. Change whatever you need. A common one is adding a rating after you've been to an upcoming gig.
3. Click **Save changes**.

<img width="692" height="593" alt="Screenshot 2026-12-09 at 11 41 55" src="https://github.com/user-attachments/assets/7a649961-729b-4d1b-b916-9a3b7ce592dc" />


## Deleting a gig

1. Click **Delete** on the gig.
2. The buttons change to **Yes, delete** and **Cancel**. This is so you don't delete something by accident.
3. Click **Yes, delete** to remove it for good, or **Cancel** to keep it.

<img width="989" height="149" alt="delete" src="https://github.com/user-attachments/assets/b74944ed-4400-45f2-ac92-930cb1a5c88c" />

## On this day

If you went to a gig on today's date in an earlier year, a message appears at the top of My Gigs, for example "2 years ago you saw Fontaines D.C. at 3Arena." If there's no gig on today's date, nothing is shown.

## Stats

The Stats page works out these numbers from the gigs you've been to:

- How many gigs you've attended, and how many are coming up
- The artist you've seen the most
- Your favourite venue (the one you've been to most)
- Your average rating
- How many different cities you've been to for gigs
- A bar chart of how many gigs you went to each year

Upcoming gigs aren't counted in the stats until they've happened. If you haven't added any past gigs yet, the page will tell you the stats will appear once you do.

<img width="1055" height="557" alt="Screenshot 2026-11-24 at 19 49 26" src="https://github.com/user-attachments/assets/b61e016a-8231-4ab8-9f3f-911bb906e80a" />

## If something isn't working

- **"Could not reach the server"**: the server isn't running. Open a terminal in the `server` folder and run `npm run dev`.
- **The page won't load at all**: the front end isn't running. Open a terminal in the `client` folder and run `npm run dev`.
- **A gig won't save**: check that artist, venue, city and date are all filled in.