# COMP 163: Assignment 4 - College Life Adventure Game
# Test Case 1: Foundation Setup

# --- Step 1: Variable Declaration ---
# The following variables must be defined exactly as shown below.
# Replace the placeholder values with your own.

student_name = "Talib Lyon"  # Replace with your actual name
current_gpa = 1.9          # Example float between 1.0-4.0
study_hours = 4           # Example integer
social_points = 15         # Example integer
stress_level = 40          # Example integer 0-100

# --- Welcome Message and Initial Stats ---
# This part of the code displays the starting statistics for the game.

print(f"Welcome, {student_name}, to your College Life Adventure!")
print("Here are your starting stats:")
print(f"  GPA: {current_gpa}")
print(f"  Study Hours: {study_hours}")
print(f"  Social Points: {social_points}")
print(f"  Stress Level: {stress_level}")
print("-" * 30)


# --- Step 2: Course Planning Decision ---
# Implement Decision 1 using if/elif/else and comparison operators.
# This decision affects study_hours and stress_level based on current_gpa.

print("\nDecision 1: Choose your course load for the semester.")
print("A) Light (12 credits) - Prioritize free time.")
print("B) Standard (15 credits) - The typical college experience.")
print("C) Heavy (18 credits) - Challenge yourself with more classes.")

# Get user input for the course load choice.
choice = input("Your choice: ")

# Use if/elif/else to handle the different choices.
if choice == "A":
    print("\nYou've chosen a light course load. More time for activities!")
    # A lighter load decreases study hours and stress.
    study_hours = study_hours - 5
    stress_level = stress_level - 10
elif choice == "B":
    print("\nYou've chosen a standard course load. Finding a balance is key.")
    # The effect of a standard load depends on the current GPA.
    # Comparison operators are used here.
    if current_gpa >= 3.0:
        print("Your solid GPA makes this a breeze. Study hours and stress slightly increase.")
        study_hours = study_hours + 5
        stress_level = stress_level + 5
    else:
        print("This will be a challenge. Be prepared for more work.")
        study_hours = study_hours + 10
        stress_level = stress_level + 15
elif choice == "C":
    print("\nYou've chosen a heavy course load. This requires dedication!")
    # A heavy load has different outcomes based on an excellent GPA.
    if current_gpa >= 3.5:
        print("Your high GPA gives you an edge. You're up for the challenge!")
        study_hours = study_hours + 15
        stress_level = stress_level + 10
    else:
        print("This is a risky path. Your stress levels are going to skyrocket!")
        study_hours = study_hours + 20
        stress_level = stress_level + 30
else:
    # Handle any invalid input from the user.
    print("\nInvalid choice. Your stats remain unchanged.")

# Display the updated stats after the decision is made.
print("\nAfter your decision, your new stats are:")
print(f"  Study Hours: {study_hours}")
print(f"  Social Points: {social_points}") # Social points are not affected in this decision.
print(f"  Stress Level: {stress_level}")
print("-" * 30)


# --- Step 3: Study Strategy Decision ---
# AI helped clarify membership operator syntax for this validation
print("\nDecision 2: Choose your study strategy.")
available_options = ["Programming", "Math", "English", "History"]
print("Available study options: ", available_options)
study_choice = input("Which subject will you focus on? ")

# Use membership operators to validate user choice.
if study_choice in available_options:
    print(f"You chose to study {study_choice}.")
    
    # Use logical operators for complex conditions.
    if study_choice == "Programming" or study_choice == "Math":
        # Logic for STEM subjects
        print("You're tackling a tough subject. Time to focus!")
        study_hours = study_hours + 10
        if current_gpa >= 3.0 and stress_level < 50:
            print("Your GPA is high and you're not too stressed, so you're feeling good about this.")
            social_points = social_points + 5
        else:
            print("This is a lot of work. Your social life might take a hit.")
            social_points = social_points - 5

    elif study_choice == "English" and current_gpa >= 2.5:
        # Logic for English with a decent GPA
        print("You've got a good handle on this. You can still socialize.")
        social_points = social_points + 10
        current_gpa = current_gpa + 0.1 # Small GPA bump
    
    elif study_choice == "History" and not (current_gpa > 2.0):
        # Logic for History with a lower GPA
        print("This is a great chance to boost your GPA, but it will take some effort.")
        study_hours = study_hours + 5
        stress_level = stress_level + 5
        current_gpa = current_gpa + 0.2 # Larger GPA bump

else:
    # Handle invalid input using not in.
    if study_choice not in available_options:
        print("That's not a valid study option. You spent the day doing nothing.")
        study_hours = study_hours - 2
        social_points = social_points + 5


# Display the updated stats after the decision is made.
print("\nAfter your study session, your new stats are:")
print(f"  GPA: {current_gpa}")
print(f"  Study Hours: {study_hours}")
print(f"  Social Points: {social_points}")
print(f"  Stress Level: {stress_level}")
print("-" * 30)

# --- Step 4: Final Assessment ---
# Implement Decision 3 using identity operators (is, is not) for final assessment.

print("\nYour final assessment for the semester:")

# Check if the name has been changed from the default.
# The `is` operator checks if two variables reference the same object in memory.
if student_name is not "YourName":
    print("Congratulations, you have successfully personalized your adventure!")
else:
    print("Remember to personalize your adventure for a better experience.")

# Provide a final verdict based on the player's final stats.
if current_gpa >= 3.0 and social_points >= 40 and stress_level <= 50:
    print("You've found the perfect balance! An excellent GPA, a vibrant social life, and low stress.")
elif current_gpa >= 3.0:
    print("Academically, you've done great! But remember to also find a social balance.")
elif social_points >= 40:
    print("You're a social butterfly! Just be careful not to neglect your studies.")
elif stress_level >= 70:
    print("Your stress level is high. It's time to prioritize your well-being.")
else:
    print("The semester was a mixed bag. Every choice has consequences, so try to find a better balance next time.")

