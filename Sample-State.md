# FreshCards Sample State          
```javascript
 {
  entities: {
    users: {
      1: {
        id: 1,
        username: "Miron Bellamy",
        session_token: "",
        password_digest: ""
      },
      2: {
        id: 2,
        username: "Alim Knight",
        session_token: "",
        password_digest: ""
      },
      3: {
        id: 3,
        username: "Marinela Ali",
        session_token: "",
        password_digest: ""
      },
      4: {
        id: 4,
        username: "Abram Losa",
        session_token: "",
        password_digest: ""
      },
      5: {
        id: 5,
        username: "Florence Adam",
        session_token: "",
        password_digest: ""
      }
    },
    decks: {
      1: {
        id: 1,
        deck_name: "Physics 101"
        author_id: 5,
        subject_id: 1
      },
      2: {
        id: 2,
        deck_name: "General Physics"
        author_id: 2,
        subject_id: 1
      },
      3: {
        id: 3,
        deck_name: "Geometry"
        author_id: 1,
        subject_id: 2
      }
    },
    subjects: {
      1: {
        id: 1,
        title: "Physics"
      },
      2: {
        id: 2,
        title: "Math"
      }
    },
    questions: {
      1: {
        id: 1,
        deck_id: 2,
        answer_id: 1,
        body: "What is the equation of Ideal Gas Law"
      },
      2: {
        id: 2,
        deck_id: 2,
        answer_id: 2,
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
        deck_id: 1,
        user_id: 3
      },
      2: {
        id: 1,
        status: 2,
        deck_id: 2,
        user_id: 4
      }
    }
  },
  
  ui: {

  },

  errors: {
    login: ["Invalid credentials"],
    question_form: ["Question body can't be blank"],
    answer_form: ["Answer body can't be blank"]
  },

  session: {

  }
} 
```