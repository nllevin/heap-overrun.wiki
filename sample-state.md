```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "first question title",
        body: "first question body",
        author_id: 1,
        views: 7,
        votes: 3,
        currentUserVote: "up",
        currentUserVoteId: 1,
        answerIds: [1],
        commentIds: [1],
        tagNames: ["ruby", "ruby-rails]
      },
      2: {
        id: 2,
        title: "second question title",
        body: "second question body",
        author_id: 2,
        views: 12,
        votes: 5,
        currentUserVote: "down",
        currentUserVoteId: 2,
        answerIds: [2],
        commentIds: [2],
        tagNames: ["javascript", "reactjs]
      },
    },
    answers: {
      1: {
        id: 1,
        body: "first answer body",
        question_id: 1,
        author_id: 2,
        votes: 7,
        currentUserVote: "up",
        currentUserVoteId: 3,
        commentIds: [3]
      },
      2: {
        id: 2,
        body: "second answer body",
        question_id: 2,
        author_id: 1,
        votes: -3,
        currentUserVote: "down",
        currentUserVoteId: 4,
        commentIds: [4]
      },
    },
    comments: {
      1: {
        id: 1,
        body: "first comment body",
        author_id: 1,
        commentable_id: 1
      },
      2: {
        id: 2,
        body: "second comment body",
        author_id: 1,
        commentable_id: 2
      }
    }
    users: {
      1: {
        id: 1,
        username: "name1",
        question_ids: [1],
        answer_ids: [2],
        comment_ids: [1, 2],
        reputation: 17
      },
      2: {
        id: 2,
        username: "name2",
        question_ids: [2],
        answer_ids: [1],
        comment_ids: [],
        reputation: 35
      }
    }
  },
  ui: {
    loading: "false",
    sorting: "newest"
  },
  errors: {
    session: ["Incorrect username/password configuration"],
    question: ["Title cannot be blank"],
    answer: ["Body cannot be blank"],
    comments: ["Body cannot be blank"]
  },
  session: {
    currentUserId: 2,
    filteredQuestionIds: [1]
  }
}
```