# INSTALLATION
For details on the template we used and how to install as well as how to run the code on your computer, please see http://ics-software-engineering.github.io/meteor-application-template-react/

There are some known issues that we and others have experienced when using the above guide. The most common of which is that the CLI will sometimes freeze or simply stop showing progress. If that happens, just CRTL+C twice to exit meteor and run it again. This can happen more than once during install so quitting and restarting multiple times is not uncommon. We are currently not aware of what causes this.

# USING THE WEBSITE

Since we used a website format for our program the use is as easy as any other site online. When you first go to the page, which will be localhost:3000/ if you've followed the installation guide above, you will be met with our landing page. The landing page is pictured below:

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/Homepage.PNG)

On this page a user can register for the site or navigate other pages using the Navbar at the top. A user can go to the games page in the Navbar even if they have not logged in, more on that page later. Below is what appears to the user if they press the login button at the top right of the Navbar and select "Sign in" or "Sign up":

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/homepage-sign-in-button.PNG)

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/sign-in-page.PNG)

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/sign-up-page.PNG)

The user can use the sign up page to register an account on the site. In the images here I've logged into the basic admin account. The credientials for the two basic account types that are default generated are (email:admin@foo.com; pw:changeme) and (email:john@foo.com; pw:changeme). These accounts will allow you to see the sites from both the perspective of an admin and from a basic user. Creating an account through the sign up page will create a basic user that acts the same as the john@foo.com user. The screenshots pictured in this user guide will be from the perspective of a site admin but I will include some images of how a page looks if a user is not an admin. The first page we will visit on the Navbar is the games page. That is pictured below:

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/games-page.PNG)

This page is available to both logged in and un-logged in users. A user can click on any of the games present on this page to view that specific game's approved records. An example page is below:

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/minecraft-page.PNG)

The page allows a user to view all of the records on the site for that game. The example here is for Minecraft speedruns. These pages only show speedruns that have been approved by the moderation team, more on that when we get to that page. Moving on across the Navbar we have the page for submitting a run, that is pictured below:

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/submit-run-page.PNG)

This page has a form for a user to submit their run times. The user can select one of the supported games, submit their recorded time, and also submit a link to their video proving the run. Submitted runs will not automatically appear on a game's recorded run page. In order for a run to appear, a moderator needs to approve it. That can be done using the "Run Moderation" link in the Navbar. That page is shown below:

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/approve-deny-admin-page.PNG)

This page is only visible and accessible to admins. It shows all currently submitted non-approved runs. The moderators would in theory watch each run with the video link to verify it's authenticity. The admin can then decide to either approve or deny the run with the two available buttons. If a run is denied, the run is simply removed from the list and will not appear on the game leaderboards. If a run is approved, the run will now appear on the game leaderboards and the user's profile. The other less major functional aspect of the site was the Forums. Those can be accessed by clicking the "Forums" link on the Navbar which will lead to the page shown below:

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/forums-landing-page.PNG)

All of the available forum topics are shown with links to the pages containing the discussions. The number of posts on a specific discussion is shown on the right. When a discussion link is clicked it leads to a page like the one below:

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/general-forums-page-admin.PNG)
![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/general-forums-page-not-admin.PNG)

The two images depict the look of the forums page whether the user is an admin (top) or a general user (bottom). The only major difference is that an admin can "delete" a post which will just make the comment section of that post show "Post has been removed by an admin". Above the table containing the discussion is a link to the page to make a comment. That leads to a page for a user to pick a discussion and to leave their comment. The last major thing on the Navbar for admins is the "Account Management" page which allows an admin to delete a user from the site. That is shown below: 

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/account-moderation-admin.PNG)

This allows admins to remove users that they do not want on the site. The final thing of note is the profile and logout functionality accessible as shown in the images below:

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/sign-out-profile-navbar.PNG)

By pressing the user email or "username" on the top right in the Navbar there are options to go to the user profile or to logout of the site. Both pages are shown below:

![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/profile-page.PNG)
![](https://github.com/joelsikkink/Speedrun-Central/blob/main/wiki-images/signed-out-page.PNG)

A user can either see their profile that shows them their runs and other account details or simply log out of the site.

That is the basis and core functionality of the site.

We currently would not suggest hosting this site without some changes to the default user accounts. If the site was hosted online in its current form the very vulnerable passwords of the default accounts would be a clear and evident issue. This site is meant for educational purposes and should not be hosted online without our consent. Hosting the site locally to view is fine.

The release of the site is accessible from this link: https://github.com/joelsikkink/Speedrun-Central/releases/tag/1.0

COPYRIGHT NOTICE: https://github.com/joelsikkink/Speedrun-Central/blob/main/LICENSE
