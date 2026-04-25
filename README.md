# Лабораторная работа 1: CV — Классификация клеток крови на малярию

## Описание

Бинарная классификация микроскопических изображений клеток крови: заражена малярией (Parasitized) или здорова (Uninfected).

Практическая задача — автоматизация диагностики малярии в условиях ограниченного доступа к врачам. Ручной просмотр мазков крови трудоёмок и подвержен ошибкам; CV-модель позволяет ускорить процесс и снизить нагрузку на медицинский персонал.

Датасет: [Cell Images for Detecting Malaria](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria) (~27 000 изображений, 2 класса, сбалансирован).

## Структура репозитория

```
.
├── malaria_lab1_local.ipynb   # основной ноутбук
└── README.md
```

## Требования

- Python 3.10+
- CUDA-совместимая GPU (опционально, без GPU обучение значительно медленнее)
- Аккаунт Kaggle с API-ключом (`kaggle.json`)

## Установка зависимостей

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install scikit-learn matplotlib seaborn pandas tqdm Pillow kaggle
```

## Скачивание датасета

Получи Kaggle API-ключ на [kaggle.com/settings](https://www.kaggle.com/settings) → API → Create New Token.

Помести `kaggle.json` в папку `~/.kaggle/`, затем выполни в терминале в папке с ноутбуком:

```bash
kaggle datasets download -d iarunava/cell-images-for-detecting-malaria -p ./malaria
unzip ./malaria/cell-images-for-detecting-malaria.zip -d ./malaria/
```

## Запуск

Открой `malaria_lab1_local.ipynb` в Jupyter и запусти все ячейки сверху вниз:

```bash
jupyter notebook malaria_lab1_local.ipynb
```

## Результаты

| Модель | Loss | Acc | Precision | Recall | F1 |
|---|---|---|---|---|---|
| ResNet-18 Base | 0.2719 | 0.8885 | 0.8813 | 0.8979 | 0.8895 |
| ViT-B/16 Base | 0.1050 | 0.9620 | 0.9565 | 0.9681 | **0.9623** |
| ResNet-18 Improved | 0.1145 | 0.9569 | 0.9720 | 0.9410 | 0.9562 |
| SimpleCNN Base | 0.1303 | 0.9594 | 0.9689 | 0.9492 | 0.9589 |
| SimpleCNN Improved | 0.1256 | 0.9601 | 0.9685 | 0.9511 | 0.9597 |

Лучшая модель по F1 — **ViT-B/16 Base**. Помимо наивысшего F1, модель демонстрирует наиболее благоприятный баланс Precision/Recall: Recall (0.968) превышает Precision (0.957), что критично для медицинской диагностики — модель реже пропускает заражённые клетки. Из 4134 тестовых примеров пропущено 66 заражённых клеток (3.2%) при 91 ложной тревоге.

## Метрики

Accuracy, Precision, Recall, F1-score, Confusion Matrix.

Приоритет отдаётся Recall — в медицинской задаче пропуск заражённой клетки критичнее ложной тревоги.

## Стек

Python 3, PyTorch, torchvision, scikit-learn, matplotlib, seaborn, PIL, tqdm
