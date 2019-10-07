# Frontend Routes
## Component Hierarchy
  * Root
    * App
      * HeaderNav
      * SideNav
      * (main content)
      * SideLinks
      * Footer
## Routes
These routes, defined in `App`, will govern the components that render the main content.
  * `/`
    * `Splash` - if not logged in
    * `QuestionIndex` - if logged in
      * `QuestionIndexItem`
  * `/login`
    * `SessionForm`
  * `/signup`
    * `SessionForm`
  * `/users`
    * `UsersIndex`
      * `UsersIndexItem`
  * `/users/:user_id`
    * `UserShow`
  * `/questions`
    * `QuestionIndex`
      * `QuestionIndexItem`
  * `/questions/new`
    * `QuestionForm`
  * `/questions/:question_id/edit`
    * `QuestionForm`
  * `/questions/:question_id`
    * `QuestionShow`
      * `AnswerIndex`
        * `AnswerIndexItem`
        * `AnswerForm`
  * `/answers/:answer_id/edit`
    * `AnswerForm`
  * `/search?q=query`
    * `SearchBar`
      * `QuestionIndex`
        * `QuestionIndexItem`
