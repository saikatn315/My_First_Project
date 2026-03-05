# My_First_Project
# Student Result Management System

def calculate_grade(percentage):
    if percentage >= 90:
        return "A+"
    elif percentage >= 80:
        return "A"
    elif percentage >= 70:
        return "B"
    elif percentage >= 60:
        return "C"
    elif percentage >= 50:
        return "D"
    else:
        return "Fail"


# Input student details
name = input("Enter Student Name: ")

python = int(input("Enter Python Marks: "))
math = int(input("Enter Mathematics Marks: "))
english = int(input("Enter English Marks: "))
science = int(input("Enter Science Marks: "))

# Store data in dictionary
student = {
    "Name": name,
    "Python": python,
    "Math": math,
    "English": english,
    "Science": science
}

# Calculate total and percentage
total = python + math + english + science
percentage = total / 4

grade = calculate_grade(percentage)

# Display result
print("\n------ Student Result ------")
print("Name:", student["Name"])
print("Python:", student["Python"])
print("Math:", student["Math"])
print("English:", student["English"])
print("Science:", student["Science"])
print("Total Marks:", total)
print("Percentage:", percentage)
print("Grade:", grade)
