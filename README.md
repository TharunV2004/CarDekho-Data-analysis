# CarDekho Data Analysis

## 📊 Project Overview

This project performs exploratory data analysis (EDA) on a CarDekho used-car dataset.

The analysis focuses on understanding the structure of the dataset, examining car prices and usage information, checking data quality, and exploring patterns across different car characteristics such as fuel type and car name.

## 📁 Dataset

The dataset contains information about used cars, including:

- Car Name
- Year
- Selling Price
- Present Price
- Kilometers Driven
- Fuel Type
- Seller Type
- Transmission
- Owner

The dataset contains **301 records and 9 columns**.

## 🔍 Analysis Performed

The project includes the following analysis:

- Loaded the dataset using Pandas
- Viewed the first few records
- Generated descriptive statistics
- Examined dataset structure and data types
- Checked for missing values
- Analyzed car-name frequency
- Analyzed fuel-type distribution
- Created visualizations for fuel-type distribution
- Created a bar chart for fuel-type counts

## 📈 Dataset Insights

Some observations from the analysis:

- Petrol vehicles are the most common fuel type in the dataset.
- Diesel vehicles represent the second-largest fuel category.
- CNG vehicles are present in much smaller numbers.
- The dataset contains a wide range of vehicle selling prices and present prices.
- Most records have zero previous owners, while a small number of vehicles have multiple owners.
- The dataset contains both cars and motorcycles.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📊 Visualizations

### Fuel Type Distribution

The dataset contains three fuel types: Petrol, Diesel, and CNG.

- Petrol: 239 vehicles
- Diesel: 60 vehicles
- CNG: 2 vehicles

#### Fuel Type Distribution — Pie Chart

<img width="468" height="461" alt="image" src="https://github.com/user-attachments/assets/fec9f364-e4e6-4613-9e07-173aa08d6648" />


#### Fuel Type Count — Bar Chart

<img width="510" height="452" alt="image" src="https://github.com/user-attachments/assets/e92d0896-26ee-4c60-86d5-0d867c4445bd" />


These visualizations show that Petrol vehicles make up the majority of the dataset, followed by Diesel vehicles, while CNG vehicles represent only a small portion of the data.

## 📂 Project Structure

```text
CarDekho-Data-analysis/
│
├── cardekho.ipynb
├── Car_Dekho_Data.csv
└── README.md
