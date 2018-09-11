Welcome to the Fullstack-Project wiki!

[Routes](https://github.com/XGuGu/Fullstack-Project/wiki/routes)

# Schema

## Database Schema 

## `users`
<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>username</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>email</td>
      <td>string</td>
      <td>not null, unique</td>
    </tr>
    <tr>
      <td>password_digest</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>session_token</td>
      <td>string</td>
      <td>not null, unique</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
  <li>index on email, unique: true</li>
  <li>index on session_token, unique: true</li>
</ul>

## `pins`
<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>title</td>
      <td>string</td>
      <td></td>
    </tr>
    <tr>
      <td>description</td>
      <td>text</td>
      <td></td>
    </tr>
    <tr>
      <td>img_url</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>user_id</td>
      <td>integer</td>
      <td>not null, foreign key</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
</ul>

## `boards`
<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>board_name</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>user_id</td>
      <td>integer</td>
      <td>not null, foreign key</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
</ul>

## `pinandboard`
<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>board_id</td>
      <td>integer</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>pin_id</td>
      <td>integer</td>
      <td>not null, foreign key</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
</ul>

## `follows`
<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>follower_id</td>
      <td>integer</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>followee_id</td>
      <td>integer</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
</ul>

## `likes`
<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>liker_id</td>
      <td>integer</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>pin_id</td>
      <td>integer</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
</ul>

## `comments`
<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>user_id</td>
      <td>integer</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>pin_id</td>
      <td>integer</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>body</td>
      <td>text</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
</ul>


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

