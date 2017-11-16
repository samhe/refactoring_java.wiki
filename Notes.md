# Notes to Learn Refactoring in JAVA

## mini_project (Movie Rental)

1. Actually the price calculation only relates to the movie category and days rented, is it worth to create so many class for it ? It should be easy to add more kinds of movie category, but what if the formula changes ? e.g.: 
   - discount for VIP customer (introduce the user properties)
   - 5 movies and get 1 free (calculate with all rented Movie a time)

2. Even using factory, I still cannot eliminate the switch statement, only make the body as small as possible. Is it true ?

