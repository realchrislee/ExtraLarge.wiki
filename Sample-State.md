# Sample State
    {
      entities: {
        stories: {
          1: {
            id: 1,
            title: 'Best Article',
            story: 'This article is the best...',
            author_id: 1,
            liker_id: 11, 4, 2,
            comments: 1
          },
          2: {
            id: 2,
            title: 'Anotha One',
            story: 'This is anotha article...',
            author_id: 2,
            liker_id: 5, 1, 8,
            comments: 2
          }
        }
        users: {
          1: {
            id: 1,
            username: 'Chris',
            followers: 2, 3,
            liked_stories: 2, 
            authored_stories: 1
          },
          2: {
            id: 2,
            username: 'Sammie',
            followers: 1, 3,
            liked_stories: 1,
            authored_stories: 2
          }
        }
        comments: {
          1: {
            id: 1,
            body: 'This article is the best!',
            author_id: 2
          },
          2: {
            id: 2,
            body: 'This is definitely anotha one',
            author_id: 1 
          }
        }
      },
      ui: {
        loading: true/false
      },
      session: {
        id: 234,
        username: 'chrislee'
      },
      errors: {
        login: ["Incorrect username/password combination"],
        commentForm: ['Comment cannot be blank'],
      }
    }


