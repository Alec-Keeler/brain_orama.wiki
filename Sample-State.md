```{
    entities: {
        users: {
            1: {
                id: 1,
                firstName:" Alec",
                lastName: "Keeler",
                email: "alec.keeler@gmail.com"
            }, 
            2: {
                id: 2,
                firstName: "Person2A",
                lastName: "Person2B",
                email: "person2a.person2b@gmail.com"
            },
            3: {
                id: 3,
                firstName: "Person3A",
                lastName: "Person3B",
                email: "person3a.person3b@gmail.com"
            }
        },
        subjects: {
            1: {
                id: 1,
                name: "History",
                parentSubjectId: null,
                childSubjectId: 2
            },
            2: {
                id: 2,
                name: "Ancient Rome",
                parentSubjectId: 1,
                childSubjectId: null
            }
        },
        decks: {
            1: {
                id: 1,
                name: "Julius Caesar's Early Campaigns",
                description: "Learn about the rise of Julius Caesar",
                classId: 2,
                creatorId: 2
            },
            2: {
                id: 2,
                name: "After the Rubicon",
                description: "Caesar returns to Rome a hero, and begins the sharp transition away from Republican rule",
                classId: 2,
                creatorId: 1
            }
        },
        cards: {
            1: {
                id: 1,
                question: "Where did Caesar's first campaign take place?",
                answer: "Gaul, modern day France.",
                authorId: 1,
                deckId: 2
            },
            2: {
                id: 2,
                question: "When was Julius Caesar assassinated?",
                answer: "15 March of 44 BC.",
                authorId: 1,
                deckId: 2
            },
            3: {
                id: 3,
                question: "Who succeeded Julius Caesar?",
                answer: "His grandnephew Gaius Octavius.",
                authorId: 1,
                deckId: 2
            }
        },
        enrolledClasses: {
            1: {
                id: 1,
                deckId: 2,
                userId: 3,
                progress: 1
            },
            2: {
                id: 2,
                deckId: 1,
                userId: 3,
                progress: 9
            }
        },
        ui: {
            loading: true/false
        },
        errors: {
            login: ["Incorrect username/password combination"],
            cardForm: ["Question field cannot be empty", "Answer field cannot by empty"]
        },
        session: { currentUserId: 1 }
    }
}