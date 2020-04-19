## Functionality and MVP
**User**
- User Auth: Signup/Login/Logout
  - Email/Password/Location/Budget
+ `Users` can input a `Monthly Budget` for the month and track each `Boba Item` purchase they make
> - Has a `Monthly Budget`
> - Has a `Dashboard`

**Monthly Budget**
- Budget: Monthly budget set by user on signup. 
- Allows calculation of how many `Boba Item`s the `User` can purchase for the month.
> Belongs to `User`

**Boba Item**
- Boba Item will be listed by sellers. 
- Each item includes information about the location/price/rating.
> Has a `Rating`

**Dashboard**
- Widgets: Includes small widgets that form a customized dashboard UI for the `User`.
  1. Nearby Boba locator (By distance/By rating/By availability)
  2. Suggestions based on weather 
  3. Shareable favorites list
> Belongs to a `User`

**Rating**
- Simple 1~5 star rating
> Belongs to `Boba Item`

**Production README**

--------------------------------------------

### Bonus Features
