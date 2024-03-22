# TODO
0. Прочитать, как устроен очень похожий продукт: 
https://habr.com/ru/companies/ozontech/articles/751544/
1. Посмотреть видос про бандитов: 
https://www.youtube.com/watch?v=Zgwfw3bzSmQ
2. Разобраться в доке: https://bayesianbandits.readthedocs.io/en/latest/notebooks/demo.html
3. Скачать через metabase csv export нужные данные и попробовать завести предсказания. Понять, насколько они быстрые / жадные до оперативы и насколько вообще нам подходят.




# Overview
"топики брокера" – у нас парсер который обновляет бд мемов

![](https://github.com/SUPERustam/ff-backend/assets/64551202/0567c6d2-042c-4b2b-b700-f4375a8efd48)

Примеры признаков. Стоимость мемов – может быть уникальна для каждого пользователя или быть еще одним признаком для сортировки.

![](https://github.com/SUPERustam/ff-backend/assets/64551202/23ad8abe-e731-4867-9d7f-93cc7f92e97a)


3 механизма выдачи мемов, которые работают вместе, чередуясь:
1) Стандартные алгоритмы 
У каждого мема есть “стоимость” для каждого пользователя – формула различных признаков с разными коэффициентами (подбираются со временем). По ней сортируем и выдаем мемы. Стек: sql

2) Выбор редакторов.
Топ мемов либо выбор редакторов, почти не зависит от пользователя. Можем в этой категории просто выдавать самые свежие и смешные мемы в каждой языковой категории – важно при холодном старте, регулярных выдачах или плохой ленты. Стек: sql

3) ML feed.
Самая сложная штука, которая настраивается долго. Автор использует HDFS для обмена большими данными, но для наших задач хватит одного mlflow. Стек: mlflow, python (+ml либы)

- Четко описать свое УТП, и прошить его в контент или на каждый экран в разных видах
- Убрать подальше все потери в виде непроверенного контента. Показывать его только кор пользователям


>https://habr.com/ru/companies/ozontech/articles/751544/

>https://t.me/c/2095814714/2389


# Metrics
Главные метрики:

- Продолжительность сессии, глубина пролистывания/выдачи мемов — на это ранжирование влияет напрямую.
- Автор ставит такие цели (пока не знаю насколько это реалистично для нас). DAU/MAU – 30/40%, Retention на следующий день – 50%, месяц – 55%

to read:
- https://www.adsmurai.com/en/articles/tiktok-metrics-to-analyze

Очень важно иметь A/B систему, которая является ключом для улучшения 1 и 3 механизма


# Main feed
https://github.com/ffmemes/ff-backend/blob/production/src/recommendations/candidates.py

# TopHot feed
Channels:
- Russian: https://t.me/fastfoodmemes
- English: https://t.me/fast_food_memes


### Холодной старт
Если коротко, то ТикТок:
1. Выбирает популярное в этом регионе и на этом языке: для нового пользователя надо показывать только проверенное
2. Первые 100-200 просмотров показывает популярное плюс замешивает шум
3. Эти тиктоки будут с музыкой: всегда всегда должно быть поддержано уникальные фичи (УТП) сервиса
4. После того как наберутся данные – врубает персонализацию, и уменьшает процент популярного

>https://t.me/c/2095814714/2389

# ML feed
- https://github.com/gorse-io/gorse

## Bayesian bandits

To learn:
- Explanation(text): https://readmedium.com/en/https:/towardsdatascience.com/multi-armed-bandits-thompson-sampling-algorithm-fea205cf31df + [video](https://www.youtube.com/watch?v=Zgwfw3bzSmQ)
- library: https://github.com/bayesianbandits/bayesianbandits + [docs](https://bayesianbandits.readthedocs.io/en/latest/notebooks/demo.html)
- Usefull links: https://github.com/bgalbraith/bandits?tab=readme-ov-file
- Try online bandits: https://learnforeverlearn.com/bandits/
- How to implement by popular libraries: https://readmedium.com/en/https:/towardsdatascience.com/bayesian-bandits-explained-simply-a5b43d9d5e38 + [kaggle notebook](https://www.kaggle.com/code/mlwhiz/bayesian-bandits/notebook?scriptVersionId=17478592)