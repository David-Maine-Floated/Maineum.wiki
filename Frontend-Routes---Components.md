## If not logged in

- `/`
   + SplashPage
      - `<LoginHeader />`
      - `<SignUpPrompt />`
      - `<TrendingList />`
      - `<TopicsList />`
      - `<ArticlesIndex />`
      - `<Footer />` (personal links)
- `/login`
   + `<LoginForm />`
- `/signup`
   + `<SignUpForm />`

## If logged in
- `/`
   + SplashPage
     - `<Header />`
     - `<SideBar />`
        + `<StaffPics />`
        + `<RecommendedTopics />`
        + `<FollowSuggestions />`
     - `<TopicsTab />`
     - `<ArticlesIndex />`
- `/createArticle`
   + `<Header />`
   + `<NewArticleForm />`
- `/userProfile/:id`
   + `<Header />`
   + `<UserArticlesIndex />`
   + `<UserProfileDisplay />`

## logged in or logged out
- `/article/:id`
   + `<Header />`
   + `<Article />`
   + `<AboutAuthor />`
   + `<MoreArticlesByAuthor />`
   + `<RecommendedArticles />`