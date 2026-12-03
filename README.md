# Movie Recommendation System

Рекомендательная система фильмов на основе **коллаборативной фильтрации**: модель анализирует историю оценок пользователей и предлагает фильмы, которые могут понравиться.

## Как это работает

1. Данные [MovieLens (ml-latest-small)](https://grouplens.org/datasets/movielens/) уже включены в репозиторий: 100 836 оценок, 610 пользователей, 9 742 фильма (`data/raw/ml-latest-small/`)
2. Разведочный анализ: распределение оценок, топ фильмов по числу оценок
3. Baseline — рекомендация самых популярных фильмов
4. Основная модель — **SVD** (матричная факторизация, библиотека scikit-surprise): «сжимает» разреженную матрицу пользователь–фильм в латентные факторы
5. Разбиение 80/20, качество — **RMSE**
6. `get_recommendations(user_id, n)` — топ-N ещё не просмотренных фильмов с наибольшим предсказанным рейтингом

## Результаты

- **RMSE на тестовой выборке: 0.88** (шкала оценок 0.5–5)
- Персональные топ-N рекомендаций с названиями фильмов

## Технологии

Python · Pandas · NumPy · Matplotlib · Seaborn · scikit-surprise

## Установка и запуск

```bash
git clone https://github.com/DoctorGrass/movie-recommendation-system.git
cd movie-recommendation-system
pip install -r requirements.txt
jupyter notebook notebooks/MovieRecommendationSystem.ipynb
```

Датасет уже включён в репозиторий — дополнительно скачивать ничего не нужно.

## Структура проекта

```
├── data/
│   └── raw/
│       └── ml-latest-small/             # датасет MovieLens (включён)
│           ├── ratings.csv              # 100 836 оценок
│           ├── movies.csv               # 9 742 фильма
│           ├── tags.csv
│           └── links.csv
├── notebooks/
│   └── MovieRecommendationSystem.ipynb  # EDA, SVD, рекомендации
└── requirements.txt
```

---
Автор: [Ульяна Салова](https://github.com/DoctorGrass)
