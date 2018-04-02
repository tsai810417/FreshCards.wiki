# FreshCards Sample State          
```javascript
 {
  entities: {
    users: {
      1: {
        id: 1,
        username: "Miron Bellamy"
      },
      2: {
        id: 2,
        username: "Alim Knight"
      },
      3: {
        id: 3,
        username: "Marinela Ali"
      },
      4: {
        id: 4,
        username: "Abram Losa"
      },
      5: {
        id: 5,
        username: "Florence Adam"
      }
    },
    decks: {
      1: {
        id: 1,
        deckName: "AP Physics"
        authorId: 5,
        subjectId: 1
      },
      2: {
        id: 2,
        deckName: "General Physics"
        authorId: 2,
        subjectId: 1
      },
      3: {
        id: 3,
        deckName: "Geometry"
        authorId: 1,
        subjectId: 2
      }
    },
    subjects: {
      1: {
        id: 1,
        title: "Science"
      },
      2: {
        id: 2,
        title: "Math"
      }
    },
    questions: {
      1: {
        id: 1,
        deckId: 2,
        answerId: 1,
        body: "What is the equation of Ideal Gas Law"
      },
      2: {
        id: 2,
        deckId: 2,
        answerId: 2,
        body: "What is the name for the distance around outside of a circle"
      }

    },
    answers: {
      1: {
        id: 1,
        body: "PV = nRT"
      },
      2: {
        id: 2,
        body: "circumference"
      }
    },
    progresses: {
      1: {
        id: 1,
        status: 1,
        deckId: 1,
        userId: 3
      },
      2: {
        id: 1,
        status: 2,
        deckId: 2,
        userId: 4
      }
    }
  },
  
  ui: {
    loading: true/false
  },

  errors: {
    login: ["Invalid credentials"],
    question_form: ["Question body can't be blank"],
    answer_form: ["Answer body can't be blank"]
  },

  session: {
    currentUser: null
  }
} 
```