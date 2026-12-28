# Course Recommendations with Collaborative Filtering

Workora Data Science Internship — **Task 5 of 7**  
Built with **Python, NumPy, pandas, and scikit-learn** by **Ritesh Kumar Singh** (B.Tech CSE - Data Science, Technocrats Institute of Technology, Bhopal).

## Overview
Builds an item-based collaborative filtering recommender from 4,804 star ratings across 400 learners and 40 online courses. Uses cosine similarity on the learner-by-course matrix to recommend 5 unrated courses based on what each learner rated highly (4 or 5 stars), then evaluates it with a 50-learner hidden-course test.

## Results
| Method | Hits (out of 50) | Hit Rate |
| :--- | :---: | :---: |
| **Collaborative Filtering (Cosine Similarity)** | **39 / 50** | **78%** |
| Most Popular Baseline | 18 / 50 | 36% |

## Key Notes
- **Matrix Sparsity:** 11,196 of 16,000 cells (**70.0%**) are empty. Unrated courses are unseen, not disliked, so missing entries are never treated as low ratings.
- **Cold-Start Plan:** For brand-new learners with no ratings yet, ask them to select 2–3 topics during onboarding and recommend the highest-rated popular courses in those categories until they rate their first course.

## Files
- `Task_5_Course_Recommendations_Ritesh.ipynb` — Complete notebook with code, similarity tables, example recommendations, hit-rate test, and verification checks.
- `ds_course_ratings_v1.csv` — Ratings dataset (4,804 rows).
