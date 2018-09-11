Welcome to the Fullstack-Project wiki!

[Routes](https://github.com/XGuGu/Fullstack-Project/wiki/routes)






# Sample State

```js
{
  entities: {
    pins: {
      1: {
          id: 1
          title: "A dog"
          description: "Lovely dog"
          image_url: "#"
          user_id: 1
          board_id: 1
          comment_id: 1
      }
    }
    users: {
      1: {
        id: 1
        username: "Andy"
        email: "zhanglingjie@gmail.com"
        board_ids: [1,10,20]
      }
    }
    boards: {
      1: {
        id: 1
        board_name: "my_board"
        user_id: 1
        pin_ids: [10,100,200,278]
      }
    }
    comments: {
      1: {
        id: 1
        user_id: 1
        pin_id: 1
        content: "This is cute!"
      }
    }
   }
   session: { currentUserId: 1 }
   errors: {
     login: ["Incorrect username and/or password"],
     commentForm: ["comment cannot be blank"]
   }
   ui: {
    loading: false
   }
 }
```

