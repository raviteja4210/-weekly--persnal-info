# -weekly--persnal-info
# Personal Information Manager
# Internship Week 1 Project
# Name: Ravi Teja

print("=" * 40)
print("PERSONAL INFORMATION MANAGER")
print("=" * 40)

# Static information
name = "Ravi Teja"
age = 22
city = "Hyderabad"
hobby = "Learning Python"

# User input
favorite_food = input("Enter your favorite food: ")
while favorite_food == "":
    favorite_food = input("Please enter a valid food: ")

favorite_color = input("Enter your favorite color: ")
while favorite_color == "":
    favorite_color = input("Please enter a valid color: ")

# Calculation
age_in_months = age * 12

# Display output
print("\nYour Information")
print("-" * 30)
print(f"Name: {name}")
print(f"Age: {age} years ({age_in_months} months)")
print(f"City: {city}")
print(f"Hobby: {hobby}")
print(f"Favorite Food: {favorite_food}")
print(f"Favorite Color: {favorite_color}")

print("\nThank you for using the program!")
