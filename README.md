# Movie Recommendation System

Рекомендательная система фильмов на основе **коллаборативной фильтрации**: модель анализирует историю оценок пользователей и предлагает фильмы, которые могут понравиться.

## Как это работает

1. Загружаются данные [MovieLens](https://grouplens.org/datasets/movielens/): оценки пользователей (`ratings.csv`) и каталог фильмов (`movies.csv`)
2. Проводится разведочный анализ: распределения оценок, активность пользователей
3. Обучается модель **SVD** (матричная факторизация, библиотека scikit-surprise) — она «сжимает» разреженную матрицу пользователь–фильм в латентные факторы
4. Данные делятся 80/20, качество оценивается по **RMSE**
5. Функция `get_recommendations(user_id, n)` возвращает топ-N ещё не просмотренных фильмов с наибольшим предсказанным рейтингом

## Результаты

- **RMSE на тестовой выборке: 0.88** (шкала оценок 1–5)
- Для пользователя генерируются персональные топ-рекомендации с названиями фильмов

## Технологии

Python · Pandas · NumPy · Matplotlib · Seaborn · scikit-surprise

## Установка и запуск

```bash
git clone https://github.com/DoctorGrass/movie-recommendation-system.git
cd movie-recommendation-system
pip install -r requirements.txt
# датасет MovieLens (ml-latest-small) положить в data/:
# ratings.csv, movies.csv
jupyter notebook notebooks/MovieRecommendationSystem.ipynb
```

## Структура проекта

```
├── notebooks/
│   └── MovieRecommendationSystem.ipynb   # EDA, обучение SVD, рекомендации
├── data/                                 # датасет MovieLens
└── requirements.txt
```

---
Автор: [Ульяна Салова](https://github.com/DoctorGrass)
