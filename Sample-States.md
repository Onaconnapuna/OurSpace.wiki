
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "my first post!",
        authorId: 1,
        image_url: null
      },
      2: {
        id: 2,
        body: "Vacation!",
        authorId: 2,
        image_url: "random image url"
      },
      3: {
        id: 3,
        body: "Picture of my cat!",
        authorId: 3,
        image_url: 'random image url"
      }
    },
    users: {
      1: {
        id: 1,
        username: "Random User1",       
      },
      2: {
        id: 25,
        username: "Random User 2",
        
      }
    },
    comments: {
        1: {
           id: 1,
           postId: 1,
           userId: 1,
	   body: "Awesome Post"
        }
    }
    likes: {
        1: {
           id: 1, 
           userId: 2,
           postId: 1

        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}
