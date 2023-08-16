
* Twitter - ის კლონი
* შიდა მოხმარების კორპორატიული პროდუქტი 20k - თანამშრომლისთვის
* ბიუჯეტი - არ ვიცით
* დეველოპმენტის დრო - არ ვიცით
* პოსტი - პოსტის სიგრძე,
* ფუნქციონალი: პოსტის გამოქვეყნება, რეგისტრაცია, ინტერფეისის ენა, follow/unfollow, post likes, retweet, video streaming, Twitter spaces, პირადი მესიჯები, closed/open profile, ჯგუფები, ჰეშთეგები, trending.
* დიზაინი?


* რეგისტრაცია/ავტორიზაცია - email;
    function registerUser(email, password):
    * გააკეთე მომხმარებლის ანგარიში ელექტრონული ფოსტით და პაროლით
    user = createUser(email, password)
    return user
* პოსტები - ტექსტური ან სურათით
     * გააკეთე  პოსტი ტექსტით და optional  სურათით
     function createPost(user, content, image):
     post = createPostObject(user, content, image)
     return post
    * განაახლე პოსტი 
    updatePostContent(post, newContent)
* პოსტების დალაიქება
    * დაამატეთ მომხმარებლის მოწონება პოსტის მოწონებებს
     function likePost(user, post):
    post.addLike(user)
    * წაშალე მომხმარებლის მოწონება პოსტის მოწონებიდან
    function unlikePost(user, post):
    post.removeLike(user)

     * პოსტების მოწონებების ნახვა
    function displayPostLikes(post):
    likes = post.getLikes()
    displayLikes(likes)

* კომენტარები
function addComment(post, user, comment):
    * დავამატოთ პოსტზე კომენტარი
    comment = createComment(user, comment)
    addCommentToPost(post, comment)
* follow/unfollow;

* დაამატეთ targetUser currentUser ის ფოლოვერების სიაში
function followUser(currentUser, targetUser):
    currentUser.follow(targetUser)

 * წაშალე targetUser currentUser ის ფოლოვერების სიიდან
function unfollowUser(currentUser, targetUser):
    currentUser.unfollow(targetUser)

* პროფაილი view/edit;
* ვაჩვენოთ მომხმარებლის პროფილის ინფორმაცია
function viewProfile(user):
     displayUserProfile(user)

* განვაახლოთ მომხმარებლის პროფილის ინფორმაცია
function editProfile(user, newInfo):
    updateUserProfile(user, newInfo)
* #hashtags
    * ჰეშთეგის მეშვეობით ძებნა
function searchByHashtag(hashtag):
    posts = getPostsByHashtag(hashtag)
    return posts
* ძებნა
* მოვძებნოთ მომხმარებელი სახელით ან მომხმარებლის სახელით
function searchUsers(query):
    users = searchUsersByUsernameOrName(query)
    return users


* მესიჯები
* პირადი შეტყობინების გაგზავნა გამგზავნიდან მიმღებამდე
function sendMessage(sender, recipient, message):
    createAndSendPrivateMessage(sender, recipient, message)
* Feed
* მიიღეთ და აჩვენეთ პოსტები მომხმარებლებისგან, რომლებსაც მომხმარებელი აფოლოვებს
function getUserFeed(user):
    feed = fetchUserFeed(user)
    displayFeed(feed)




Users id | username 1 | lasha 2 | nika 3 | oto 4 | nodar 5 | ani 6 | zoia

Follow follower_user_id | target_user_id 3 | 1 3 | 4 3 | 2 1 | 3 1 | 4 1 | 5 3 | 6
