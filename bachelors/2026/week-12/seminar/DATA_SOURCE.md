# California Housing: источник и загрузка

Источник: [StatLib](https://lib.stat.cmu.edu/datasets/houses.zip), R. Kelley Pace, Ronald Barry (1997), *Sparse Spatial Autoregressions*, Statistics & Probability Letters 33, 291–297. Данные переписи США 1990 года, 20 640 групп переписных блоков Калифорнии. [Описание в sklearn](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html).

В окружении семинара выполните `fetch_california_housing(as_frame=True)` заранее. Первый вызов скачивает данные; следующие используют локальный кэш. Если источник недоступен, но сохранён официальный [cal_housing.tgz](https://ndownloader.figshare.com/files/5976036), используйте [prepare_offline_data.py из семинара 11](https://github.com/YuZinyakoff/classic-ml-course/blob/main/bachelors/2026/week-11/seminar/prepare_offline_data.py):

```bash
python prepare_offline_data.py /path/to/cal_housing.tgz
```

Скрипт проверяет SHA-256 `aaa5c9a6afe2225cc2aed2723682ae403280c4a3695a2ddda4ffb5d8215ea681`. Он рассчитан на формат кэша sklearn 1.x и проверялся в предыдущую неделю с 1.8.0. Существующий кэш не перезаписывается.

Исходный архив и кэш в комплект не входят; права на самостоятельную перепубликацию исходной таблицы не установлены. Разбиение: 60/20/20, seed 42 и 43, RMSE в единицах 100 тыс. долларов. Test используется только в финальном разделе после фиксации конфигураций.
