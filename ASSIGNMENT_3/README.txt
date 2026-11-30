DA5301W – ASSIGNMENT 3
Exploratory Data Analysis: In-Class and Take-Home Assignments


1. INTRODUCTION AND OBJECTIVE

This assignment covers exploratory data analysis (EDA) on two datasets. The In-Class assignment is based on the Census Income dataset, while the Take-Home assignment uses the Ames Housing dataset. Both parts were completed in Python using Jupyter notebooks in Visual Studio Code (VS Code).

The main objective was to examine each dataset systematically before drawing conclusions. The workflow included loading and inspecting the data, carrying out the required cleaning, analysing missing values, selecting suitable imputation methods, and studying individual variables and relationships between variables. Standardisation and Principal Component Analysis (PCA) were then used to examine the numerical features in a reduced-dimensional representation.

Three dataframes were maintained during preprocessing: the original dataframe (`df_raw`), the cleaned dataframe (`df_clean`), and the imputed dataframe (`df_imputed`). Keeping these stages separate made it possible to compare the data before and after preprocessing, while ensuring that the original data remained unchanged.


2. TOOLS USED AND METHODOLOGY

Python was used in VS Code with the Jupyter extension. Pandas was used for loading, cleaning, grouping and analysing the data. NumPy supported numerical operations, while Matplotlib and Seaborn were used to create visualisations. Scikit-learn was used for standardisation and PCA.

The dataframe specified in the assignment instructions was used for each exercise. The required answer variable names and print statements were retained because the instructions specified that the answers would be checked using those variables. Numerical answers were rounded to four decimal places wherever required. Titles and axis labels were added to the plots to make the results easier to interpret.


PART A – IN-CLASS ASSIGNMENT: CENSUS INCOME DATASET

The Census Income dataset contains one record for each person, with details such as age, workclass, education, marital status, occupation, relationship, hours worked per week and income category. The target income field indicates whether a person earns more than $50K per year. The CSV file does not contain a header row, and missing entries are represented by a question mark (`?`). These characteristics were taken into account during data loading and cleaning.

Exercise 1 – Loading and cleaning the data

The CSV file was loaded into `df_raw` using `header=None`, with the column names supplied in the notebook. The original dataframe was kept unchanged, and a separate copy named `df_clean` was created for the cleaning operations.

Leading and trailing spaces were removed from text columns because extra spaces can cause the same category to be treated as two different values. Each `?` entry was replaced with `NaN` so that Pandas could recognise it as a missing value. Object columns containing numeric values stored as text were identified and converted to numeric data types. This conversion was necessary for calculations such as averages, correlations and PCA. Duplicate rows were then removed while retaining the first occurrence.

The number of duplicate rows removed was calculated, and the requested relationship and capital-gain counts were checked. Missing values were not filled in during this exercise because the next exercise specifically required a comparison of different imputation methods.

Exercise 2 – Missing value analysis and imputation

The cleaned dataframe (`df_clean`) was examined to determine whether missing values were associated with the income category. For every column containing missing entries, the proportion of affected rows belonging to the above-$50K income group was calculated. These proportions were compared with the overall proportion of people earning above $50K. This comparison provided an indication of whether rows with missing values had a different income composition from the dataset as a whole.

For the categorical `workclass` column, the most frequent category was identified. The proportion of people earning above $50K in that category was compared before and after the missing workclass entries were filled with the most frequent category. This comparison illustrated how mode imputation could change the apparent composition of a category.

For the numerical `age` column, five approaches were compared: filling missing ages with the overall mean, the overall median, or the median age within groups having the same sex, education or marital status. For each approach, the difference between the average age of the above-$50K group and the average age of the at-or-below-$50K group was calculated. Each result was compared with the corresponding difference calculated from the available original age values. The method producing the closest difference was selected for the subsequent imputation step.

After the comparison, `df_imputed` was created as a copy of `df_clean`. Missing categorical values were filled with `Unknown`, as required by the question, rather than replacing all categories with their mode. Missing numerical values were filled using the selected age-imputation approach. For a group-based method, the median within the selected groups was used, with the overall median serving as a fallback when a group did not have a usable median. This produced a dataset suitable for the remaining exercises without changing `df_clean`.

Exercise 3 – Single-variable analysis

The imputed dataframe (`df_imputed`) was used for the remaining analysis. The categorical columns were examined, and the proportion represented by the most common category was calculated for each column. This helped identify columns in which one category occurred much more frequently than the others.

A bar chart was used to show the number of people in each marital-status category. A histogram of age was also plotted to examine the age distribution and identify where most observations were concentrated. These plots provided an initial view of individual variables before relationships between variables were studied. Titles and axis labels were included to make the figures clear.

Exercise 4 – Multi-variable analysis

The association between income, occupation, education and numerical variables was examined. The records were grouped by occupation, and the fraction of people in each occupation whose income was above $50K was calculated. These fractions were displayed in a bar chart. Using fractions rather than only raw counts made it easier to compare occupations with different numbers of people.

A cross-tabulation was then created between education level and income category. The education categories were ordered using `education_num`, and the counts were displayed in a stacked bar chart. This made it possible to compare the number of people in the two income groups across education levels.

The numerical columns were selected and their pairwise correlation matrix was calculated. The matrix was displayed as a heatmap, where colour represents the strength and direction of the linear relationship. The resulting correlations were mostly weak. Some relationships, such as the one between `education_num` and `hours_per_week`, were more noticeable, while `fnlwgt` and the capital gain/loss variables had weak relationships with most other numerical variables. The diagonal entries were equal to 1 because each variable is perfectly correlated with itself.

Exercise 5 – Standardisation and PCA

For the final In-Class exercise, the numerical columns from `df_imputed` were selected and standardised using `StandardScaler`. Standardisation places variables on a comparable scale by centring them and scaling their variation. This step is important because variables such as age, hours per week and capital gain can have very different numerical ranges. Without standardisation, variables with larger scales could dominate PCA.

Boxplots of the numerical variables were generated before and after standardisation to compare their scales. PCA was applied twice: once to the numerical data before standardisation and once to the standardised data. The first two principal-component scores were plotted, with the two income categories distinguished using different colours. This provided a visual comparison of the observations before and after scaling.

PC1 was interpreted as the direction capturing the largest amount of variation in the numerical features. PC2 captured the next largest amount of variation and was orthogonal to PC1. The component loadings indicated how strongly each original variable contributed to each component. A larger absolute loading represented a stronger contribution to that component.


PART B – TAKE-HOME ASSIGNMENT: AMES HOUSING DATASET

The Ames Housing dataset contains information about houses sold in Ames, Iowa. It includes property characteristics such as neighbourhood, lot size, living area, construction year, garage details, quality ratings and sale price. The analysis focused on understanding which features were related to sale price and how the numerical features could be prepared for further analysis.

Exercise 1 – Initial inspection and data cleaning

The file `ames_housing.csv` was loaded into `df_raw` using Pandas' default CSV-reading settings. The original column names were retained for the initial questions, as required. A separate dataframe named `df_clean` was then created so that the original data remained unchanged.

The `Order` and `PID` columns were removed because they are identifiers and do not describe the physical characteristics of a house. The remaining column names were converted to lowercase, and spaces and forward slashes were replaced with underscores. This provided a consistent naming convention and made the columns easier to reference in Python. For example, `Year Remod/Add` became `year_remod_add`, and `SalePrice` became `saleprice`.

The garage year information was then checked. Where `garage_yr_blt` was later than the sale year, it was corrected using that house's `year_remod_add`, following the assignment instruction. Houses with `gr_liv_area` greater than 4000 were also removed, as recommended by the dataset author. Missing values were not imputed at this stage. Columns in which a missing value represented the absence of a feature, such as the absence of a fireplace or garage, were identified for appropriate treatment in Exercise 2.

Exercise 2 – Missing value treatment

The missing values in `df_clean` were examined first. For the categorical `fireplace_qu` column, the most frequent fireplace-quality grade was identified, and the effect of filling missing values with that grade was considered. The proportion of houses in the most frequent grade was compared before and after imputation to understand how this replacement affected the category distribution.

For the numerical `lot_frontage` column, five estimation methods were compared: the overall mean, the overall median, and the median grouped by neighbourhood, lot configuration or house subclass. These methods were evaluated using rows where lot frontage was already known. For each row, an estimate was generated using the relevant method and compared with its known value. The mean absolute error (MAE) was used to compare the estimates, and the method with the lowest error was selected. Where a group did not have a usable value, the overall median was used as a fallback.

The imputed dataframe (`df_imputed`) was then created from `df_clean`. For columns where a missing value indicated that a feature was absent, `None` was used. Other categorical columns were filled with their most frequent category. The `lot_frontage` column was filled using the selected method, and missing `garage_yr_blt` values were filled using `year_built`. Remaining numerical missing values were filled with zero, as directed in the assignment. The resulting missing-value count and the requested summary values were checked to confirm the imputation step.

Exercise 3 – Single-variable analysis

The distribution of `saleprice` was studied by calculating its skewness. Skewness was also calculated after applying the natural logarithm to sale price. Histograms of the original sale price and the log-transformed sale price were plotted side by side. This comparison helped assess whether the logarithmic transformation reduced right skewness and produced a more balanced distribution.

A bar chart was used to show the number of houses in each neighbourhood and examine how the observations were distributed geographically. Columns in which a single value accounted for more than 95 percent of the observations were also identified. Such columns have very little variation and may provide limited information for analysis.

Boxplots were generated to compare the numerical features before and after standardisation. The `saleprice` column was excluded from this comparison because the exercise focused on the predictor features. The before-and-after plots illustrated why scaling is useful when numerical columns have very different units and ranges.

Exercise 4 – Multi-variable analysis

The relationship between numerical house features and `saleprice` was examined. Correlations between sale price and the other numerical columns were calculated and sorted by their absolute values. The five features most strongly associated with sale price were identified. Absolute correlation was used to rank the strength of the relationship, while the heatmap retained the positive or negative direction.

A heatmap was created using sale price and its ten most strongly correlated numerical features. This made it possible to examine both the relationship of each feature with sale price and the relationships among the selected features themselves. The results indicated that overall quality and variables related to house size had relatively strong associations with sale price. Some of these predictors were also correlated with one another, suggesting possible multicollinearity.

The data was also grouped by neighbourhood, and the median sale price for each neighbourhood was plotted. The median was selected because it is less affected by unusually high or low sale prices than the mean. Highly correlated predictor pairs were identified by checking pairs of numerical features and selecting those with an absolute correlation above 0.75.

For an additional neighbourhood comparison, price per square foot was calculated by dividing sale price by above-ground living area. The median price per square foot was then calculated for each neighbourhood. To avoid drawing conclusions from neighbourhoods with very few houses, only neighbourhoods with at least 20 observations were considered, and the three highest median values among them were identified.

Exercise 5 – Feature engineering and PCA

Two additional features were created from existing columns. The first feature, `total_sf`, was calculated as the sum of basement area, first-floor area and second-floor area. The second feature, `house_age`, was calculated as the sale year minus the year the house was built. The correlation of both new features with sale price was calculated to examine their association with the target variable.

The skewness of the numerical predictor features was then checked, excluding `saleprice`. For features with skewness greater than 1, the `log1p` transformation was applied. The absolute correlation with sale price was compared before and after transformation, and the three transformations producing the greatest increase in absolute correlation were selected according to the calculation in the notebook.

For PCA, all numerical predictor columns were used, while `saleprice` was excluded from the PCA input. The predictors were standardised, and a two-component PCA representation was compared before and after standardisation. In the scatter plots, the median sale price was used to divide houses into two groups: houses at or below the median and houses above the median. This allowed the distribution of the two groups in the first two principal components to be examined.

The loadings of PC1 and PC2 were examined to identify the features contributing most strongly to each component. Features with the largest absolute loadings had the greatest influence on the corresponding component. The cumulative explained variance was also calculated, and the number of principal components required to account for at least 95 percent of the total variance was determined.

For the final comparison, two ways of representing the numerical predictors were evaluated: feature selection based on correlation with sale price while removing one feature from highly correlated pairs, and the use of PCA scores. The two approaches were compared using the R-squared value from a least-squares linear fit for both three-feature and ten-feature cases. This provided a consistent basis for comparing the amount of variation in sale price explained by each representation.


3. OVERALL OBSERVATIONS AND LEARNING OUTCOMES

The analysis of the two datasets demonstrated that data-cleaning steps depend on the meaning of the columns. In the Census dataset, a question mark represented a missing entry, whereas in the Housing dataset some missing values represented the absence of a feature. Therefore, a single imputation rule could not be applied to every column.

The exercises also demonstrated the importance of comparing imputation methods before selecting one. Filling missing values can affect summary statistics and relationships in the data. Group-based medians can preserve some differences between groups, whereas a single overall mean or median treats all observations in the same way.

The visualisations helped reveal patterns that were not immediately apparent from summary tables alone. Histograms provided insight into distributions, bar charts supported comparisons between categories, boxplots showed differences in scale and spread, and heatmaps made correlations easier to inspect. It was also important to recognise that correlation does not necessarily mean that one feature causes a change in another feature.

The PCA exercises demonstrated why standardisation is important when features have different scales. PCA combines information from multiple numerical columns into principal components. The loadings help explain which original features contribute to those components, while explained variance indicates how much information is retained when fewer components are used.

Overall, the assignment provided practical experience in carrying out a complete EDA workflow, including loading data, cleaning it, handling missing values, visualising distributions, analysing relationships, engineering features and applying PCA. It also provided practical experience with Pandas, Matplotlib and scikit-learn for data analysis in Python.


4. EXECUTION PROCEDURE IN VISUAL STUDIO CODE

1. The assignment ZIP file was extracted, with `ASSIGNMENT_3` retained as the main folder name.
2. Visual Studio Code was opened, and **File > Open Folder** was selected. The complete `ASSIGNMENT_3` folder was opened so that the relative paths to the datasets would work correctly.
3. The Python and Jupyter extensions were checked to ensure that they were installed and enabled in VS Code.
4. **Terminal > New Terminal** was selected, and the terminal working directory was checked to confirm that it was the `ASSIGNMENT_3` folder.
5. The required Python packages were installed using the following command:

       python -m pip install -r requirements.txt

   The package is installed using the name `scikit-learn`; within Python code, it is imported using the module name `sklearn`.
6. The notebook `InClass/src/eda_inclass.ipynb` was opened, and the Python kernel associated with the environment containing the required libraries was selected.
7. The notebook cells were executed sequentially, and the printed results and plots were reviewed after each relevant section. The Census dataset was kept in `InClass/data/`, and the notebook used the relative path `../data/census_income.csv`.
8. The same procedure was followed for `TakeHome/src/eda_takehome.ipynb`. The Ames Housing dataset was kept in `TakeHome/data/`, and the notebook used the relative path `../data/ames_housing.csv`.
9. After each notebook was completed, **Kernel > Restart & Run All** was used to check that all cells executed successfully from the beginning and in the correct order.
10. The required output variables were checked, along with the displayed plots and execution status. The notebooks, datasets and dependency files were retained in the specified folder structure.

If an import error occurs, the first step is to check that VS Code is using the same Python environment in which the packages were installed. If necessary, the packages can be installed in the active notebook kernel using:

       %pip install numpy pandas matplotlib seaborn scikit-learn scipy

The kernel should then be restarted, and the notebook should be executed again.


5. ASSIGNMENT FOLDER STRUCTURE

ASSIGNMENT_3/
|
|-- requirements.txt
|-- environment.yml
|-- README.txt
|
|-- InClass/
|   |-- data/
|   |   `-- census_income.csv
|   `-- src/
|       `-- eda_inclass.ipynb
|
`-- TakeHome/
    |-- data/
    |   `-- ames_housing.csv
    `-- src/
        `-- eda_takehome.ipynb


6. CONCLUSION

Both parts of Assignment 3 provided an opportunity to apply the main stages of exploratory data analysis in a practical setting. The In-Class work focused on understanding the Census Income data and comparing income groups, while the Take-Home work focused on understanding house characteristics and their relationship with sale price. Completing the exercises in sequence demonstrated how data cleaning and imputation affect the analysis that follows. Practical experience was also gained with visualisation, feature engineering, standardisation and PCA using Python in VS Code.
