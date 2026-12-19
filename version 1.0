# SCHOOL STUDENT PERFORMANCE TRACKER


all_rolls = []
all_names = []
all_percentages = []
all_grades = []

print("\n    SCHOOL STUDENT TRACKER     ")


choice = "yes"

while choice == "yes":

    print("\n Enter Student Details ")

    # Roll Number Validation
    while True:
        try:
            roll = int(input("Enter Roll Number: "))

            if roll <= 0:
                print("Roll number must be positive!")
            elif roll in all_rolls:
                print("This Roll number already exists!")
                print("Please enter a unique roll number")
            else:
                break

        except ValueError:
            print("Please enter a valid numeric roll number!")

    # Student Name Validation
    while True:
        name = input("Enter Student Name: ").strip()

        if not name:
            print("Name cannot be empty!")

        elif not name.replace(" ","").isalpha():
            print("Invalid name! Please enter alphabets only.")

        else:
            break

    # Subject 1 Marks Validation
    while True:
        try:
            a1 = float(input("Enter Subject 1 marks (out of 100): "))

            if 0 <= a1 <= 100:
                break
            else:
                print("Invalid marks! Enter marks between 0 and 100.")

        except ValueError:
            print("Please enter numbers only!")

    # Subject 2 Marks Validation
    while True:
        try:
            a2 = float(input("Enter Subject 2 marks (out of 100): "))

            if 0 <= a2 <= 100:
                break
            else:
                print("Invalid marks! Enter marks between 0 and 100.")

        except ValueError:
            print("Please enter numbers only!")

    # Percentage Calculation
    total = a1 + a2
    percentage = total / 2

    # Grade Calculation
    if percentage >= 90:
        grade = "A"
    elif percentage >= 80:
        grade = "B"
    elif percentage >= 70:
        grade = "C"
    else:
        grade = "D"

    # Store Student Details
    all_rolls.append(roll)
    all_names.append(name)
    all_percentages.append(percentage)
    all_grades.append(grade)

    print("\nStudent data added successfully!")

    # Add Another Student
    while True:
        choice = input(
            "\n Do you want to add another student? (yes/no): "
        ).strip().lower()

        if choice == "yes" or choice == "no":
            break
        else:
            print("Please enter yes or no.")


# FINAL REPORT CARD

print("\n     FINAL REPORT CARD      ")


for i in range(len(all_rolls)):

    print("\nRoll No:", all_rolls[i])
    print("Name:", all_names[i])
    print("Percentage:", all_percentages[i], "%")
    print("Grade:", all_grades[i])
    print(":)")

print("\n Total Students:", len(all_rolls))
print("\n Thank you for using Student Tracker!")
