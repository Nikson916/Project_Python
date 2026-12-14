# Введение
В этом проекте исследуется рынок труда аналитиков данных и его особенностей. Основной фокус сконцентрирован на изучении навыков необходимых для аналитиков данных, нахождении высокооплачиваемых и востребованных навыков, определения перспектив и карьерных возможностей.

В разделе [Основной Анализ](#основной-анализ) даны ответы на 4 [вопроса](#вопросы). Все решения сделаны в Visual Studio Code на языке программирования Python и приведены в соответствующих разделах с ответами на вопросы и продублированы в папках [Task_1](Task_1), [Task_2](Task_2) и т.д.

Источник данных [Hugging Face/Luke Barousse](https://huggingface.co/datasets/lukebarousse/data_jobs).

# Вопросы

1. Какие навыки наиболее востребованы для трёх самых популярных должностей в сфере аналитики данных?
2. Как меняется спрос на востребованные навыки для аналитиков данных?
3. Насколько хорошо оплачиваются вакансии и навыки аналитиков данных?
4. Какие навыки наиболее оптимальны для изучения аналитиками данных (поиск востребованных и высокооплачиваемых навыков)?

# Инструменты

1. Python - язык программирования, позволяющий анализировать данные. Также использовались следующие библиотеки:
   - Библиотека Pandas для анализа данных.
   - Библиотеки Matplotlib и Seaborn для визуализации данных
2. Jupyter Notebook - инструмент для запуска Python-скриптов
3. Visual Studio Code - инструмент для реализации скриптов

# Подготовка данных

Перед тем как приступить к анализу были сделаны следующие действия для подготовки данных:
1. Столбец с датами не в правильном формате. Скрипт ниже исправляет формат:

```python
df['job_posted_date'] = pd.to_datetime(df.job_posted_date)
```
2. Данные хранились в csv файле и столбец с скиллами указан в формате строка (str). В будущем необходимо будет разложить этот столбец, для этого необходимо перевести столбец в списки чтоб можно было работать с ним дальше. Скрипт ниже исправляет проблему:

```python
def clean_list(skill_list):
    if pd.notna(skill_list):
        return ast.literal_eval(skill_list)

df['job_skills'] = df['job_skills'].apply(clean_list)
```
3. В задаче будут рассматриваться только данные по США, соответственно с помощью скрипта ниже уберём ненужные данные:

```python
df_US_only = df[df['job_country'] == 'United States'].copy()
```

Теперь можно перейти к анализу.


# Основной Анализ

### 1. Наиболее востребованные навыки для трёх самых популярных должностей в сфере аналитики данных

Для нахождения трёх самых популярных вакансий в сфере аналитики данных я отфильтровал позиции по частоте повторений и оставил только топ 5 навыков. Запрос ниже выделяет только ключевые навыки для самых популярных должностей. На основе результата можно определить на какие навыки стоит сориентироваться при выборе направления обучения.

Полная детализация по данному вопросу здесь: [Task 1](Task_1/Task_1_(skill_demand).ipynb)

```python
fig, ax =plt.subplots(len(job_titles), 1)

sns.set_theme(style='ticks')

for i, job_title in enumerate(job_titles):
    df_plot = df_skills_percent[df_skills_percent['job_title_short'] == job_title].head(5)
    sns.barplot(data=df_plot, x='skill_percent', y='job_skills',ax=ax[i], hue='skill_count', palette='dark:b_r')
    ax[i].set_title(job_title)
    ax[i].set_xlabel('')
    ax[i].set_ylabel('')
    ax[i].get_legend().remove()
    ax[i].set_xlim(0, 78)

    for n, v in enumerate(df_plot['skill_percent']):
        ax[i].text(v+1, n, f'{v:.0f}%', va='center', fontsize=10)

    if i != len(job_titles)-1:
        ax[i].set_xticks([])

fig.suptitle('Likelihood of Skills Requested in US Job Postings', fontsize=15)
fig.tight_layout(h_pad=0.5)
plt.show()
```

*Топ 5 наиболее востребованных навыков для трёх должностей в сфере аналитики данных*

![Топ 5 наиболее востребованных навыков для трёх должностей в сфере аналитики данных](Task_1/Task_1_graph.png)

Выводы:
- SQL и Python являются самыми востребованными навыками среди всех трёх направлений аналитики данных;
- Инженеры данных больше полагаются на технические инструменты (AWS, Azure, Spark), в то время как аналитики данных и специалисты данных на инструменты управления и анализа данных (Excel, Tableau).



### 2. Наиболее востребованные навыки для специальности аналитик данных

В данном запросе я сгруппировал навыки по должности аналитика данных по месяцам. Ниже мы получили тренд по пяти самым востребованным навыкам.

Полная детализация по данному вопросу здесь: [Task 2](Task_2/Task_2_(skills_trend).ipynb)

```python
df_plot = df_DA_US_percent.iloc[:, :5]

sns.lineplot(data=df_plot, dashes=False, palette='tab10')
sns.set_theme(style='ticks')
sns.despine()

plt.title('Trending Top 5 Skills for Data Analysts in the US')
plt.ylabel('Likelihood in Job Postings')
plt.xlabel('2023')

from matplotlib.ticker import PercentFormatter
ax=plt.gca()
ax.yaxis.set_major_formatter(PercentFormatter(decimals=0))
ax.set_xlim(ax.get_xlim()[0], ax.get_xlim()[1] + 3.5)

plt.show()

```

*Топ 5 наиболее востребованных навыков для специальности аналитик данных*

![Топ 5 наиболее востребованных навыков для специальности аналитик данных](Task_2/Task_2_graph.png)

Вывод:
- SQL являлся самым востребованным навыком в течение 2023 года, хоть и потихоньку снижает свою востребованность;
- Excel второй по востребованности навык, сильно терял в популярности, но в самом конце года сильно вырос в спросе;
- Python и Tableau держались примерно на одном уровне в течение года.



### 3. Высокооплачиваемые навыки для аналитиков данных

Я отфильтровал данные только по аналитикам данных, разделив график на две части. В верхней части навыки с наивысшей заработной платой, а в нижней самые популярные навыки отсортированные по заработной плате.

Полная детализация по данному вопросу здесь: [Task 3](Task_3/Task_3_(salary_analysis).ipynb)

```python
fig, ax = plt.subplots(2,1)

sns.set_theme(style='ticks')

#df_DA_top_pay.plot(kind='barh', y='median', ax=ax[0], legend=False)
sns.barplot(data=df_DA_US_top_pay, x='median', y=df_DA_US_top_pay.index,ax=ax[0], hue='median', palette='dark:b_r')
ax[0].legend().remove()
ax[0].set_title('Top 10 Highest Paid Skill for Data Analyst')
ax[0].set_ylabel('')
ax[0].set_xlabel('')
ax[0].xaxis.set_major_formatter(plt.FuncFormatter(lambda x, pos: f'${int(x/1000)}K'))

sns.barplot(data=df_DA_US_top_skills, x='median', y=df_DA_US_top_skills.index,ax=ax[1], hue='median', palette='light:r')
ax[1].legend().remove()
#df_DA_median_pay.plot(kind='barh', y='median', ax=ax[1], legend=False)
ax[1].set_title('Top 10 Popular Skill for Data Analyst')
ax[1].set_ylabel('')
ax[1].set_xlabel('Median Salary ($USD)')
ax[1].xaxis.set_major_formatter(plt.FuncFormatter(lambda x, pos: f'${int(x/1000)}K'))
plt.xlim(0, 200000)

plt.tight_layout()
plt.show()
```

*Заработная плата топ 10 самых высокооплачиваемых навыков и топ 10 наиболее востребованных навыков для специальности аналитик данных*

![Заработная плата топ 10 самых высокооплачиваемых навыков и топ 10 наиболее востребованных навыков для специальности аналитик данных](Task_3/Task_3_graph.png)

Выводы:
- По верхнему графику видно, что специализированные технические навыки связаны с высокой заработной платой;
- Нижний график показывает высокую востребованность базовых навыков, хоть они и не могут предложить высокую заработную плату;
- В первую очередь аналитикам данных надо освоить базовые навыки, а потом рассмотреть развитие наборов навыков включающих в себя высокооплачиваемые технические навыки для карьерного развития.  


### 4. Оптимальные навыки для изучения аналитикам данных

Для определения наиболее оптимальных навыков был рассчитан процент востребованности навыков и медианная заработная плата для навыков. Также на графике были выделены к какому типу относятся те или иные навыки (программирование, облачные технологии и т.д.)

Полная детализация по данному вопросу здесь: [Task 4](Task_4/Task_4_(optimal_skills).ipynb)

```python
sns.scatterplot(
    data=df_plot,
    x='skill_percent',
    y='median_salary',
    hue='technology'
)
sns.set_theme(style='ticks')
sns.despine()

texts = []

for i, txt in enumerate(df_DA_skills_high_demand.index):
    texts.append(plt.text(df_DA_skills_high_demand['skill_percent'].iloc[i], df_DA_skills_high_demand['median_salary'].iloc[i], txt))

adjust_text(texts, expand=(2, 2), arrowprops=dict(arrowstyle='->', color='r', lw=1))

ax = plt.gca()
ax.yaxis.set_major_formatter(plt.FuncFormatter(lambda y, pos: f'${int(y/1000)}K'))
ax.xaxis.set_major_formatter(PercentFormatter(decimals=0))
ax.set_ylim(75000, 105000)
ax.set_xlim(0, 80)

plt.xlabel('Percent of Data Analyst Jobs')
plt.ylabel('Median Yearly Salary')
plt.title('Most Optimal Skills for Data Analyst in the US')
plt.tight_layout()

plt.show()
```

*Оптимальные навыки для изучения аналитикам данных*

![Оптимальные навыки для изучения аналитикам данных](Task_4/Task_4_graph.png)

Выводы:
- Навыки связанные с программированием показывают достаточно высокую заработную плату (python, sql, r, go)
- Инструменты аналитики (excel, tableau, power bi), достаточно широко распространены и показывают неплохую заработную плату.

### Выводы

Выполняя данный проект я пришёл к следующим выводам:
- Существует корреляция между спросом и зарплатами у определённых навыков;
- У навыков есть тренд, по которому можно отслеживать смену тенденций. Отслеживание этих тенденция может помочь с карьерным ростом в сфере аналитики данных;
- Понимание какие навыки являются востребованными и хорошо оплачиваемыми может помочь аналитикам данных в растановке приоритетов при обучении.

В ходе выполнения данного проекта я углубил своё понимание в рынке труда сферы аналитики данных. Также я усовершенствовал свои навыки в Python, особенно в области обработки данных и их визуализации.


