# Sample State
```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "dartagnan",
                email: "dartagnan@gmail.com",
            },
            ...
        },
        articles: {
            1: {
                id: 1,
                title: "The Lesson to Unlearn",
                url: "http://paulgraham.com/lesson.html",
                content: "The most damaging thing you learned in school...",
                discover: true
            },
            ...
        },
        saves: {
            1: {
                id: 1,
                user_id: 1,
                article_id: 1,
                archived: true,
                favorited: true
            },
            ...
        }
    },
    session: {
        currentUserId: 1
    },
    ui: {
        modal: true / false,
        loading: true / false
    },
    errors: {
        login: ["Incorrect username or password."],
        addArticle: ["Must be a valid URL."]
    }
}
```