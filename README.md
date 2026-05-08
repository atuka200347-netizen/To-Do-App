# Password Generator Code




import random
import string

def generate_password():
    print("\n=== Password Generator ===")

    try:
        length = int(input("Enter password length: "))

        if length < 4:
            print("Password must be at least 4 characters.")
            return

    except ValueError:
        print("Please enter a valid number.")
        return

    use_numbers = input("Include numbers? (y/n): ").lower()
    use_symbols = input("Include symbols? (y/n): ").lower()

    characters = string.ascii_letters

    if use_numbers == "y":
        characters += string.digits

    if use_symbols == "y":
        characters += string.punctuation

    password = "".join(random.choice(characters) for _ in range(length))

    print("\nGenerated Password:")
    print(password)

while True:
    generate_password()

    again = input("\nGenerate another password? (y/n): ").lower()

    if again != "y":
        print("Goodbye!")
        break
