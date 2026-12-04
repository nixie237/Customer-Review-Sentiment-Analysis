# Customer Review Sentiment Classification

## Project Overview
This project demonstrates a complete data annotation workflow for a text classification task. The goal was to create a high-quality, labeled dataset of fictional e-commerce customer reviews to train a sentiment analysis AI model.

## Skills Demonstrated
*   Data Annotation & Labeling
*   Text Classification (Sentiment Analysis)
*   Annotation Guidelines Creation
*   Quality Assurance (QA)
*   Data Export & Cleaning (CSV)
*   Tool Proficiency: Label Studio, Google Sheets

## Dataset Information
*   **Total Records:** 15
*   **Labels:** Positive, Negative, Neutral
*   **Source:** Fictional e-commerce reviews (No real customer data used).

## Label Distribution
*   **Neutral:** 6 reviews
*   **Negative:** 6 reviews
*   **Positive:** 3 reviews

## Annotation Workflow
1.  **Planning:** Defined the scope and intended use of the dataset.
2.  **Guidelines:** Created a rulebook to handle tricky cases like mixed sentiment and sarcasm.
3.  **Annotation:** Manually labeled 15 reviews using Label Studio.
4.  **QA & Export:** Exported raw data and cleaned it into a final structured CSV.

## Challenges & Learnings
*   *Challenge:* Handling mixed sentiments (e.g., "The product is good, but delivery was slow").
*   *Solution:* Developed a rule to look for the dominant emotion and used the "Annotation Notes" column to justify the label.
*   *Challenge:* Learning to set up a local environment for Label Studio.
*   *Solution:* Troubleshot terminal errors and successfully launched the local server.

## File Directory
*   `README.md` (This file)
*   `Final_Annotated_Dataset.csv` (The clean, labeled data)
*   `Annotation_Guidelines.md` (The rulebook used for labeling)
*   `QA_Report.md` (Summary of accuracy and label distribution)

## Ethical Declaration
This dataset is entirely fictional and was created for educational and portfolio purposes only. No real Personally Identifiable Information (PII) was used.
