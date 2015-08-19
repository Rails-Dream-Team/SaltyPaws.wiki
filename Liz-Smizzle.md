### Wed Aug 19
  - **Yesterday**  
    - I spent most of the day investigating the Thredder engine as an option for our site's forum feature. We discussed using Forem, as it seemed to be the best (free) option available, but that engine does not support rails 4.2. We also discussed using some external message board services, but none offered the level of integration we really wanted. Despite the 6 hours spent trying to force Thredder into our app, I am confident this engine was a better choice over the external services we discussed.
    - The rest of my work yesterday was mostly related to deployment preparation. The goal was to have our current app, while still small and bare of most features, deployed to heroku and using travis for ci. A lot of time was spent finding the cause of failures when precompiling. While we now have successful builds and an app live on heroku, there are still problems related to the es6 files (used for the forum views). 
    - Some of the technical issues I ran into yesterday were: resolving routing errors related to the default view configuration generated for the forum, 
  - **Today**
    - I would really like to resolve the errors surrounding the forum es6 files. The 'fix' that allows us to successfully precompile causes a loss of a lot of the functionality provided by Thredder. No bueno. 
    - The team plan for the day is: (1) to be able to create colonies through the app and (2) allow user sign in and sign up through the app. I will work with Ryan a bit on the user sign in/registration. 

