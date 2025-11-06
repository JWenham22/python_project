# The Analysis

## 1. What are the most demanded skills for the top 3 most popular data roles?

To find the most demanded skills for the top 3 most popular data roles. I filtered out those positions by which ones were the most popular, and got the top 5 skills for these top 3 roles. This query highlights the most popular job titles and their top skills, showing which skills should pay attention to depending on the role I'm targeting.

View my notebook with detailed steps here: [2_Skill_Demand.ipynb](3_Project\2_Skill_Demand.ipynb)

### Visualize Data

```python

fig, ax = plt.subplots(len(job_titles), 1)

sns.set_theme(style='ticks')

for i, job_title in enumerate(job_titles):
    df_plot = df_skills_perc[df_skills_perc['job_title_short'] == job_title].head()
    sns.barplot(data=df_plot, x='skill_percent', y='job_skills', ax=ax[i], hue='skill_count', palette='dark:b_r')
    ax[i].set_ylabel(None)
    ax[i].set_xlabel(None)
    ax[i].set_title(job_title, fontsize=12, pad=10)
    ax[i].legend().set_visible(False)
    ax[i].set_xlim(0, 78)

    for n, v in enumerate(df_plot['skill_percent']):
        ax[i].text(v + 1, n, f'{v:.0f}%', va='center')

    if i != len(job_titles) - 1:
        ax[i].set_xticks([])

fig.suptitle('Likelihood of Skills Requested in US Job Postings', fontsize=15)
plt.tight_layout(h_pad=0.5)
plt.show()

```
### Results

![Visualization fo Top Skills for Data Jobs](3_Project\images\skills_percentage_plot.png)

### Insights

- Data Analyst roles are **business-oriented**. Core skills center on **SQL, Excel, and visualization (Tableau),** while **Python** is becoming an increasingly valuable differentiator.

- Data Engineer roles are **infrastructure-focused.** Strong command of **SQL + Python**, paired with **cloud or big-data technologies,** defines this career path.

- Data Scientists need **Python + SQL** as their base, with **R** useful for advanced statistical modeling. Visualization (Tableau) helps in storytelling and communicating insights.

## 2. How are in-demand skills trending for Data Analysts?

### Visualize Data

```python

df_plot = df_da_us_percent.iloc[:, :5]

sns.lineplot(data=df_plot, dashes=False, palette='tab10')
sns.set_theme(style='ticks')
sns.despine()

plt.title('Trending Top Skills for Data Analysts in the US')
plt.xlabel(2023)
plt.ylabel('Likelihood in Job Posting')
plt.legend(
    title='Skills',
    bbox_to_anchor=(1.02, 1), 
    loc='upper left',         
    borderaxespad=0,
    frameon=False  
)

from matplotlib.ticker import PercentFormatter
ax = plt.gca()
ax.yaxis.set_major_formatter(PercentFormatter(decimals=0))

plt.tight_layout()
plt.show()

```
### Reults

![Trending Top Skills for Data Analysts in the US](3_Project\images\skills_trends.png)

### Insights

- **SQL** is a *non-negotiable skill* for Data Analysts — it’s the backbone of day-to-day data work.

- **Excel** continues to be **indispensable for business analytics** and quick data manipulation.

- **Tableau** Visualization skills are key for **data storytelling and stakeholder communication.**

- **Python** is a **valuable complement** to SQL and Excel, enabling analysts to handle larger datasets and more complex tasks.

- **SAS** seems to be **fading in relevance**, with the industry moving toward open-source ecosystems.

## 3. How well do jobs and skills pay for Different Data Jobs?

### Salary Distributions of Data Jobs in the US

### Visualize Data

```python

sns.boxplot(data=df_us_data, x='salary_year_avg', y='job_title_short', order=job_order)
sns.set_theme(style='ticks')

plt.title('Salary Distributions of Data Jobs in the US')
plt.xlabel('Yearly Salary (USD)')
plt.ylabel('')
plt.xlim(0, 600000) 
ticks_x = plt.FuncFormatter(lambda y, pos: f'${int(y/1000)}K')
plt.gca().xaxis.set_major_formatter(ticks_x)
plt.show()

```

### Results

![Salary Disributions of Data jobs in the US](3_Project\images\salary_data.png)

### Insights

- Experience and specialization significantly boost earning potential in data careers, especially in engineering and science roles.

- Mid-level technical roles in data offer **flexible and scalable pay potential** depending on skill depth and domain.

- Analyst roles are **excellent entry points** into data careers but offer more modest pay ceilings compared to engineering or science tracks.

### Highest Paid Skills and Most In-Demand Skills

### Visualize Data

```python

fig, ax = plt.subplots(2, 1)  

sns.barplot(data=df_DA_top_pay, x='median', y=df_DA_top_pay.index, hue='median', ax=ax[0], palette='dark:b_r')
ax[0].legend().remove()
ax[0].set_title('Highest Paid Skills for Data Analysts in the US')
ax[0].set_ylabel('')
ax[0].set_xlabel('')
ax[0].xaxis.set_major_formatter(plt.FuncFormatter(lambda x, _: f'${int(x/1000)}K'))


sns.barplot(data=df_DA_skills, x='median', y=df_DA_skills.index, hue='median', ax=ax[1], palette='light:b')
ax[1].legend().remove()
ax[1].set_title('Most In-Demand Skills for Data Analysts in the US')
ax[1].set_ylabel('')
ax[1].set_xlabel('Median Salary (USD)')
ax[1].set_xlim(ax[0].get_xlim())
ax[1].xaxis.set_major_formatter(plt.FuncFormatter(lambda x, _: f'${int(x/1000)}K'))

sns.set_theme(style='ticks')
plt.tight_layout()
plt.show()

```

### Results

![The Highest Paid & Most In-Demand Skills for Data Analysts in the US](3_Project\images\skills_salary.png)

### Insights

- High-paying analyst roles often require **cross-functional expertise** — blending data analysis with **machine learning, software development, or cloud automation.**

- Employers value analysts who can **extract insights, visualize data, and communicate findings**, not just code — making **Python, SQL, and Tableau** the most essential baseline skills.

## 4. What're the most optimal skills to learn for Data Analytics?

### Visualize Data

```python

from adjustText import adjust_text

plt.scatter(df_da_skills_high_demand['skills_percent'], df_da_skills_high_demand['median_salary'])
plt.xlabel('Percent of Data Analyst Jobs')
plt.ylabel('Median Salary ($USD)')
plt.title('Most Optimal Skills for Data Analysts in the US')

ax = plt.gca()
ax.yaxis.set_major_formatter(plt.FuncFormatter(lambda y, pos: f'${int(y/1000)}K'))

texts = []
for i, txt in enumerate(df_da_skills_high_demand.index):
    texts.append(plt.text(df_da_skills_high_demand['skills_percent'].iloc[i], df_da_skills_high_demand['median_salary'].iloc[i], " " + txt))

adjust_text(texts, arrowprops=dict(arrowstyle='->', color='gray'))

plt.show()

```

### Results

![Most Optimal Skills and their Median Salary for Data Analysts](3_Project\images\optimal_skills.png)

### Insights

- **Python offers the highest median salary (~$98K)** and remains one of the most valuable technical skills for data analysts due to its versatility in automation, data analysis, and machine learning.

- **SQL is the most in-demand skill (~55% of job postings)** and a foundational requirement for nearly all analyst positions, though it offers slightly lower pay (~$91K).

- **Visualization tools like Tableau (~$93K) and Power BI (~$90K)** strike the best balance between strong demand and competitive salaries, making them essential for modern BI workflows.

- **Excel (~$84K)** continues to be widely used, especially for reporting and quick analysis, but its salary potential is lower compared to programming or BI tools.

- **R and SQL Server (~$93K)** remain strong in specific sectors (research, enterprise analytics) but have less widespread demand than Python or SQL.

- **Legacy or general office tools** like **SAS, PowerPoint, and Word** are less associated with high-paying data roles, indicating that focusing on **technical and visualization skills** provides better returns.

- **Optimal skill mix for data analysts:**
👉 *Python + SQL + Tableau/Power BI* — combining technical, querying, and visualization expertise leads to both **high demand** and **strong salary outcomes.**