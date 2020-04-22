    {
        entities: {
            users: {
                1: {
                    id: 1,
                    username: "oranje19",
                    authoredStoryIds: [1,2,9,12,19],
                    commentedStoryIds: [2,5,8],
                    clappedStoryIds: [3,6,8,11],
                    followerIds: [1,3,7,9],
                    followingIds: [2,4,8,10],
                },
                2: {
                    id: 9,
                    username: "whitephantom",
                    authoredStoryIds: [2,3,10,11,20],
                    commentedStoryIds: [3,6,9],
                    clappedStoryIds: [4,7,9,12],
                    followerIds: [1,3,7,9],
                    followingIds: [2,4,8,10],
                }

            },
            stories: {
                7: {
                    id: 7,
                    authorId: 3,
                    title: "3 Insane Secret Weapons for Python",
                    body: "You have to read the article to know it.",
                    categoryId: 3
                },
                10: {
                    id: 8,
                    authorId: 5,
                    title: "What Real Confidence Looks Like",
                    body: "You have to believe in yourself.",
                    categoryId: 7
                }
            },
            comments: {
                11: {
                    id: 2,
                    body: "Good job, I learned a lot by reading your article!!!",
                    authorId: 1,
                    storyId: 7
                },
                15: {
                    id: 8,
                    body: "Well written, I look forward to read more of your stories!",
                    authorId: 9,
                    storyId: 8
                }
            },
            follows: {
                12: {
                    id: 4,
                    followerId: 1,
                    foloweeId: 9
                },
                15: {
                    id: 8,
                    followerId: 9,
                    foloweeId: 1
                }
            },
            claps: {
                17: {
                    id: 19,
                    userId: 1,
                    storyId: 7
                },
                20: {
                    id: 23,
                    userId: 9,
                    storyId: 8
                }

            },
            categories: {
                23: {
                    id: 3,
                    title: "Computer Programming"
                },
                25: {
                    id: 7,
                    title: "Self-Improvement"
                }
            }
        },
        ui: {
            loading: true/false
        },
        errors: {
            signup: ["Please fill username, email, and password"],
            login: ["Incorrect username/password combination"],
            storyTitle: ["Title cannot be blank"],
            storyBody: ["Body cannot be blank"],
            commentBody: ["Body cannot be blank"],
        },
        session: { currentUserId: 19 }
    }