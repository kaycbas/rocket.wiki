# Sample State
```js
{
    entities: {
        articles: {
            1: {
                id: 1,
                title: "The Lesson to Unlearn",
                url: "http://paulgraham.com/lesson.html",
                imgUrl: "imgurl",
                content: "The most damaging thing you learned in school...",
                saveId: 1,
                isFeatured: true,
                isFavorited: false
            },
            ...
        },
        saves: {
            1: {
                id: 1,
                userId: 1,
                articleId: 1,
                isArchived: true,
            },
            ...
        }
    },
    session: {
        currentUser: {
            id: 1,
            username: "dartagnan",
            email: "dartagnan@gmail.com",
        }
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