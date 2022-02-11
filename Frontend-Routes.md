## Organization for Frontend Components:
   * Root
      * App
         * `NavSidebar`
            * `NavLinks`
         * [ Main Component]


***
## If not logged in:
   * `/`
      * `SplashContent
   * `/login`
      * `LoginForm`
   * `/signup`
      * `SignupForm`

## If logged in: (ALL FRONT END ROUTES WILL LEAD TO HOME NAV WHICH HAS A NESTED SWITCH THAT CHANGES ONLY THE CENTER CONSOLE)
   * `dashboard` 
      * landing page when logged in
      * Shows your total balances
   * `all` 
      * Shows every expense
   * `groups/:id` 
      * Shows the group (members, expenses and option to add expense)
   * `friends/:id` 
      * Shows the friend and their balance with you (center console shows recent expenses together)



