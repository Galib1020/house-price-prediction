# House Price Prediction

California Housing dataset ব্যবহার করে বাড়ির দাম predict করার একটি Machine Learning প্রজেক্ট।

## ফলাফল

| মডেল | MAE | RMSE | R2 |
|---|---|---|---|
| Linear Regression | 0.533 | 0.746 | 0.576 |
| Random Forest | 0.328 | 0.505 | 0.805 |

## কী কী করা হয়েছে

- Data exploration ও correlation বিশ্লেষণ
- Baseline হিসেবে Linear Regression
- Random Forest দিয়ে মডেল উন্নত করা
- Feature importance বিশ্লেষণ
- Overfitting যাচাই

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## কীভাবে চালাবেন

Notebook টা Google Colab এ খুলে **Runtime → Run all** চালান।

## শিক্ষা

- সবসময় সহজ baseline মডেল দিয়ে শুরু করা উচিত
- Linear Regression এর coefficient দেখে feature এর গুরুত্ব বিচার করা বিভ্রান্তিকর হতে পারে
- Random Forest এ train ও test score এর ব্যবধান দেখে overfitting ধরা যায়
