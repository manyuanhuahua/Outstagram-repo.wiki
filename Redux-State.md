## Redux state for outstagram

{
  session: {
       id:,
       profileimg:,
       username:,
       email:,
       fullname:,
       bio:,  
       total_followers:50,
       total_followings:20,
       total_posts:10     
    },

   posts: {
       1: {
       id: 1,
       user_id: 1,
       images: ["url1", "url2", "url3"]
       description: "first post",
       total_comments:30,
       total_likes:20,
       likes_status: true,
       user: {
           profileimg: "url",
           username: "user1",          
        },
       created_at: "2022-08-18 10:10:10",
        }
      },
    
   comments: {
        1: {
           id: 1,
           post_user_id: 1,
           comment_user: {
             profileimg: "url",
             username: "user1"
           },
           content: "contents",
           like_status: true,
           total_likes: 20,
        }   
   },
   
   follower: {
      1: {
        id: 2,
        username: "user1",
        userprofile: "profile",       
      }
   }

}