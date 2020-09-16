```js
{
   entities: {
      users: {
         1: {
            id: 1,
            username: "nickdraper8",
            likedVideoIds: [2, 4, 5],
            likedCommentIds: [1, 2, 3],
            uploadedVideoIds: [4,6],
            authoredCommentIds: [3],
            subscriberIds: [],
            usersSubscribedToIds: [1]
         },
         4: {
            id: 4,
            username: "dschrute",
            uploadedVideoIds: [],
            authoredCommentIds: [1],
         },
         5: {
            id: 1,
            username: "bigTuna",
            uploadedVideoIds: [1,2],
            authoredCommentIds: [2]
         },
      },
      videos: {
         1: {
            id: 1,
            title: "me pranking dwight",
            body: "i put his stapler in jello, lol. pls like and subscribe.",
            uploaderId: 5,
            likerIds: [1,2,3,8],
            dislikerIds: [4],
            commentIds: [1,2,3],
            viewIds: [4,5,9,10,12]
         },
      },
      comments: {
         1: {
            id: 1,
            body: "i hate you jim, you will pay for this!",
            videoId: 1,
            authorId: 4,
            likerIds: [],
            dislikerIds: [5],
          },
          2: {
            id: 2,
            body: "u mad bro?",
            videoId: 1,
            authorId: 5,
            likerIds: [1,2,3],
            dislikerIds: [4],
          },
          3: {
            id: 3,
            body: "lol",
            videoId: 1,
            authorId: 4,
            likerIds: [2,3,5],
            dislikerIds: [],
          },
      },
   },
   ui: {
      loadingIndex: true/false,
      loadingVideo: true/false,
   },
   errors: {
      login: ["Incorrect or invalid login credentials"],
      uploadVideoForm: ["Missing required inputs"],
      commentForm: ["Comment body cannot be blank"]
   },
   session: { currentUserId: 1 }
}
```