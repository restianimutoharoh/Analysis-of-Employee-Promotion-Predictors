# **Analysis of Employee Promotion Predictors: Identifying Performance Factors and Readiness to Support Meritocracy** 


## Executive Summary 

### *Problem Statements* 

The company faces uncertainty and inefficiency in the promotion process, which has the potential to hinder the retention and development of top talent. The low overall promotion rate (8.52%) indicates a high level of selectivity, but the distinguishing criteria used are not transparent.

### *Key Findings* 

*This analysis identifies three non-seniority factors that critically determine promotion opportunities:* 
* Performance & Readiness are the Keys to Success: Performance Rating: A rating of 5 is the strongest predictor of promotion (16.79% Promotion Rate), showing a significant gap from a rating of 4 (7.94%). Training Score: Promoted employees have a significantly higher average Training Score (71.4) than those who are not promoted (62.8). An increase in score to ≥ 96 almost guarantees promotion. Awards: Promoted employees win ~ 8.5 times more awards, indicating exceptional performance.

### *Actionable Recommendations:* 

*To improve transparency, retention, and talent identification efficiency (as demonstrated by the Potential Candidate Promotion Rate, which rose dramatically to 21.02% when high performance criteria were applied):*

* **Standardize Promotion Gateways Based on Readiness:**
  * **Set Automatic Thresholds:** Make Average Training Scores ≥ 72 (as a minimum) and targets ≥ 96 (as an automatic trigger) mandatory and transparent criteria.
  * **4-Star Program:** Focus development resources on Rating 4 employees to achieve Rating 5, bridging the significant gap that currently hinders them.
* **Audit and Develop Alternative Career Paths:**
  * **Address Functional Bottlenecks:** Conduct career path audits in HR and Legal. Introduce non-managerial paths (Principal Expert or Senior Counsel) to provide equal recognition and rewards, addressing low promotion rates.
  * **Senior Retention:** Create a Mentor/Coach Scheme for employees ≥ 41 years old to leverage their expertise, reducing the risk of demotivation due to slow structural promotions.
* **Leverage Data for Recruitment (D&I):** Use data showing that promotions are merit-based and gender-equal as a key selling point in recruitment efforts to attract high-quality female talent to technical positions.

## Introduction

### *Data Source* 

* Employee Data (Human Capital) 

### *Problem Statement* 

* The company's low promotion rate (8.52%) and non-transparent promotion criteria have the potential to hinder the retention of top talent and impede career growth.

### *Goals Project* 

* Identify the most significant performance, readiness, and demographic factors that predict promotion.
* Measure the promotion potential of highly qualified candidates (Rating  ≥ 4.4, Training Score ≥ 70).
* Provide actionable business recommendations to HR to create merit-based career paths.

### *Tools Used* 

* SQL (Google BigQuery), Google Sheets (for data cleaning), Looker Studio (Visualization/Dashboard).


## Data Preparation & Cleaning 

### *Data Impor* 

* Load the initial dataset into Google Sheets for basic cleaning and into BigQuery for large-scale processing. 

### *Data Outlier* 

* Performing Outlier analysis on numeric variables (Age, length_of_service, avg_training_score) using Box Plot.

### *Outlier Handling* 

* Apply the capping method to values outside the IQR (Interquartile Range) or ensure that outliers do not affect the calculation of aggregate metrics. 

### *Data Transformation* 

* Age Grouping: Convert the Age variable into Range_Age (20-30 years old, 31-40 years old, etc.) for categorical analysis. 

### *Derivative Metric Creation* 

* Create an is_promoted column (0 or 1) as the target variable for all analyses. 

##  Exploratory Data Analysis (EDA) 

*This stage focuses on calculating promotion rate metrics per group.* 

### *Overall Promotion Rate*

* Overall Promotion Rate: 8.52% (4,668 out of 54,808 employees)

### *Comparison of Numeric Variables* 

* Training Score (71.4 vs 62.8) and Awards Won (approximately 8.5 times higher) are the main differentiators. Length of Service is not a significant factor.

### *Rank-Based Promotion Rate* 

* Rank 5: 16.79% (Highest Promotion Rate). Rank 4: 7.94% (Promotion bottleneck). 

### *Potential Candidate Promotion Rate* 

* Potential Candidate Promotion Opportunities (Rating  ≥ 4 & Training Score ≥ 70): 21.02%.

### *Promotion Rates by Department* 

* Highest: Technology (10.76%). Lowest: Legal (5.10%) and HR (5.62%).

### *Promotion Level based on Age Range* 

* Peak Promotion: 31-40 years old (9.11%). Decline after age 40.

### *Promotion Rates by Gender* 

* The promotion rate for women (8.99%) is slightly higher than that for men (8.32%). 


## Demographics: Gender 

![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Demographics_Gender_Query.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Demographics_%20Gender_Results.png?raw=true)  


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Demographics%20Gender.png?raw=true)  


### *Insight* 

* **No Clear Negative Bias:** Contrary to what one might intuitively expect from the population imbalance (Men 68.6% vs. Women 31.4%), the Promotion Rate for Women (8.99%) is actually slightly higher than the Promotion Rate for Men (8.32%), and also slightly above the company average (8.52%).
* **Recruitment Focus:** Although promotion opportunities are relatively equal, the company should focus on increasing the representation of women in the total workforce (currently only 31.4%). The favorable promotion opportunities for women (8.99%) can be used as a selling point in recruitment efforts to attract more female talent.
* **Equality Conclusion:** This analysis concludes that there is no significant and systematic gender discrimination in the promotion process based on the available data. Promotion decisions do not appear to be driven by gender, but rather by performance factors (Ratings, Training Scores).

### *Business Recommendations* 

* **Use Promotion Data as a Selling Point for D&I Action:** Promote these results (Women's Promotion Rate $\ge$ Men) in company recruitment materials. Goal: Attract more qualified female talent, especially to departments with high promotion rates (Technology and Analytics), as the company can demonstrate that promotions are based on merit rather than gender.
* **Monitor Gaps in Senior Positions Action:** Conduct further analysis (if data is available) to ensure that this promotion equality applies not only at the entry level, but also at the managerial and senior levels.Objective: Avoid a leaky pipeline (where women drop out of the leadership track).


## Demographics: Range Age 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Demographics_Range%20Age_Query.png?raw=true)  


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Demographics_%20Range%20Age_Results.png?raw=true)  


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Demographics%20Range%20Age.png?raw=true) 


### *Insight* 

* **Mid-Career Focus:** Promotion opportunities peak between the ages of 31 and 40. This is the optimal period for companies to invest in and grow their employees' careers.
* **Senior Retention Issues:** A decline in opportunities after the age of 40 (especially after 50) can lead to demotivation and the potential loss of valuable senior talent.


### *Business Recommendations* 

* **Senior Mentor Scheme:** Create a formal program in which talents aged 41 years and above are positioned as Mentors and Coaches. Provide compensation and recognition based on these roles, not just hierarchical promotions.


## Demographics: Education


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Demographics_Education_Query.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Demographics_%20Education_Results.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Demographics%20Education.png?raw=true) 


### *Insight* 

* **Promotion Volume at Bachelor's Level:** The largest number of promotions occurred among employees with a Bachelor's degree (~3K). This reflects the fact that this is likely the largest population group in the company.
* **Quality vs. Quantity:** Although the number of Bachelor's promotions is higher than Master's (3K vs. 1.5K), this comparison needs to be considered in relation to the total population of each group. Expected Insights: Employees with a Master's degree and above may have a higher Promotion Rate (percentage) than Bachelor's degree holders, as higher degrees often indicate higher qualifications or faster career paths.
* **Lower Education Gap:** Employees with Below Secondary and Other education levels have very low promotion volumes (122 and 67). This indicates that a Bachelor's degree serves as a basic requirement for entering the promotion track.


### *Business Recommendations* 

* **Master's Degree Validation**
  * **Action:** Perform an SQL query (if not already done) to calculate the Promotion Rate (%) for Master's & above vs. Bachelor's.
  * **Objective:** If the Master's percentage is higher, the company should attract more Master's talent and use this as a draw in recruitment. If the percentages are the same, this means that performance (Rating & Score) is more important than the degree itself. 
* **Education Welfare Program**
  * **Action:** Create an internal education assistance or scholarship program targeting employees in the Below Secondary and Others groups.
  * **Objective:** To provide opportunities for employees who perform well but lack formal education to obtain a Bachelor's degree, thereby opening the door for them to meet the basic requirements for promotion.


## Promotion Rates by Department


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Promotion%20Rates%20by%20Department_Query.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Promotion%20Rates%20by%20Department_Results.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Promotion%20Rates%20by%20Department.png?raw=true) 


### *Insight* 

* **Demand for Specialized Skills:** The Technology and Procurement/Analytics departments lead in promotion opportunities (above average at 8.52%). This indicates high internal demand for technical and strategic roles in the current market.
* **Support Function Bottleneck:** The HR and Legal departments have the lowest promotion rates, indicating that career paths in these support functions are narrower or more restricted.


### *Business Recommendations* 

* **Career Path & Parallel Promotion Audit:** Audit the promotion process in HR and Legal. Develop parallel career paths (e.g., Subject Matter Expert or Principal Role) that allow employees to grow and be valued without depending on the availability of managerial positions.


## Promotion Rates by Previous Year Rating


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Promotion%20Rates%20by%20Previous%20Year%20Rating_Query.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Promotion%20Rates%20by%20Previous%20Year%20Rating_Results.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Promotion%20Rates%20by%20Previous%20Year%20Rating.png?raw=true) 



### *Insight* 

* **Exceptional Performance is a Prerequisite:** A Rating of 5 is the strongest predictor of promotion. The probability of promotion from a Rating of 5 (16.79%) is significantly higher than from a Rating of 4 (7.94%).
* **Critical Gap (Rating 4):** There is a very high standard, where Rating 4 is considered ‘Good Performance’ but not the ‘Exceptional Performance’ required for promotion. The Rating 4 group should be the primary focus of the development program.


### *Business Recommendations* 

* **4-Star Program:** Create a mentoring program or high-impact project dedicated to Rating 4 employees so they can achieve Rating 5 criteria within one review cycle.



## Promotion Rates by Average Training Score


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Promotion%20Rates%20by%20Average%20Training%20Score_Query.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Promotion%20Rates%20by%20Average%20Training%20Score_Results.png?raw=true)  


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Promotion%20Rates%20by%20Average%20Training%20Score.png?raw=true) 


### *Insight* 

* **Nearly Perfect Correlation:** There is a very strong correlation between Training Scores and promotion opportunities. A high-level increase in scores (for example, from 90 to 97) directly and dramatically increases promotion opportunities from 42.7% to 100%.
* **High Score Ambition:** Employees who achieve a score of ≥ 96 are essentially guaranteed promotion. This makes the Training Score not only a predictor, but an operational eligibility standard for promotion.
* **Key to Readiness:** The average Training Score for those promoted is 71.39, proving that Technical Readiness is the key differentiating factor from those who perform well (Rating 4) but have not yet been promoted.


* ### *Business Recommendations*

* **Automatic Standard:** Formally set an Average Training Score of ≥ 96 (or whatever threshold you deem appropriate) as an automatic criterion that triggers a promotion review, which can significantly simplify the talent identification process.
* **Development Focus:** Encourage high-potential employees (especially those with a Rating of 4) to achieve this score. Investing in training has a direct ROI in terms of promotions.


## Numerical Comparison Variable Analysis


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Numerical%20Comparison%20Variable%20Analysis_Query.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Numerical%20Comparison%20Variable%20Analysis_Results.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Numerical%20Comparison%20Variable%20Analysis.png?raw=true) 


### *Insight* 

* **Training Score is the Gateway to Readiness:** Promoted employees have a significantly higher average Training Score (71.4) than those who are not promoted (62.8). This indicates that technical readiness, as measured through training, is a minimum requirement for promotion consideration.
* **Awards as a Critical Separator:** The most drastic difference is seen in Awards Won. Promoted employees win approximately 8.5 times more awards on average than those who are not promoted. Winning awards serves as a signal of exceptional performance that separates candidates who deserve promotion from those who are merely performing well.
* **Promotion is Not About Seniority:** There is no significant difference in Length of Service between the two groups (5.7 vs. 5.9 years). This proves that the promotion process is driven by merit and performance readiness (Scores and Awards), not by length of time with the company.


* ### *Business Recommendations*

* **Implement Training Score Thresholds**
  * **Action:** Formally establish a minimum training score (e.g., above 70) as a mandatory prerequisite for promotion reviews across the company.
  * **Objective:** Provide employees with absolute transparency regarding basic technical readiness requirements and ensure that promoted employees truly possess the necessary skills.
* **Strengthen the Rewards & Recognition System**
  * **Action:** Train managers to actively identify and nominate employees for awards. The current rewards program is a highly accurate predictive metric.
  * **Objective:** Use the rewards system as a strategic tool to objectively identify and flag top talent before the promotion cycle begins.


## Performance vs. Length of Service


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Performance%20vs.%20Length%20of%20Service_Query.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Performance%20vs.%20Length%20of%20Service_Results.png?raw=true) 


![alt text](https://github.com/restianimutoharoh/Analysis-of-Employee-Promotion-Predictors/blob/master/img/Performance%20vs.%20Length%20of%20Service.png?raw=true)


### *Insight* 

* **Promotion Is Not a Matter of Seniority (Abstract Visual):** Based on the position of the data points on the X-axis (Length of Service), it can be seen that both groups (Promoted and Not Promoted) have very similar lengths of service (5.72 years vs. 5.88 years). This visualization confirms that length of service is not a significant differentiating factor in promotion decisions.
* **Performance Is Key:** The “Promoted” data points inherently represent employees who have significantly higher average Training Scores and Performance Ratings. If you plot a Rating of 5 (the highest) on the Y-Axis, the “Promoted” points will cluster in the High Performance quadrant.
* **Efficiency Implications:** The company is efficient in promoting based on merit and readiness (Training Score of 71.39) and does not get caught up in promoting based on seniority alone.


* ### *Business Recommendations*

* **Communicate the Principle of Merit-Based Promotion**
* **Action:** Use this visualization internally to clearly communicate that promotions are dominated by Performance and Readiness (Ratings, Training Scores, Awards), not by length of service.
* **Objective:** Eliminate the perception of seniority bias among employees and direct their energy toward focusing on skill development (Training Score $\ge 70$) and achieving high Performance Ratings (Rating 5).
* **Strengthen Short-Term Career Development Programs**
* **Action:** Since the average length of service for promoted employees is only 5.7 years, focus Talent Development programs on accelerating high-performing employees so they can be promoted within a 3-6 year time frame.
* **Objective:** Accelerate the career path for high-potential talent to improve retention, especially before they reach long tenure.




[Dashboard Analysis of Employee Promotion Predictors](https://lookerstudio.google.com/reporting/37fda187-f365-42a4-92fc-c482ffaeb0ff)
