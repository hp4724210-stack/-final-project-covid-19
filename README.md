<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,25:082f49,55:075985,80:0284c7,100:38bdf8&height=235&section=header&text=COVID-19%20DATA%20ANALYSIS&fontSize=39&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=GLOBAL%20TRENDS%20%7C%20COUNTRY%20COMPARISONS&descAlignY=60&descSize=16" width="100%" alt="Animated COVID-19 data analysis banner"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=18&duration=2500&pause=800&color=38BDF8&center=true&vCenter=true&repeat=true&width=780&height=50&lines=PYTHON+POWERED+COVID-19+ANALYSIS;DOWNLOAD+%E2%80%A2+PROCESS+%E2%80%A2+VISUALIZE;PANDAS+%7C+MATPLOTLIB+%7C+SEABORN;TURN+HISTORICAL+DATA+INTO+INSIGHTS" alt="Animated project tagline"/>

<br/>

<img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
<img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge" alt="Matplotlib"/>
<img src="https://img.shields.io/badge/Seaborn-Heatmaps-4C72B0?style=for-the-badge" alt="Seaborn"/>

<br/><br/>

**Analyze Global Trends · Compare Countries · Visualize Historical Data**

</div>

---

## 🌍 About The Project

**COVID-19 Data Analysis and Visualization** is a Python project that downloads historical global COVID-19 time-series CSV files and creates visual reports.

The program uses **Pandas** to load and aggregate the data, **Matplotlib** to create charts, and **Seaborn** to create a correlation heatmap.

When the required CSV files are not already present in the project folder, the script attempts to download them from the Johns Hopkins CSSE COVID-19 GitHub repository.

> **Data note:** This project visualizes historical reported data from its source files. Reported counts are not the same as a complete measure of infections, deaths, or recoveries. The script itself also warns that the recovery file may be incomplete for later dates.

## ✨ What The Program Does

| Feature | Description |
|---|---|
| 🌐 Automatic data download | Downloads confirmed, deaths, and recovered CSV files if they are missing |
| 📂 CSV loading | Loads the three datasets using Pandas |
| 🗓️ Date processing | Reads the time-series date columns and converts date labels for the global trend chart |
| 🌍 Global trend analysis | Calculates global cumulative confirmed cases, deaths, and recoveries |
| 🏆 Country comparison | Finds the 10 countries with the highest reported confirmed totals in the latest shared date column |
| ⚠️ Death comparison | Finds the 10 countries with the highest reported death totals in the latest shared date column |
| 🔥 Correlation analysis | Calculates and plots correlations between latest country-level confirmed, death, and recovery totals |
| 🖼️ Chart export | Saves all four charts as PNG files inside the `graphs/` folder |

## 📊 Visualization Gallery

The Python program creates **4 charts**. Run the script first; the generated images will be saved in the `graphs/` folder.

### 01 · Global COVID-19 Trends

Displays cumulative global confirmed cases, deaths, and recoveries over time.

<img src="graphs/global_trends.png" width="850" alt="Global COVID-19 confirmed cases, deaths and recoveries trend chart"/>

### 02 · Top 10 Countries by Confirmed Cases

Compares the 10 countries with the highest cumulative confirmed totals in the latest shared date column.

<img src="graphs/top_10_countries.png" width="850" alt="Top ten countries by reported confirmed cases"/>

### 03 · Top 10 Countries by Reported Deaths

Compares the 10 countries with the highest cumulative reported death totals in the latest shared date column.

<img src="graphs/top_10_deaths.png" width="850" alt="Top ten countries by reported deaths"/>

### 04 · Correlation Heatmap

Shows the correlations between latest country-level confirmed, deaths, and recovered totals. Correlation is descriptive and does **not** establish causation.

<img src="graphs/correlation_heatmap.png" width="720" alt="Correlation heatmap for latest country totals"/>

---

## 🧰 Technologies Used

<div align="center">

<img src="https://skillicons.dev/icons?i=python,vscode,git,github&theme=dark" alt="Python, VS Code, Git and GitHub"/>

</div>

| Library / Tool | Purpose in this project |
|---|---|
| Python | Main programming language |
| `pathlib` | Creates and manages project and graph paths |
| `urllib.request` | Downloads source CSV files |
| Pandas | Reads, groups, sums, and combines datasets |
| Matplotlib | Creates and saves charts |
| Seaborn | Creates the correlation heatmap |

## 📥 Data Sources

The script downloads these three time-series files from the **Johns Hopkins CSSE COVID-19 Data** GitHub repository:

| Local filename | Dataset |
|---|---|
| `confirmed.csv` | Global confirmed time-series data |
| `deaths.csv` | Global deaths time-series data |
| `recovered.csv` | Global recovered time-series data |

Source repository: [Johns Hopkins CSSE COVID-19 Data](https://github.com/CSSEGISandData/COVID-19)

Direct CSV sources used by the program:

- [Confirmed cases CSV](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_confirmed_global.csv)
- [Deaths CSV](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_global.csv)
- [Recovered CSV](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_recovered_global.csv)

The program downloads a file only if that filename does not already exist in the project folder. If you want to fetch a fresh copy, manage the existing CSV files yourself before running the script again.

## ⚙️ Installation & Setup

### 1. Install Python

Install Python from [python.org](https://www.python.org/downloads/).

### 2. Clone This Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` with your GitHub username and repository name.

### 3. Install Required Libraries

```bash
python -m pip install pandas matplotlib seaborn
```

`pathlib` and `urllib.request` are part of Python's standard library, so they do not need separate installation.

### 4. Run The Program

Save the Python code as `main.py`, then run:

```bash
python main.py
```

On some Windows installations, use:

```bash
py main.py
```

### 5. Check The Generated Charts

After the program finishes successfully, open the `graphs/` folder to view the PNG files.

---

## 📁 Project Structure

After the first successful run, the project folder will look like this:

```text
COVID-19-DATA-ANALYSIS/
│
├── main.py
├── README.md
│
├── confirmed.csv
├── deaths.csv
├── recovered.csv
│
└── graphs/
    ├── global_trends.png
    ├── top_10_countries.png
    ├── top_10_deaths.png
    └── correlation_heatmap.png
```

The three CSV files are downloaded automatically if they are missing. The `graphs/` directory is created by the script.

## 🔄 Program Workflow

```mermaid
flowchart TD
    A([Start Program]) --> B[Create graphs folder]
    B --> C{CSV files already exist?}
    C -->|No| D[Download missing CSV files]
    C -->|Yes| E[Load CSV datasets]
    D --> E
    E --> F[Validate date columns]
    F --> G[Calculate global totals]
    G --> H[Create global trend chart]
    F --> I[Find top 10 confirmed countries]
    I --> J[Create confirmed cases chart]
    F --> K[Find top 10 countries by deaths]
    K --> L[Create deaths chart]
    F --> M[Combine latest country totals]
    M --> N[Create correlation heatmap]
    H --> O[Save PNG charts in graphs]
    J --> O
    L --> O
    N --> O
    O --> P([Finish])
```

## 🧠 Important Analysis Notes

- The global trend chart sums the date columns across the rows in each CSV.
- Country-level totals are grouped by `Country/Region`, so rows for the same country are combined.
- The top-country charts use the last date column shared by all three datasets.
- The heatmap compares the latest country-level confirmed, death, and recovered totals.
- The heatmap represents correlation, not a causal relationship.
- The script uses cumulative reported counts from the source data.
- The recovery dataset may be incomplete for later dates; interpret recovery totals carefully.
- The program uses the files already present locally and does not automatically refresh them if they exist.

## 🚀 Possible Future Improvements

- [ ] Add command-line options to choose which charts to generate
- [ ] Add country-specific trend comparisons
- [ ] Add daily new-case calculations from cumulative totals
- [ ] Add interactive charts with Plotly
- [ ] Export analysis summaries to CSV or Excel
- [ ] Add a dashboard using Streamlit
- [ ] Add clearer handling for download failures and unavailable source files

---

<a href="https://drive.google.com/file/d/1VceAX31qd91MV74hi6l2B4vxZzhUE_Tl/view?usp=sharing" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/▶-Watch%20Demo%20Video-181717?style=for-the-badge&logo=github&logoColor=white" alt="Watch Demo Video" />
</a>

## 👨‍💻 Developer

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=25&duration=2600&pause=900&color=38BDF8&center=true&vCenter=true&repeat=true&width=620&height=55&lines=HARSHIL+PATEL;PYTHON+DEVELOPER;DATA+ANALYTICS+ENTHUSIAST;AI+%26+ML+LEARNER" alt="Animated developer name"/>

**Harshil Patel**

Python Developer · Data Analytics · AI & ML Enthusiast

<a href="https://github.com/YOUR_USERNAME">
  <img src="https://img.shields.io/badge/GitHub-Visit%20My%20Profile-181717?style=for-the-badge&logo=github" alt="GitHub profile"/>
</a>

</div>

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&duration=2400&pause=800&color=38BDF8&center=true&vCenter=true&repeat=true&width=650&height=45&lines=THANKS+FOR+VISITING;KEEP+LEARNING+AND+BUILDING;DATA+TELLS+A+STORY" alt="Animated thank you message"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,45:075985,100:020617&height=145&section=footer" width="100%" alt="Animated blue footer"/>

**COVID-19 DATA ANALYSIS & VISUALIZATION**

*Explore Data · Analyze Trends · Discover Insights*

</div>
# -final-project-covid-19
