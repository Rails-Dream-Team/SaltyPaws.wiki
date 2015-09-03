## Wednesday, September 2

### Today
* We went a little crazy and tried our best to implement responsiveness for mobile. We already had things looking good down to about 500px, but we wanted to go smaller.
* Also spiffied up the Colony show page.

## Tuesday, September 1

### Yesterday
* Worked on styles for the colony index and edit form as well as the organization edit page
* Wrote lost and found message board guidelines

### Today
* Styled Organization Show page

## Saturday, August 29th

### Yesterday
* Added all pundit policy files, but left everything wide open
* Spiffied up Sean's already spiffy nav bar. It has now reached super spiffy status
* Acted as rubber ducky for Liz ;)
* Took time to learn about portfolios

### Today
* Pundit, if I never hear that word again...
 * Problem: basic one to many associations are easy peasy, but those through a join table, I can't figure out how to restrict a policy to the creator of a colony or organization
* Tweaked some more CSS. Gotta have the site on point for demo day!

## Friday, August 28th

### Yesterday
* Wasted all day on Pundit

### Today
* Liz is going to help me with Pundit so it will, no doubt, get done.
* Also gonna do some minor tweaking with the rest of the team's css as they don't enjoy it nearly as much as me.

## Thursday, August 27th

### Yesterday
* Demo
* Learned about Paranoia Gem and implemented it for Users

### Today
* Implementing Paranoia for other models
* Trying to implement Pundit, but I don't really know what I'm doing.

## Wednesday, August 26th

### Yesterday
* Tackled any lacking css to make things look uniform for demo

### Today
* Demo
* Job Talk
* Planning

###

## Tuesday, August 25th

### Yesterday
* Forgot to add my wiki until the end of the day, so see below for all I accomplished yesterday

### Today
* Spiffy up things and plan for tomorrow's first demo

## Monday, August 24th

### Yesterday
* Played with React, but didn't get anything ready to merge

### Today
* Decided to pull back on the React stuff to get what we have now up to par in hopes of having MVP ready to show off on Wednesday.
* Styled my previously completed mailer forms
* Fixed minor style issues across the site

## Saturday, August 22nd

### Yesterday
* Turns out I was not running my server stuff correctly, and ActionMailer was actually functioning properly
* Got SendGrid set up on Heroku, but wasn't sure it was working as my test email was never sent
* Decided to implement direct mailing of submitted volunteer forms without the help of a gem.
  * Got things set up with model, controller, mailer pretty easily.
  * Ran into a problem with displaying checkboxed info in the mailer and spend an obscene amount of time researching that.

### Today
* I have already been victorious! Checkbox issue solved AND SendGrid is working as I was able to send a volunteer questionnaire this morning.
* I will spend time setting up our other direct mail form (report a colony)


## Friday, August 21st

### Yesterday
* Did a small amount of research on Pundit
* Got basics of ActionMailer set up
  * Problem: Deliver Now works, but Deliver Later is not.
* Researched Mail services and settled on SendGrid. Signed up and am ready to add it into our program once the delivery glitch is worked out.

### Today
* Fix ActionMailer (may need Liz's help)
* Implement SendGrid
* Possibly get MailForm set up.


## Thursday, August 20th

### Yesterday
* Create models, controllers (show, edit, and update), and tests for Users
* Update User table with extra user profile attributes
* Ordered people around, like a boss.

### Today
* Research Pundit
* Add basic ActionMailer stuff to the app so Liz and I can work on mailers later today

## Wednesday, August 19th

### Yesterday
* Created models, controllers, and tests for:
  * Organizations
  * Organazation_users
  * Cats
* Kept Sean in line while he created models, controllers, and tests for:
  * Colonies
  * Colony_users

### Today
* Create models, controllers, and tests for Users
* Update User table with extra user profile attributes 