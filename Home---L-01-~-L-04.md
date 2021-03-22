### 01 - Introduction And What I Need To Learn ?
* ####  [Slides](https://elzero.org/css-introduction-and-what-i-need-to-learn/)

***

### 02 - Your First Project And Syntax
````CSS
.my-p {                 /*selection using (class) attribute*/
  color: red;
  font-size: 40px;
}
#my-p {                 /*selection using (id) attribute - Not recommended*/
  color: red;
  font-size: 40px;
}
````
* ####  VS Trick : to create the basic structure code of HTML page
        1. Write ! 
        2. Tab
![](https://github.com/islamahmedc/Elzero_CSS_2021_Course/blob/main/Lesson_Images/L-01~L-04/02/01.PNG)

* ####  Chrome Trick : to detect the errors in your web page for ex. "wrong path of css file" , refer to chrome inspector => consol
![](https://github.com/islamahmedc/Elzero_CSS_2021_Course/blob/main/Lesson_Images/L-01~L-04/02/02.png)

        
***

### 03 - Elements Styling
````HTML
  <head>
    <link rel="stylesheet" href="css/master.css" />   <!-- External Style -->
    <style>   <!-- Internal Style -->
      .special {
        color: green;
      }
    </style>
  </head>
  <body>
    <p style="color: purple">This Is Paragraph</p>   <!-- Inline Style -->
````
````CSS
p {
  color: green;
}
p {
  color: red;   
  /*every style overrides the style before it as the browser builds the page line by line*/
}
````

***

### 04 - Name Conventions And Rules

* ####  The naming conventio of (class) attribute
![](https://github.com/islamahmedc/Elzero_CSS_2021_Course/blob/main/Lesson_Images/L-01~L-04/04/01.PNG)
![](https://github.com/islamahmedc/Elzero_CSS_2021_Course/blob/main/Lesson_Images/L-01~L-04/04/02.PNG)

* ####  [Elzero CSS Best Practices Code Styling Reference](https://elzero.org/css-formatting-guide/)

***
