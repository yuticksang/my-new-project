# AI Movie Recommender

Final project for the Building AI course

## Summary

The AI Movie Recommender helps users discover movies based on their preferred genres, ratings, moods, and previously watched films. It uses movie data and machine learning methods to suggest movies that are likely to match each user's interests.

## Background

Streaming platforms and online movie databases contain thousands of movies. Although having many choices is useful, it can also make it difficult for users to decide what to watch.

Users may spend a long time browsing through movie lists without finding something suitable. Popular movie lists may also recommend the same movies to everyone without considering individual preferences.

The main problems this project aims to solve are:

* Users have too many movies to choose from.
* General movie rankings do not reflect personal interests.
* Users may not know which movies are similar to the ones they already enjoy.
* Finding a suitable movie for a particular mood can take too much time.

My motivation for creating this project comes from the common experience of spending more time searching for a movie than actually watching one. I am interested in learning how artificial intelligence can analyse user preferences and provide more personalised recommendations.

This topic is important because recommendation systems are widely used by streaming services, online shops, music platforms, and social media applications. Building this project helps demonstrate how AI can support users in making decisions when there are many available choices.

## How is it used?

The user opens the movie recommender and provides information about their preferences. Depending on the final version of the system, the user may:

1. Select one or more favourite movie genres.
2. Enter the name of a movie they already like.
3. Choose a preferred minimum rating.
4. Select a mood, such as happy, exciting, relaxing, romantic, or scary.
5. Request movie recommendations.

The system processes the user's preferences and compares them with information in the movie dataset. It then returns a list of recommended movies.

Each recommendation may include:

* Movie title
* Genre
* Release year
* Rating
* Short description
* Similarity score or recommendation reason

For example, when a user enters **Interstellar**, the system may recommend other science-fiction movies with similar themes, genres, keywords, or audience ratings.

The solution can be used at home before watching a movie, during weekends, while planning a movie night, or whenever a user wants to discover something new.

The main users are movie viewers who want faster and more personalised recommendations. The system should have a simple interface so that users do not need technical knowledge to use it.

Example recommendation process:

```python
def recommend_movies(selected_movie, movie_data, similarity_matrix):
    movie_index = movie_data[
        movie_data["title"] == selected_movie
    ].index[0]

    similarity_scores = list(
        enumerate(similarity_matrix[movie_index])
    )

    sorted_movies = sorted(
        similarity_scores,
        key=lambda item: item[1],
        reverse=True
    )

    recommended_movies = []

    for index, score in sorted_movies[1:6]:
        recommended_movies.append({
            "title": movie_data.iloc[index]["title"],
            "similarity_score": score
        })

    return recommended_movies
```

A possible user interface could contain a movie search box, genre filters, rating filters, and recommendation cards.

<!-- Add your own project screenshot here after uploading it to GitHub. -->

```markdown
![AI Movie Recommender Interface](images/movie-recommender-interface.png)
```

## Data sources and AI methods

The project can use a public movie dataset containing information such as movie titles, genres, ratings, descriptions, keywords, cast members, and directors.

Possible data sources include:

* [MovieLens Dataset](https://grouplens.org/datasets/movielens/)
* [TMDB API](https://developer.themoviedb.org/docs)
* [IMDb Non-Commercial Datasets](https://developer.imdb.com/non-commercial-datasets/)

The first version of the project can use a downloaded public dataset instead of collecting personal user information.

Important data fields may include:

| Data field   | Description                                  |
| ------------ | -------------------------------------------- |
| Title        | Name of the movie                            |
| Genre        | Categories such as comedy, action, or horror |
| Overview     | Short description of the movie               |
| Keywords     | Important topics or themes                   |
| Rating       | Average audience rating                      |
| Release year | Year the movie was released                  |
| Cast         | Main actors in the movie                     |
| Director     | Director of the movie                        |

The project can use a **content-based recommendation** method. This method recommends movies that have similar characteristics to a movie selected by the user.

For example, movie genres, descriptions, keywords, actors, and directors can be combined into a single text representation. Text-processing methods can then convert this information into numerical values.

Possible AI and machine learning methods include:

* Natural language processing for analysing movie descriptions
* TF-IDF vectorisation for converting text into numerical features
* Count vectorisation for representing genres and keywords
* Cosine similarity for measuring similarity between movies
* K-nearest neighbours for finding similar movies
* Collaborative filtering if user-rating data is available

In a simple content-based system, cosine similarity can compare two movie vectors. A higher similarity score means the movies share more characteristics.

The project development process may include:

1. Load the movie dataset.
2. Remove missing or duplicate data.
3. Select useful features.
4. Combine text-based features.
5. Convert the text into numerical vectors.
6. Calculate similarity scores between movies.
7. Return the movies with the highest similarity scores.
8. Display the recommendations through a user interface.

The initial version does not require a deep neural network. Simpler machine learning methods are suitable because they are easier to understand, test, and explain.

## Challenges

The AI Movie Recommender has several limitations.

First, the quality of the recommendations depends heavily on the quality of the dataset. Missing genres, incorrect ratings, or incomplete movie descriptions may produce unsuitable recommendations.

Second, a content-based system usually recommends movies that are similar to movies the user already knows. This may reduce variety and make it difficult for users to discover completely different types of movies.

Another challenge is the **cold-start problem**. When a new user has not provided any preferences or ratings, the system has very little information for creating personalised recommendations.

The project also does not guarantee that a user will enjoy every recommended movie. Movie preferences are subjective and may change depending on mood, time, social situation, or personal experience.

Ethical considerations include:

* User preference data should not be collected without permission.
* Personal viewing history should be stored securely.
* Users should be informed about how recommendations are generated.
* Recommendations should not unfairly promote certain studios, actors, or platforms.
* The dataset may contain popularity, cultural, language, or regional biases.
* Age ratings should be considered when recommending movies to younger users.

The system should provide recommendations as suggestions rather than presenting them as certain predictions.

## What next?

The project could be expanded by adding user accounts and allowing users to rate movies. These ratings could be used to create more personalised recommendations.

A future version could combine content-based filtering with collaborative filtering. This is known as a hybrid recommendation system. It could recommend movies based on both movie characteristics and the preferences of similar users.

Other possible improvements include:

* Adding mood-based recommendations
* Supporting different languages
* Including movie posters and trailers
* Connecting the system to a live movie API
* Allowing users to create watchlists
* Adding filters for runtime, release year, language, and age rating
* Explaining why each movie was recommended
* Collecting user feedback to improve future recommendations
* Using sentiment analysis on movie reviews
* Developing a mobile or web application
* Deploying the system on a cloud platform

To continue developing the project, I would need stronger skills in machine learning, data cleaning, natural language processing, user-interface design, database management, API integration, testing, and cloud deployment.

I would also need support in evaluating the recommendation quality. This could involve collecting user feedback and using measurements such as precision, recall, accuracy, diversity, and user satisfaction.

## Acknowledgments

* This project was created as the final project for the [Building AI course](https://buildingai.elementsofai.com/) by Reaktor Innovations and the University of Helsinki.
* Movie data may be obtained from the [MovieLens Dataset](https://grouplens.org/datasets/movielens/), subject to its usage conditions.
* Additional movie information may be obtained from the [TMDB API](https://developer.themoviedb.org/docs), subject to its terms of use.
* IMDb data may be used according to the conditions of the [IMDb Non-Commercial Datasets](https://developer.imdb.com/non-commercial-datasets/).
* Python open-source libraries such as pandas, NumPy, and scikit-learn may be used for data processing and machine learning.
* Any external images, datasets, or code used in the final project will be credited to their original creators and used according to their licences.
