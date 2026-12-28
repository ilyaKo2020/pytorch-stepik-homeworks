# pytorch-stepik-homeworks

Домашние задания по курсу «Введение в PyTorch» на Stepik.

## Структура

- [01-gd-momentum](./01-gd-momentum) — градиентный спуск и Momentum своими руками
- `02-autograd` — автоград, граф вычислений *(планируется)*
- `03-neural-net-mnist` — полносвязная сеть на MNIST *(планируется)*
- `04-cnn-cifar10` — свёрточная сеть на CIFAR-10 *(планируется)*
- `final-project` — итоговый проект *(планируется)*

## Описание домашек

### 01-gd-momentum

- **Quiz:** аналитический поиск минимума функции \(f(x) = x^2 - 30x + 1\).
- **Gradient Descent:** ручная реализация одномерного градиентного спуска с использованием `sympy` (`sp.diff`, `.subs`) для функции \(f(x) = x^3 - 3x^2 + 4\).
- **Визуализация:** построение графика функции, траектории шагов (красные точки) и найденного минимума (зелёная точка) через `matplotlib`.

Файл: [`01-gd-momentum/hw1_gd_momentum.ipynb`](./01-gd-momentum/hw1_gd_momentum.ipynb)

## Окружение

- Python 3.12
- PyTorch 2.x (CUDA 13.2 / CPU)
- Дополнительно для ноутбуков: `sympy`, `numpy`, `matplotlib`

```bash
python -m venv .venv
source .venv/Scripts/activate   # Windows Git Bash
pip install -r requirements.txt