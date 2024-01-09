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
           title: 'Science proves you can have your cake AND eat it too'
           body: 'Fellow Heathens! Have I got news for you. A new totally legit experiment...'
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



