```````
{
  entities:{
    users:{
      1:{
        id: 1,
        email: user1@sz.com,
        username:"sunny",
        phoneNum: "123456789"
      }
      2:{
        id: 2,
        email: user2@sz.com,
        username:"rainy"
      }
    }
    expenses:{
      1:{
        id: 1,
        description: "Jenny's kitchen",
        totalExpense: 50,
        creatorId: 1,
        createDate: 10/20/2021,
        groupId: 1,
        settled: false
      }
    }
    group:{
      1:{
       groupId: 1,
       groupName: "lunch"
      }
    }
    splits:{
      1:{
        id: 1,
        expenseId: 1,
        userId: 1,
        oweAmount: 20,
      }
      2:{
        id: 2,
        expenseId: 1,
        userId: 2,
        oweAmount: 30,
      }
    }
    comments:{
      1:{
        id: 1,
        expenseId: 1,
        authorId: 1,
        commentDetails: "too expensive"
      }

    friends:{
      1:{
        id: 1,
        user1Id: 1,
        user2Id: 2
      }
    }
    ui: {
      loading: true/false,
      modal: true/false
    }
    errors: {
      login: ["Incorrect email/password combination"],
      signUp: ["Password is too short", "Email address has already been taken"]
    }
    session: {
      currentUserId: 1
    }
  }
}