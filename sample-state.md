```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "first question title",
        body: "first question body",
        author_id: 1
      },
      2: {
        id: 2,
        title: "second question title",
        body: "second question body",
        author_id: 2
      },
    },
    answers: {
      1: {
        id: 1,
        title: "first answer title",
        body: "first answer body",
        question_id: 1,
        author_id: 2,
        votes: 7
      },
      2: {
        id: 2,
        title: "second answer title",
        body: "second answer body",
        question_id: 2,
        author_id: 1,
        votes: -3
      },
    },
    users: {
      1: {
        id: 1,
        username: "name1",
        question_ids: [1],
        answer_ids: [2],
        reputation: 17
      },
      2: {
        id: 2,
        username: "name2",
        question_ids: [2],
        answer_ids: [1],
        reputation: 35
      }
    }
  },
  ui: {
    loading: "false",
    sorting: "newest"
  },
  errors: {
    login: ["Incorrect username/password configuration"],
    form: ["Body cannot be blank"],
    privileges: ["You must have 20 reputation to talk in chat"]
  },
  session: {
    currentUserId: 2
  }
}
```