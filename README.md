# BIC21203 Lab 5a – Server-Side Scripting (PHP)

## Student Information

- **Name:** Siti Noradratulamira Binti Sarudin
- **Matric Number:** CI250143
- **Course:** Bachelor of Computer Science
- **Year of Study:** Year 2
- **Subject:** BIC 21203 – Web Development
- **Lab:** Lab 5a – Server-Side Scripting (PHP)

---

## Introduction

This repository includes my completed exercises for Lab 5a in BIC21203 Web Development. The lab introduces server-side scripting with PHP and HTML for creating dynamic webpages.

These exercises involve PHP variables, associative arrays, foreach loops, and functions created by the user.

## Lab Objectives

- Learn to combine PHP scripts with HTML.
- Declare variables in PHP and display their values.
- Use associative arrays to store and show student details.
- Display data dynamically in HTML tables using foreach loops.
- Write and call PHP functions for calculations.
- Gain an understanding of basic web development on the server side with PHP.

---

## Project Structure

```text
C:\xampp\htdocs\lab_5a\
│
├── Q1/
│   └── lab5a_q1.php
│
├── Q2/
│   └── lab5a_q2.php
│
├── Q3/
│   └── lab5a_q3.php
│
└── README.md
```

---

## Question 1 – Display Personal Details Using PHP Variables

### Description

Develop a PHP webpage that stores personal details in variables and presents the information in an HTML table.

### Personal Information

The page shows these details:

- Name
- Matric Number
- Course
- Year of Study
- Address

### PHP Concepts Used

- PHP Variables
- Variable Declaration
- `echo` Statement
- PHP Embedded in HTML
- HTML Tables

### How to Run

1. Place the `Q1` folder inside the XAMPP `htdocs` directory.
2. Run the Apache server from the XAMPP Control Panel.
3. Open a web browser.
4. Enter the following URL:

```text
http://localhost/Q1/lab5a_q1.php
```

5. Personal information will be shown on the webpage in an HTML table.

### Screenshot

#### Code
![Question 1 Code](screenshots/q1.png)

#### Output
![Question 1 Output](screenshots/q1out.png)

---

## Question 2 – Display Student Information Using Associative Arrays

### Description

Create an associative array in PHP called `$students` to store details for three students.

Each student has three properties:

- Name
- Program
- Age

A `foreach` loop retrieves the details of each student and displays them in an HTML table.

### Student Data

| Name | Program | Age |
|---|---|---|
| Alice | BIP | 21 |
| Bob | BIS | 20 |
| Raju | BIT | 22 |

### PHP Concepts Used

- Associative Arrays
- Multidimensional Arrays
- `foreach` Loop
- `echo` Statement
- Dynamic HTML Table Generation

### How to Run

1. Copy the `Q2` folder into the XAMPP `htdocs` directory.
2. Make sure Apache is running.
3. Open a web browser.
4. Enter the following URL:

```text
http://localhost/Q2/lab5a_q2.php
```

5. The HTML table on the webpage will show the information for all three students.

### Screenshot

#### Code
![Question 2 Code](screenshots/q2.png)

#### Output
![Question 2 Output](screenshots/q2out.png)

---

## Question 3 – Calculate Rectangle Area Using PHP Function

### Description

Write a PHP function called `calculateArea()` that finds the area of a rectangle.

It takes width and height as parameters, multiplies them together, and returns the area.

### Formula

```text
Area = Width × Height
```

### Example Calculation

- Width = 4
- Height = 2
- Area = 4 × 2 = 8

### PHP Concepts Used

- User-Defined Functions
- Function Parameters
- Return Statement
- Function Calling
- Arithmetic Operations
- PHP Variables

### How to Run

1. Copy the `Q3` folder into the XAMPP `htdocs` directory.
2. Make sure Apache is running.
3. Open a web browser.
4. Enter the following URL:

```text
http://localhost/Q3/lab5a_q3.php
```

5. The webpage will show the rectangle's calculated area.

### Screenshot

#### Code
![Question 3 Code](screenshots/q3.png)

#### Output
![Question 3 Output](screenshots/q3out.png)

---

## Technologies and Tools Used

- PHP
- HTML5
- XAMPP
- Visual Studio Code
- Google Chrome / Microsoft Edge
- GitHub

---

## Conclusion

By completing this lab, I gained hands-on experience with PHP for server-side web development. I learned to declare variables and present personal details in HTML tables. I also practised using associative arrays and foreach loops to display student data dynamically. In addition, I learned to write and call PHP functions for mathematical calculations. Overall, this lab strengthened my knowledge of PHP programming and server-side scripting.

---

**Course:** BIC21203 – Web Development  
**Lab:** 5a – Server-Side Scripting (PHP)
