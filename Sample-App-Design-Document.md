# Top Movies App
Allows users to browse the movies from the iTunes Store and build their own wish list.
​
## Audience
This app will serve as a hub for movie enthusiasts allowing them to keep up with current movie trends.
​
## Experience
Users will open the app and browse a list of the most popular movies from the iTunes Store. Users can view details of each title and add their favorites to their wish list.
​
# Technical
​
## Models
- `Movie` Core Data model
  - `thumbnailImage: UIImage`
  - `posterImage: UIImage`
  - `title: String`
  - `synopsis: String`
  - `genre: String`
  - `price: Float`
  - `releaseDate: Date`
  - `isFavorite: Bool`
​
## Views
- `MovieTableViewCell` subclass of `UITableViewCell` to display a movie
​
## Controllers
- `UITabBarController` house the two table view controllers
- `PopularTableViewController` display list of popular movies
- `WishListTableViewController` display list of saved movies in user wish list
- `DetailedMovieViewController` display movie details such as title, poster image, etc. User can add/remove movie from wish list.
​
## Other
- `NetworkingLayer` AlamoFire to interface with iTunes Store API and convert data into models
- `PersistenceLayer` use Core Data to store/delete movies
- `ImageLayer` download and cache url images using Kingfisher
​
# Weekly Milestone
​
## Week 4 - Usable Build
​
- Set up Storyboard
  - UITabBarController
  - Two View Controllers
​
​
- Layout `MovieTableViewCell`
- Implement `Movie` model
- Implement `NetworkingLayer`
- Implement `PopularTableViewController`
- Implement `DetailedMovieViewController`
​
## Week 5 - Add Features
​
- Implement `PersistenceLayer`
- Implement `WishListTableViewController`
- Implement adding movies to wish list from `DetailedMovieViewController`
​
## Week 6 - Polish
​
- Finalize layout and design for `DetailedMovieViewController`
- Push to App store
 - App Description
 - Screenshots
 - Name