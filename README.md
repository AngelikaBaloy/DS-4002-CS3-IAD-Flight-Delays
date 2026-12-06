# DS-4002-CS3-IAD-Flight-Delays

## Overview
This project builds a forecasting model to predict 2025 flight delays in minutes and 2025 daily proportions of delayed flights based on historical flight data from the Bureau of Transportation Statistics's "Detailed Statistics Departures" webpage (https://www.transtats.bts.gov/ontime/Departures.aspx). You will build two models to make flight delay predictions for Washington Dulles International Airport (IAD), trained on 2024 data: An Autoregressive Integrated Moving Average (ARIMA) and a Seasonal ARIMA. You will then evaluate each model's performance by evaluating their 2025 predictions against actual 2025 delays. 

## Software 
Python, Google Colab

## Hook and Rubric Documents
This case study is guided by two key documents:
* Hook.pdf introduces the topic, context, and motivation of the project; it also outlines the final deliverable
* Rubric.pdf explains the project's purpose and the tasks to be completed

Both documents should be referenced throughout the completion of the case study to ensure all requirements are met and to support a successful submission. 

## Supplemental Materials
* What Are Arima Models? (IBM) - Introduces ARIMA modeling, stationarity, seasonality, and ARIMA parameters. 
* Python ARIMA Tutorial 2026 (InfluxData) - Introduces how to conduct time series ARIMA forecasting in Python; provides a step-by-step guide for creating an ARIMA model, starting with necessary libraries.

## Documentation Map
* Data
  * IAD_2024_Combined.csv
  * IAD_2025_Combined.csv
  * README.md
* Scripts
  * 01_EDA&Cleaning.ipynb
  * 02_ARIMA_SARIMA.ipynb
* Supplemental Materials
  * Links.md [links to the original webpages for the following resources]
  * Python_ARIMA_Tutorial.pdf
  * What are ARIMA Models?_IBM.pdf
* CS_Hook.pdf
* CS_Rubric.pdf
* README.md
