Business Understanding: The objective of this project is to build a classification model to predict whether a client will subscribe to a term deposit as a result of a direct marketing campaign.

By comparing the performance of K-Nearest Neighbors, Logistic Regression, Decision Trees, and Support Vector Machines, the bank can identify the most accurate and efficient model. This will allow the institution to target its telemarketing efforts more effectively, reducing operational costs and minimizing customer fatigue from unwanted calls.

Model Performance Summary
After comparing four different classification models (Logistic Regression, KNN, Decision Trees, and SVM),
the Optimized Decision Tree was selected as the final model. 
Final Test Accuracy: 91.50%
Baseline Accuracy: 88.74%
Improvement: My model provides a 2.76% boost in predictive power over a simple majority-class guess,
allowing for much more targeted marketing.

Key Drivers of Customer Subscription (Interpretation)
three main factors drive a customer's decision to subscribe to a term deposit:
Call Duration (Importance: 51.3%): This is the single most influential factor. The longer a customer stays on the phone with a representative, the significantly more likely they are to subscribe.
Economic Stability (Importance: 35.2%): The 'nr.employed' (number of employees in the economy) is a major macro-economic indicator. Customers are more likely to commit to a long-term deposit when the overall job market is stable.
Recency of Contact (Importance: 3.9%): 'Pdays' shows that the time elapsed since the last contact matters.
Clients who were recently engaged are more receptive to new offers.

Actionable Recommendations for the Bank
Quality over Quantity: Since call duration is the top predictor, marketing teams should focus on training agents to engage in high-quality, longer conversations rather than making a high volume of short, robotic calls.
Timing with the Economy: Telemarketing campaigns should be scaled up during periods of high employment and economic stability, as customers show a higher appetite for financial products during these times.
Follow-up Strategy: Prioritize clients who have been contacted recently (low 'pdays' values). These warm leads have a much higher conversion rate than cold leads.

Next Steps
Address Class Imbalance: While 91.5% accuracy is high, we should explore Precision and Recall in the next phase to ensure we aren't missing out on the 11% of Yes customers.
Feature Engineering: We could explore combining economic variables (like interest rates and employment) into a single "Market Sentiment" index to further simplify the model.