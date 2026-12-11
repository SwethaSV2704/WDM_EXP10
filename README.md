### EX10 [PROJECT] Sentimental Analysis on Any Dataset Using Rapidminer
### AIM: To create a project for Sentimental Analysis on Any Dataset a Using Rapidminer
### Description: 
<div align = "justify">

### Procedure:
1) ***Import Excel data***
    <p>a. Drag the "Read Excel" operator from the IO folder onto the process canvas.
    <p>b. Double-click on the operator to open its configuration panel.
    <p>c. Specify the path to the Excel file you want to analyze.
    <p>d. Configure options such as sheet selection, header inclusion, etc.
    <p>e. Click on the "Run" button to execute the operator and import the Excel data.
2) ***Perform sentiment analysis with Generate Attributes operator***
    <p>a. Drag the "Generate Attributes" operator from the Operators panel onto the canvas.
    <p>b. Connect the output of the "Extract Sentiment" operator to the input of the "Generate Attributes" operator.
    <p>c. Double-click on the "Generate Attributes" operator to configure it.
    <p>d. Specify a name for the new sentiment attribute you want to generate (e.g., "Sentiment").
    <p>e. Choose the sentiment analysis algorithm, "VADER."
    <p>f. Click on the "Run" button to perform sentiment analysis on the Excel data and generate the sentiment attribute.
3) ***Interpret and export the results***
    <p>a. Analyze the sentiment analysis results from the generated visualizations.
    <p>b. If desired, drag the "Write Excel" operator onto the canvas to export the sentiment analysis results to a new Excel file.
    <p>c. Connect the output of the visualization operator(s) to the input of the "Write Excel" operator.
    <p>d. Configure the file path and other settings for the Excel export.
    <p>e. Click on the "Run" button to export the sentiment analysis results to a new Excel file.

### Output:
<img width="1238" height="617" alt="image" src="https://github.com/user-attachments/assets/323cb94b-affc-40ad-a8c7-65dcf0c59996" />
<img width="1137" height="657" alt="image" src="https://github.com/user-attachments/assets/d4f24f92-926f-410f-8d24-fa4c6157c3ac" />
<img width="1190" height="628" alt="image" src="https://github.com/user-attachments/assets/c0b77935-40ce-47c8-b69f-9bce3f49aa90" />
<img width="1193" height="633" alt="image" src="https://github.com/user-attachments/assets/c3672925-90f9-491a-b67f-88f56dc79b08" />


### Result:
The Sentiment Analysis project was successfully implemented using RapidMiner with the Naive Bayes algorithm.

The model achieved an accuracy of 49.17%, and the results were evaluated using a confusion matrix.
