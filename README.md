# HeatSim3D
Практика для НИРа
-------------------
Программный комплекс для математического моделирования теплопередачи в сплошных 
средах. Реализует явную конечно-разностную схему FTCS для решения трёхмерного 
уравнения теплопроводности Фурье–Кирхгофа на равномерной декартовой сетке. 
Поддерживает независимые граничные условия Дирихле на каждой из 6 граней области, 
выбор материала из библиотеки твёрдых тел и визуализацию результатов в виде 
тепловых карт, изолиний и профилей температуры.

Графики для отчёта
------------------
`report_plots.py` строит рисунки в «журнальном» стиле (белый фон, чёрные
линии, серая сетка, шрифт с засечками, подпись «Рисунок N — ... (а) ... (б)»):

```
python report_plots.py output --num 3.5 --fmt png pdf     # T(t) и профили T(x), T(y)
python report_plots.py --bench --threads 1 2 4 8 --nx 50 100 150 --num 3.7
                                                          # ускорение и эффективность OpenMP
```

Рисунки сохраняются в `output/report/` (или `bench/output/report/`).
В GUI то же самое делают кнопки «Графики для отчёта» и «Замер ускорения OpenMP».

`heat3d` принимает `--threads N` (число потоков OpenMP) и пишет `output/params.csv`.

Запуск
------
Готовая версия для Windows доступна в [релизе v2.0](https://github.com/KoDiK2005/HeatSim3D/releases/tag/v2.0):
скачайте `HeatSim3D.exe` и запустите его.

Для запуска из исходников на Windows установите зависимости и запустите GUI:

```bash
python -m pip install numpy pandas matplotlib
python gui.py
```

В Linux для сборки нужны `g++`, `python3-venv` и `python3-tk`. Скрипт соберёт
ядро и GUI в один файл:

```bash
./build_linux.sh
./dist/HeatSim3D
```

Linux и Windows
---------------
| | Linux | Windows |
|---|---|---|
| Расчётное ядро | `heat3d` | `heat3d.exe` |
| Сборка ядра | `./build_linux.sh engine` | `build_exe.bat` (MinGW g++) или Visual Studio с `/openmp`; из Linux — `./build_windows_cross.sh` |
| Сборка GUI в один файл | `./build_linux.sh` → `dist/HeatSim3D` | `build_exe.bat` → `dist\HeatSim3D.exe` |
| Запуск без сборки | `python3 gui.py` (нужен `python3-tk`) | `python gui.py` |

GUI сам выбирает ядро под текущую ОС. Обе сборки ядра готовы в репозитории
(`heat3d.exe` собран MinGW статически — DLL не нужны).

Тесты OpenMP-версии: `python -m pytest tests/integration/test_openmp.py -v`.
Отчёт о работе: [Отчёт_НИР_OpenMP.md](Отчёт_НИР_OpenMP.md).
