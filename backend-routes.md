# Backend Routes

## HTML
  * `GET /` `static_pages#root`

## API Endpoints
### `users`
  * `GET /api/users` - returns information for users index
  * `GET /api/users/:user_id` - returns information for a specific user's show page
  * `POST /api/users` - sign up
  * `PATCH /api/users/:user_id` - edit profile information

### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### `questions`
  * `GET /api/questions` - returns information for questions index
  * `GET /api/questions/:question_id` - returns information for a specific question's show page, including author, answers, and votes
  * `POST /api/questions` - create a question
  * `PATCH /api/questions/:question_id` - edit a question
  * `DELETE /api/questions/:question_id` - delete a question

### `answers`
  * `POST /api/answers` - create an answer
  * `PATCH /api/answers/:answer_id` - edit an answer
  * `DELETE /api/answers/:answer_id` - delete an answer

Note: `answers` does not include a `GET` route because answers will be rendered with their questions in `api/questions/show.json.jbuilder`.

### `comments`
  * `POST /api/comments` - create a comment
  * `PATCH /api/comments/:comment_id` - edit a comment
  * `DELETE /api/comments/:comment_id` - delete a comment

Note: `comments` does not include a `GET` route because comments will be rendered with their questions and answers in `api/questions/show.json.jbuilder`.

### `votes`
  * `POST /api/votes` - create a vote
  * `DELETE /api/votes/:vote_id` - delete a vote

Note: `votes` does not include a `GET` route because votes will be rendered with their questions and answers in `api/questions/show.json.jbuilder`.

### `views`
  * `POST /api/views` - create a view

### `tags`
  * `GET /api/tags` - returns information to autocomplete tag search
  * `POST /api/tags` - create a tag

### `taggings`
Note: `taggings` has no routes because they will be created from QuestionsController.