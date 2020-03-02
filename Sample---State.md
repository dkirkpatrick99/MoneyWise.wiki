``` javascript 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "SampleUser1",
        email: "sampleuser1@gmail.com",
        company_name: "Remmys Raviolis"
      },
      2:  {
        id: 2,
        username: "SampleUser2",
        email: "sampleuser2@gmail.com",
        company_name: "HiBar"
      }
    },
    campaign: {
      1: {
        id: 1,
        title: "Delicious handmade raviolis",
        short_description: "Made from authentic ingredients",
        long_description: "Opening an authentic ravioli house",
        goal_amount: "50000",
        duration: "30",
        owner_id: 1,
        goal_bool: false
      }
    },
    contributions: {
      1: {
        id: 1,
        amount: "250",
        user_id: 1,
        campaign_id: 1
      }
    },
    rewards: {
      1: {
        id: 1,
        campaign_id: 1,
        name: "Party time!",
        description: "Come to an exclusive party on opening night",
        min_contribution: 70
      }
    },
  errors: {
    login: ["Incorrect Login Credentials"]
  },
  session: {
    currentUser: {
      id: 2,
      username: "SampleUser2"
    }
  }
  }```