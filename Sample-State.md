```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "test",
        email: "test@test.com",
        posts: [PostObject#1, PostObject#2],
        followers: [UserObject#1, UserObject#2],
        following: [UserObject#3, UserObject#4],
        likedPostIds: [1, 2, 3, 5],
        userBio: "my profile is so cool"
      },
      2: {
        id: 2,
        username: "test2",
        email: "tes2t@test.com",
        posts: [PostObject#12, PostObject#21],
        followers: [UserObject#11, UserObject#213],
        following: [UserObject#346, UserObject#421],
        likedPostIds: [1, 2, 3, 5],
        userBio: ""
      },
    },
    posts: {
      1: {
        id: 1,
        userId: 1,
        imgUrl: AWS LINK GOES HERE,
        description: "best photo ever",
        comments: [CommentObject#1, CommentObject#3],
        likes: [UserObject#346, UserObject#421]
      },
      2: {
        id: 2,
        userId: 1,
        imgUrl: AWS LINK GOES HERE,
        description: "best photo",
        comments: [CommentObject#1, CommentObject#3],
        likes: [UserObject#346, UserObject#421]
    },
    comments: {
      1: {
        id: 1,
        user: [UserObject],
        postId: 1,
        body: "this photo is so cool"
      },
      2: {
        id: 2,
        user: [UserObject],
        postId: 2,
        body: "this photo is so not cool"
      },
    }
  },
  errors: {
    session: ["Incorrect username/password combination"],
    post: [],
    comment: ["Body can't be blank"]
  },
  session: { currentUserId: 2 }
}
```