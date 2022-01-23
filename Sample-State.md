```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "beyonce",
                name: "Beyonce Knowles",
                email: "beyonce@gmail.com"
            }, 
            2: {
                id: 2,
                username: "dessertsbyangie",
                name: "Angie Lee",
                email: "angie@gmail.com"
            }, 
            3: {
                id: 3,
                username: "cynthiaviews_",
                name: "Cynthia Huang",
                email: "cynthiahuang@gmail.com"
            },
            4: {
                id: 4,
                username: "_jani_favs",
                name: "Janice Lam",
                email: "janicelam@gmail.com"
            }
        },
        posts: {
            1: {
                id: 1,
                userId: 1,
                caption: "SF.. you were amazing!"
            },
            2: {    
                id: 2,
                userId: 2,
                caption: "Chocolate cupcakes with buttercream frosting"
            }, 
            3: {
                id: 3,
                userId: 3,
                caption: "LA sunsets are unreal..."
            },
            4: {
                id: 4,
                userId: 4,
                caption: "It's holiday nails season!"
            }, 
            5: {
                id: 5,
                userId: 4,
                caption: "January favorites - love!"
            }
        },
        likes: {
            1: {
                id: 1,
                userId: 1,
                postId: 2
            },
            2: {
                id: 2,
                userId: 2,
                postId: 3
            },
            3: {
                id: 3,
                userId: 2,
                postId: 4
            },
            4: {
                id: 4,
                userId: 3,
                postId: 1
            },
            5: {
                id: 5,
                userId: 3,
                postId: 2
            },
            6: {
                id: 6,
                userId: 4,
                postId: 5
            }
        },
        comments: {
            1: {
                id: 1,
                userId: 1,
                postId: 2,
                body: "Looks so yummy!"
            },
            2: {
                id: 2,
                userId: 2,
                postId: 3,
                body: "Wow, that's such a good view!"
            }, 
            3: {
                id: 3,
                userId: 3,
                postId: 4,
                body: "That's what I want for my next set of nails!"
            }, 
            4: {
                id: 4,
                userId: 3,
                postId: 5,
                body: "I'm getting myself some of those!"
            }, 
            5: {
                id: 5,
                userId: 4,
                postId: 1,
                body: "Your concert was amazing!"
            }, 
            6: {
                id: 6,
                userId: 4,
                postId: 1,
                body: "Ugh, wish I was there!"
            }
        }
    },
    session: {
        id: 1
    }, 
    ui: {
        loading: true/false,
        modal: true/false
    }, 
    errors: {
        loginErrors: ["Incorrect username/password combination"],
        session: ["Session expired"],
        postErrors: ["Post caption cannot be blank"],
        commentErrors: ["Comment body cannot be blank"]
    }
}
```