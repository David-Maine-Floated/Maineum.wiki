```js
{
  entities: {
    users: {
      1: {
           id: 1, 
           username: 'Elliot',
           session_token: 'string',
           password_digest: 'string'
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
           liker_id: 1,
           article_id: 2
      }
   },
   follows: {
      1: {
           id: 1, 
           follower_id: 1, 
           followed_id: 2
         }
      }
   }
}



