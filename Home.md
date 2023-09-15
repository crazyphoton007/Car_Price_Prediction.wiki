
In this project, I had the opportunity to work on analyzing Cancer RNA Sequencing (RNA-Seq) data to understand tumor classification and progression. The goal was to identify which genetic variants are expressed in different cancer samples using unsupervised machine learning techniques. The dataset consisted of 801 rows and 20531 columns, with five different labels representing different tumor types: BRCA (Breast Cancer), KIRC (Kidney Cancer), LUAD (Lung Cancer), PRAD (Prostate Cancer), and COAD (Colon Adenocarcinoma).

To start, I performed exploratory data analysis on the dataset. I handled missing values, detected and fixed outliers using techniques such as the interquartile range and z-score. I also checked for multicollinearity using the Variance Inflation Factor (VIF) and found no issues.

Since the problem was initially a supervised classification problem, I converted it into an unsupervised classification problem by removing the labels from the dataset. I then checked the distribution of sample sizes and observed that BRCA (Breast Cancer) was the most common cancer type.

Next, I analyzed the standard deviation of the top 10% genes to understand their variability. I plotted the standard deviation values for the top 200 genes to visualize their distribution.

To reduce the dimensionality of the dataset, which had 20,000 columns, I selected the top 500 genes that captured the maximum variance (approximately 95.3%). I then plotted the scores of PC1 and PC2 (principal components) for each class to visualize their separation.

Afterwards, I plotted scatter plots for the five different cancer labels to observe their distribution in the reduced dimensional space. The scatter plots provided insights into the clustering of the different tumor types.

I further applied the K-means clustering algorithm to the dataset and determined that the optimal number of clusters (K) was 5 based and got an evaluation metrics such as the Rand Index which come 0.9814. The scatter plot of the K-means clustering results matched the earlier scatter plot based on the original labels.

Additionally, I utilized hierarchical clustering and obtained a Rand Index of 0.9833. This approach further validated the effectiveness of the clustering algorithm in identifying tumor types.

The outcomes of this project were actionable and led to operational changes, with potential applications in medical diagnosis of tumors. The clustering algorithm provided estimations of tumor types, which can be valuable for medical professionals.

To further enhance the project, future work could consider incorporating tumor images as inputs and applying supervised classification algorithms specifically designed for image analysis. This would enable more advanced tumor classification based on image data, opening up new possibilities for accurate diagnosis and treatment decisions.

what are the challenges you have faced?

During the project, I encountered several challenges that required problem-solving and adaptation. Some of the key challenges I faced include:

1. Data Preprocessing: Dealing with large-scale genomic datasets often comes with issues such as missing values, outliers, and data quality concerns. Cleaning and preprocessing the data required careful handling of missing values and outliers, as well as addressing any data quality issues to ensure accurate and reliable analysis results.
2. Dimensionality Reduction: Genomic datasets typically have a large number of features or genes, which can make analysis and visualization challenging. Reducing the dimensionality of the dataset while preserving important information was crucial for effective analysis and interpretation. Selecting the most relevant genes or features that capture the maximum variance required careful consideration and evaluation.
3. Interpretation of Results: Analyzing genomic data and applying unsupervised machine learning techniques can produce complex and multivariate results. Interpreting the results and extracting meaningful insights from the clusters or patterns identified by the algorithms was a challenge. It required a deep understanding of the underlying biological context and collaboration with domain experts to derive meaningful conclusions.
4. Choosing Optimal Clustering Algorithms: Selecting the right clustering algorithm and determining the optimal number of clusters (K) were important decisions. Exploring different algorithms and evaluating their performance using appropriate metrics was necessary to ensure the accuracy and reliability of the clustering results.
5. Validation and Generalization: Validating the results and ensuring their generalizability beyond the specific dataset used in the project was crucial. Assessing the performance of the clustering algorithm using appropriate evaluation metrics and cross-validation techniques helped to validate the results and assess their reliability.
6. Communication and Collaboration: Effectively communicating the project objectives, methodologies, and findings to stakeholders with varying levels of technical knowledge was a challenge. Presenting complex genomic concepts and machine learning techniques in a clear and understandable manner required effective communication skills.

Overcoming these challenges required a combination of technical skills, domain knowledge, critical thinking, and collaboration with domain experts. By addressing these challenges, I was able to successfully analyze the Cancer RNA-Seq data and derive valuable insights for tumor classification and progression.

