```json
{
  user: {
    id: 123,
    firstName: "John",
    lastName: "Smith",
    email: "john.smith@gmail.com",
    loggedIn: true
  },
  workshops: {
``  workshopDetails: {``
    ``id: 1,``
    ``googleId: "workshop123",``
    ``name: "Example Workshop",``
    ``lat: 40.7128,``
    ``lng: -74.0060,``
    ``formattedAddress: "123 Example St, New York, NY",``
    ``phoneNumber: "555-1234",``
    ``previewImage: "https://example.com/image1.jpg",``
    ``avgWifiReview: 4.2,``
    ``avgPetFriendlinessReview: 3.8,``
    ``avgNoiseLevelReview: 4.5,``
    ``reviews: [``
      ``{``
        ``id: 1,``
        ``workshopId: 1,``
        ``userId: 123,``
        ``description: "Great workshop! Highly recommend.",``
        ``wifi: 4.5,``
        ``petFriendliness: 3.0,``
        ``noiseLevel: 2.5``
        ``reviewImages: [``
           ``{``
            ``id: 1,``
            ``reviewId: 1,``
            ``url: "https://example.com/image1.jpg"``
           ``},``
        ``],``
        ``votes: 7``
      ``},``
    ``],``
  ``},``
  ``featuredWorkshops: [``
    ``{``
      ``id: 1,``
      ``googleId: "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",``
      ``name: "Paris, France",``
      ``formattedAddress: "Paris, France",``
      ``previewImage: "https://example.com/images/preview1.jpg",``
      ``avgWifiReview: 4.2,``
      ``avgPetFriendlinessReview: 3.8,``
      ``avgNoiseLevelReview: 4.5``
    ``},``
    ``{``
      ``id: 2,``
      ``googleId: "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",``
      ``name: "Paris, France",``
      ``formattedAddress: "Paris, France",``
      ``previewImage: "https://example.com/images/preview1.jpg",``
      ``avgWifiReview: 4.2,``
      ``avgPetFriendlinessReview: 3.8,``
      ``avgNoiseLevelReview: 4.5``
    ``},``
  ``],``
  ``userReviewedWorkshops: [``
    ``{``
      ``id: 1,``
      ``googleId: "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",``
      ``name: "Paris, France",``
      ``formattedAddress: "Paris, France",``
      ``previewImage: "https://example.com/images/preview1.jpg",``
      ``avgWifiReview: 4.2,``
      ``avgPetFriendlinessReview: 3.8,``
      ``avgNoiseLevelReview: 4.5``
    ``},``
  ``]``
 }
}

