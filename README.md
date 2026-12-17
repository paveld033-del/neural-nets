# neural-nets

Выполненные лабораторные работы по нейронным сетям. В ноутбуках сохранены результаты запуска, графики и выводы.

- [ЛР 02. Введение в нейронные сети](outputs/Ru_02_Intro_NN_HW.ipynb). Логические элементы, прямой проход и обратное распространение на NumPy.
- [ЛР 03. Первые сети Keras](outputs/Ru_NN_03_Keras_First_NN_HW.ipynb). Сравнение Random Forest и MLP на Pima Diabetes, классификация цифр MNIST.
- [ЛР 04. Свёрточные сети](outputs/Ru_NN_04_CIFAR10_First_CNN_HW.ipynb). Сравнение CNN и режимов аугментации на CIFAR‑10.

## Запуск

Используйте Python 3.12. Установите зависимости в окружении, из которого запускаете Jupyter.

```powershell
python -m pip install jupyterlab "tensorflow>=2.20,<2.22" numpy pandas matplotlib scikit-learn
python -m jupyterlab
```

Откройте нужный ноутбук в папке `outputs` и выполните все ячейки с чистого ядра. Pima Diabetes загружается через OpenML, а MNIST и CIFAR‑10 загружаются через Keras. Для первой загрузки данных нужен интернет. Полный прогон CIFAR‑10 на CPU занимает больше времени, чем остальные работы.
