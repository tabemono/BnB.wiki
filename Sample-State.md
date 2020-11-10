  >entities: {
    Spots: {
      1: {
        id: 1,
        price: 110,
        description: "Murray Hill East Suites",
        address: "149 E 39th St, New York, NY 10016",
        city: New York,
        country: USA,
        hostId: 7,
      },
      5: {
        id: 5, 
        price: 125,
        description: "Luxurious stay at Murray Hill,
        address: "3222 E 39th St, New York, NY 10016",
        city: New York,
        country: USA,
        hostId: 8
       }
     },
      users: {
      3: {
        id: 3,
        name: "Jasmine Lok",
        email: "j.lok@gmail.com",
        spotIds: [1,4]       
      },
      17: {
        id: 17,
        name: "Tahmina Statham",
        email: "tsatham@aol.com",
        spotIds: [3]
       },
 Bookings: {
      2: {
        startDate: 04/10/2020,
        endDate: 04/17/2020,
        spotId: 1,
        guestId: 3
      },
      3: {
        startDate: 11/20/2020,
        endDate: 12/04/2020,
        spotId: 5,
        guestId: 22
      },
 Reviews: {
      7: {
        spotId: 1,
        authorId: 3,
        rating: 4,
        body: "Great spot"
      },
      9: {
        spotId: 5,
        rating: 5,
        authorId: 17,
        body: "Very nice and modern"
      },
<