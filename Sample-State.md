<pre>
{
  entities: {
    hikes: {
      1: {
        id: 1,
        hikeName: "Lands End"
        parkId: 1 (golden gate national recreation area),
        state: "CA",
        city: "San Francisco",
        county: "San Francisco",
        latitude: 50.0657 N 
        longitude: 5.7132 W
        zipcode: 94016,
        difficulty: 'moderate',
        duration: 12.1 miles,
        estTime: 1 hour,
        reviews: [1,2,4]
      },
      2: {
        id: 2,
        hikeName: "Batteries to Bluffs Trail"
        parkId: 2,
        state: "CA",
        city: "San Francisco",
        county: "San Francisco",
        latitude: 37.7974 N 
        longitude: 122.4793 W
        zipcode: 94129,
        difficulty: 'easy',
        duration: 1.1 miles,
        estTime: 1 hour
      },
       3: {
        id: 3,
        hikeName: "Seal Rocks Beach"
        parkId: 1,
        state: "CA",
        city: "San Francisco",
        county: "San Francisco",
        latitude: 37.7860 N 
        longitude: 122.5083 W
        zipcode: 94129,
        difficulty: 'easy',
        duration: 1.1 miles,
        estTime: 1 hour
      },
    },
    users: {
      1: {
        id: 1,
        firstName: "Shaye",
        lastName: "Widger",
        username: "hiking_queen22",
        hikeReviews: [1,2]       
      },
      5: {
        id: 5,
        firstName: "Alyssa",
        lastName: "Newman",
        username: "crashTwin1",
        hikeReviews: [2]       
      },
    },
    parks: {
        1: {
           id: 1, 
           parkName: "Golden Gate National Recreation Area",
           state: "CA",
           city: "San Francisco",
           county: "San Francisco",
           latitude: 37.7924
           longitude: -122.4810
           zipcode: 94129
        }
        2: {
           id: 2, 
           parkName: "Presidio of San Francisco",
           state: "CA",
           city: "San Francisco",
           county: "San Francisco",
           latitude: 37.923824
           longitude: -122.596207 
           zipcode: 94941
        }
    }
    reviews: {
        1: {
           id: 1, 
           hikeId: 1
           reviewerId: 5
           datePosted: "12/03/2022"
           reviewContent: "Amazing hike with beautiful views!"
           diffRating: easy;
           enjoymentRating: 5,
           datePosted: "12/03/2022"
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 5 }
} </pre>