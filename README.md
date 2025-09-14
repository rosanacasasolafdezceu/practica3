import matplotlib.pyplot as plt
import numpy as np

TAREA = ['A', 'B','C','D','E','F','G','H','I','J','K']
MIN_INICIO_TAREA = [0, 0, 0, 20, 25, 55, 80, 110, 95, 95, 95]
DURACIONES = [15, 20, 10, 5, 30, 25, 15, 10, 20, 15, 25]

fig, ax = plt.subplots()

ax.set_yticks(np.arange(len(TAREA)))
ax.set_yticklabels(TAREA)

for i in range(len(TAREA)):
    start_date = MIN_INICIO_TAREA[i]
    end_date = start_date + DURACIONES[i]
    ax.barh(i, end_date - start_date, left=start_date, height=0.5, align='center')

min_date = min(MIN_INICIO_TAREA)
max_date = max(MIN_INICIO_TAREA) + max(DURACIONES)
ax.set_xlim(min_date, max_date)

ax.set_xlabel('minutos')
ax.set_ylabel('TAREA')
ax.set_title('Basic Gantt Chart')

plt.grid(True)
plt.show()
