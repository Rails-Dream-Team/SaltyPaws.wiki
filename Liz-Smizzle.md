### Mon Aug 31
  - **Weekend**  
    [x] Worked on active admin features Saturday; required some pretty big changes to the database
    [ ] Customize active admin views for msg board resources
    [x] Sort msg board topics by latest post
    [ ] Display L&F board to public
    [x] Fill in model/controller tests
    - _Problems:_ 
      - lost a fair amount of time trying to fix things I broke on heroku when messing with the db
      - trying to do too many things at once, leaving me error-prone and feeling unproductive
  - **Today**
    - .
    - .
    - .
    - .

---

### Fri Aug 28
  - **Yesterday**  
    - Most of the day was spent pulling highly-used styles into mixins. we still have some stylesheets that are repetitive (particularly when it comes to forms), so if time allows, we should clean that up. 
    - Made some updates to general styles based on feedback from first practice demo.
    - Added a lot of tests for user authentication and soft delete
    - Did a little bit of prep to start adding React for the msg boards (json render of some board actions, plus tests)
  - **Today**
    - moar tests! (finish tests for user auth)
    - add and test json render for remaining msg board actions
    - look into Pundit with Jamie
    - if time allows, add ability for anonymous visitors to view lost & found

---

### Thurs Aug 27
  - **Yesterday**  
    - After hearing Roberto's feedback, we decided not to actually work on the styles of specific features until we've overhauled the design of the whole site and refactored the css. 
    - Required user authentication before all actions (except home index); updated tests to account for this change.
  - **Today**
    - I volunteered to start refactoring the css, so that's on deck I guess.
    - I need to add more tests related to user authentication

---

### Wed Aug 26
  - **Yesterday**  
    - Spent most of the day trying to style the msg boards and resolve bugs therein
  - **Today**
    - Practice demo with the team
    - Continue styling message boards
    - Decide if the boards should use React or not (probably going to steal Sean to talk that through)

---

### Tue Aug 25
  - **Yesterday**  
    - Basic, un-styled message boards were deployed.
    - debugged some react things with Sean & Jamie.
  - **Today**
    - Applying simple styling to the html msg board views
    - Taking the afternoon to start on a separate assignment

---

### Mon Aug 24
  - **Weekend**  
    - removed thredded from the project - this immediately resolved most errors I was seeing in local server and heroku logs. 
    - added some styles for the organization views and devise forms
    - laid groundwork (data-side) for basic message boards
  - **Today**
    - My goal is to, by the end of the day, have the ability to post a lost or found topic to the site through the UI
    - There have been issues retrieving JSON for a single user instance, so I will help Jamie/Sean investigate that.

---

### Fri Aug 21
  - **Yesterday**  
    - got redis running on heroku, which resolved some (but not all) of the forum issues
    - researched mailer addons to use in lieu of mandrill (as it's no longer free)
    - spent a stupid amount of the day banging my head on the keyboard, à la ![](http://i.imgur.com/u3lWw.gif)
    - _Problems:_ 
      - redis errors
      - celluloid/sidekiq errors
      - more forum errors
  - **Today**
    - implement active admin
    - fix build errors caused by active admin implementation (yay)
    - add front end features for organizations
    - add functionality to active admin feature?


---

### Thurs Aug 20
  - **Yesterday**  
    - Spent more hours looking into the errors surrounding the forum. Some progress made, particularly with the interference with our main app styles, but the forum is still not functional on heroku. 
    - Resolved a couple build issues
      - celluloid had just yanked a lot of versions of the gem, so bundling was failing
      - after ^ was resolved, the builds were no longer installing the node packages, so I specified this explicitly in .travis.yml
    - _Problems:_ 
      - We had some pretty big merge conflicts as a team, but everybody pitched in and we got them resolved.
      - This forum business took over my day, and not much good came of it.
  - **Today**
    - Still trucking along with the forum.
    - If no progress is made with ^ by midday, will take a break and start work on the mailers (registration first, then notification to colony owners)

---

### Wed Aug 19
  - **Yesterday**  
    - Spent most of the day investigating the Thredder engine as an option for our site's forum feature
    - We discussed using Forem, but that engine does not support rails 4.2. We also discussed using some external message board services, but none offered the level of integration we really wanted.
    - Spent hours trying to force Thredder into our app, and eventually got it working. (Though I ran into problems with this later, see points below.)
    - Worked on deployment preparation. specifically getting the app deployed to heroku and use travis for ci. 
    - _Problems:_ 
      - A lot of time was spent finding the cause of failures when precompiling. We now have successful builds and an app live on heroku, there are still problems related to the es6 files (used for the forum views). 
      - There were a lot of errors related to the default files generated for the forum, and I still haven't resolved several of them.
  - **Today**
    - Spend more time looking into the errors surrounding the forum es6 files. The 'fix' that allows us to successfully precompile causes a loss of a lot of the functionality provided by Thredder. No bueno. 
    - The team plan for the day is: (1) to be able to create colonies through the app and (2) allow user sign in and sign up through the app. I will work with Ryan a bit on the user sign in/registration. 
