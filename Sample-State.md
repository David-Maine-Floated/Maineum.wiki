```js
{
  entities: {
    users: {
      1: {
           id: 1, 
           username: 'Elliot',
       },
     5: {
          id: 5, 
          username: 'Solo"
        } 
   },
   articles: {
      1: {
           id: 1, 
           title: "Science proves you can have your cake AND eat it too'",
           body: "What actually happens when you ingest cake while still actually having cake left..."
           author_id: 1
      } 
   },
   likes: {
      1: {
           id: 1, 
           liker_id: 5,
           article_id: 1
      }
   },
   follows: {
      1: {
           id: 1, 
           follower_id: 1, 
           followed_id: 5
         },
      2: {
           id: 2, 
           follower_id: 5,
           followed_id: 1
         }
      }
   }
}



