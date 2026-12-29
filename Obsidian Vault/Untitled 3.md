Assignment: Streaming Platform Analytics Pipeline


Background

You are a junior data engineer at a fast-growing video streaming platform. The analytics team needs to extract insights from raw, unstructured user watch history logs. However, because the user database scales rapidly, your solution must be clean, highly readable, and memory-efficient.

Objective

Your goal is to build a lightweight Data Processing Pipeline in Python that transforms a raw list of user viewing events into structured business metrics.

Technical Constraints

To demonstrate proficiency in advanced Python coding standards, you must use comprehensions, generator expressions, and iteration utilities instead of traditional, multi-line for loops wherever applicable.

Requirements & Tasks

Your script must process the provided input dataset and execute the following 9 operations sequentially:
1.⁠ ⁠Movie Extraction: Extract a flat list containing only the titles of all movies present in the logs using a list comprehension.
2.⁠ ⁠Duration Transformation: Convert the viewing durations from minutes to seconds for all records inline.
3.⁠ ⁠High-Value Filtering: Filter the dataset to create a new list containing only the names of movies that received a user rating strictly greater than 4.0.
4.⁠ ⁠Dynamic Sentiment Labeling: Generate a list of performance labels ("Hit" or "Flop") using a conditional expression, where a movie is a "Hit" if its rating is 4.0 or higher.
5.⁠ ⁠Deduplication Collection: Extract all movie titles into a collection that automatically eliminates duplicate entries, ensuring each film is represented only once.
6.⁠ ⁠Key-Value Mapping: Construct a lookup index mapping each movie title directly to its recorded rating.
7.⁠ ⁠Memory-Optimized Aggregation: Compute the cumulative total of all watch durations combined. You must use a memory-efficient expression that avoids loading the intermediate values into a list structure.
8.⁠ ⁠Internal System Log: Print out a full system activity trace of the raw records. Each log line must reference a tracking identifier that respects standard programmer zero-based indexing.
9.⁠ ⁠Presentation Leaderboard: Print a clean, consumer-facing leaderboard of the unique movies watched, explicitly beginning the ranking counter at 


```python

raw_watch_history = [
    {"user": "Alice", "movie": "The Matrix", "duration_mins": 136, "rating": 4.8},
    {"user": "Bob", "movie": "Inception", "duration_mins": 148, "rating": 4.5},
    {"user": "Alice", "movie": "Interstellar", "duration_mins": 169, "rating": 3.9},
    {"user": "Charlie", "movie": "The Matrix", "duration_mins": 136, "rating": 4.8},
    {"user": "Bob", "movie": "Avatar", "duration_mins": 162, "rating": 2.8},
    {"user": "David", "movie": "Memento", "duration_mins": 113, "rating": 4.7}
]
```

```python 
=== STARTING THE DATA PIPELINE ===

1. All Movies Extracted: ['The Matrix', 'Inception', 'Interstellar', 'The Matrix', 'Avatar', 'Memento']

2. Durations in Seconds: [8160, 8880, 10140, 8160, 9720, 6780]

3. Highly Rated Movies (>4.0): ['The Matrix', 'Inception', 'The Matrix', 'Memento']

4. Performance Labels: ['Hit', 'Hit', 'Flop', 'Hit', 'Flop', 'Hit']

5. Unique Movies Collection (Set): {'Avatar', 'Interstellar', 'Memento', 'Inception', 'The Matrix'}

6. Movie-to-Rating Map: {'The Matrix': 4.8, 'Inception': 4.5, 'Interstellar': 3.9, 'Avatar': 2.8, 'Memento': 4.7}

7. Total Watch Time: 864 minutes

8. System Log (Zero-based indexing):
   [Log ID 0] User Alice watched The Matrix
   [Log ID 1] User Bob watched Inception
   [Log ID 2] User Alice watched Interstellar
   [Log ID 3] User Charlie watched The Matrix
   [Log ID 4] User Bob watched Avatar
   [Log ID 5] User David watched Memento

9. Top Unique Movies Leaderboard (Starts at 1):
   Rank #1: Avatar
   Rank #2: Interstellar
   Rank #3: Memento
   Rank #4: Inception
   Rank #5: The Matrix

=== PIPELINE PROCESSING COMPLETE ===

```


## vithoba
```python
aw_watch_history = [
    {"user": "Alice", "movie": "The Matrix", "duration_mins": 136, "rating": 4.8},
    {"user": "Bob", "movie": "Inception", "duration_mins": 148, "rating": 4.5},
    {"user": "Alice", "movie": "Interstellar", "duration_mins": 169, "rating": 3.9},
    {"user": "Charlie", "movie": "The Matrix", "duration_mins": 136, "rating": 4.8},
    {"user": "Bob", "movie": "Avatar", "duration_mins": 162, "rating": 2.8},
    {"user": "David", "movie": "Memento", "duration_mins": 113, "rating": 4.7}
]

#1.⁠ ⁠Movie Extraction: Extract a flat list containing only the titles of all movies present in the logs using a list comprehension.
movie_names=[
    f"{item['movie']}-"
    for item in raw_watch_history
]
print(movie_names)

#22.⁠ ⁠Duration Transformation: Convert the viewing durations from minutes to seconds for all records inline.
seconds=[
    item['duration_mins'] *60
    for item in raw_watch_history

]
for item in seconds:
    print(item)

#3.⁠ ⁠High-Value Filtering: Filter the dataset to create a new list containing only the names of movies that received a user rating strictly greater than 4.0.
ratings= [

    item['movie']
    for item in raw_watch_history
    if item['rating']>4.0
#    f"{i}.{item['movie']} {item['rating']}"
#    for i, item in enumerate(raw_watch_history, start=1)

   
]
for item in ratings:
    print(item)


#44.⁠ ⁠Dynamic Sentiment Labeling: Generate a list of performance labels ("Hit" or "Flop") using a conditional expression, where a movie is a "Hit" if its rating is 4.0 or higher.
performace=[
    f"{i}.{item['movie']} - {'Hit' if item['rating']>=4.0 else 'Flop'}"
    for i, item in enumerate(raw_watch_history, start=1)
]
for item in performace:
    print(item)

#5.⁠ ⁠Deduplication Collection: Extract all movie titles into a collection that automatically eliminates duplicate entries, ensuring each film is represented only once.
dedup=[
    item['movie']
    for item in raw_watch_history
]

for item in set(dedup):  
    print(item)



#66.⁠ ⁠Key-Value Mapping: Construct a lookup index mapping each movie title directly to its recorded rating.
mapping={
    item['movie']:item['rating']
    for item in raw_watch_history
}
print(mapping)
```


# Solution 

```python
# --- INPUT DATA ---
raw_watch_history = [
    {"user": "Alice", "movie": "The Matrix", "duration_mins": 136, "rating": 4.8},
    {"user": "Bob", "movie": "Inception", "duration_mins": 148, "rating": 4.5},
    {"user": "Alice", "movie": "Interstellar", "duration_mins": 169, "rating": 3.9},
    {"user": "Charlie", "movie": "The Matrix", "duration_mins": 136, "rating": 4.8},
    {"user": "Bob", "movie": "Avatar", "duration_mins": 162, "rating": 2.8},
    {"user": "David", "movie": "Memento", "duration_mins": 113, "rating": 4.7}
]

print("=== STARTING THE DATA PIPELINE ===\n")


# 1) List comprehension: [x for x in items]
all_movies = [video["movie"] for video in raw_watch_history]
print("1. All Movies Extracted:", all_movies)
print()


# 2) Transform items: [x * 2 for x in items]
durations_in_seconds = [video["duration_mins"] * 60 for video in raw_watch_history]
print("2. Durations in Seconds:", durations_in_seconds)
print()


# 3) Filter items: [x for x in items if condition]
highly_rated = [video["movie"] for video in raw_watch_history if video["rating"] > 4.0]
print("3. Highly Rated Movies (>4.0):", highly_rated)
print()


# 4) Conditional output: [A if condition else B for x in items]
movie_labels = ["Hit" if video["rating"] >= 4.0 else "Flop" for video in raw_watch_history]
print("4. Performance Labels:", movie_labels)
print()


# 5) Set comprehension: {x for x in items}
unique_movies = {video["movie"] for video in raw_watch_history}
print("5. Unique Movies Collection (Set):", unique_movies)
print()


# 6) Dictionary comprehension: {k:v for k, v in items}
# (We look up each movie name and assign its rating)
movie_rating_map = {video["movie"]: video["rating"] for video in raw_watch_history}
print("6. Movie-to-Rating Map:", movie_rating_map)
print()


# 7) Generator expression: (x for x in items)
total_time_generator = (video["duration_mins"] for video in raw_watch_history)
total_watch_time = sum(total_time_generator)
print("7. Total Watch Time:", total_watch_time, "minutes")
print()


# 8) Enumerate with zero-based index: enumerate(items)
print("8. System Log (Zero-based indexing):")
for index, video in enumerate(raw_watch_history):
    user_name = video["user"]
    movie_name = video["movie"]
    print(f"   [Log ID {index}] User {user_name} watched {movie_name}")
print()


# 9) Enumerate starting at 1: enumerate(items, start=1)
print("9. Top Unique Movies Leaderboard (Starts at 1):")
for rank, movie_name in enumerate(unique_movies, start=1):
    print(f"   Rank #{rank}: {movie_name}")

print("\n=== PIPELINE PROCESSING COMPLETE ===")

```