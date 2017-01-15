The code is located in the file "Breast_cancer_predict_logist_python3.ipynb"

If you have installed python using Anaconda, you will have all the required packages to run this python file.

`import pandas as pd`   

Panda is a data analysis library in Python. We need this to read our database file. 

`data = pd.read_csv('wisconsin_breast_cancer.csv')`   

This line reads our database file "wisconsin_breast_cancer.csv" and stores the contents into a Pandas data frame variable "data".   

`data.head()`  
Displays the first 5 rows of the csv file. It is always a good practice to inspect the contents of the file after importing it. 

`data.shape`   
Displays the total number of rows and columns.  

`data.isnull().sum()`   
We want to make sure that there are no missing values. 'isnull()' will return the missing values. Running this code will show that the column 'nuclei' has 16 missing values.   

`data=data.dropna(how='any')`
Drops any rows that has missing values.  

Next we have to divide the data set into x and y. x will contain features that we will use to predict cancer. This x will contain the all columns of the dataframe variable 'data' except 'id' and 'class'.    
y will contain the data from the column 'class'. 'class' has two values 1= cancer and 0=no cancer.  This whole operation is done by the following two lines of code.   
`x=data[['thickness','size','shape','adhesion','single','nuclei','chromatin','nucleoli','mitosis']]`   
`y=data['class']`

