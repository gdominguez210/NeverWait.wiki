``````{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'test@gmail.com',
        posted_restaurant_ids: [1, 2],
        reservation_ids: [9],
        favorite_ids: [1],
        review_ids: [1]
      }
    }
    restaurants: {
      1: {
        id: 1,
        ownerId: 13,
        name: 'The Cibo',
        address: '20 W 38th Street',
        capacity: 55,
        website: 'http://www.the-cibo.com/‎'
        stars: 4.3,
        price_range: '$7 - $25',
        city: 'New York',
        state: 'NY',
        zipcode: '10018',
        phone_number: '(212) 933-4361',
        open_time: '5:00:00',
        close_time: '17:30:00',
        reservation_ids: [1, 9, 21, 32],
        review_ids: [1, 2, 3],
        favorited_ids: [2, 9, 11]
      }
    }
    reservations: {
      9: {
        id: 9,
        user_id: 1,
        restaurant_id: 1,
        start_dime: '15:30:00',
        end_date: '10/07/2019'
        party_size: 1,
      }
      // ...more reservations
    }
    favorites: {
      1: {
        id: 1,
        user_id: 1,
        restaurant_id: 1,
      }
      // ...more favorites
    }
    reviews: {
      1: {
        id: 1,
        author_id: 1,
        restaurant_id: 1,
        total_rating: 4.5,
        food_rating: 4.2,
        service_rating: 3.5,
        value_rating: 4,
        noise_level: 2,
        recommend: true
        body: 'I'm still alive after my meal, so that's all I can really ask for.'
      }

      // ..more reviews
    }
  },
  
  ui: {
    loading: true/false
  },
  
  errors: {
    login: ["Incorrect username/password."] 
    reservations_form: ["We were unable to reserve your seat."],
  },
  
  session: {
    current_user_id: 1 
}``````