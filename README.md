🗳️ Vote Eligibility Checker App
A simple Flutter app that checks if a person is eligible to vote based on:

Their age

Whether they have an ID card

📱 Features
Accepts age input from the user.

Accepts ID card status (yes or no).

Validates input fields and shows a SnackBar if the inputs are invalid.

Displays a message indicating if the person is eligible to vote.

🛠️ How It Works
User enters their age in the first text field.

User enters "yes" or "no" for having an ID card.

App checks the following condition:


Eligible to vote if:
- Age >= 18
- ID card == yes
Otherwise, the user is not eligible to vote.

📋 Requirements
Flutter SDK (>= 3.0)

Dart SDK

A device/emulator to run the app

▶️ How to Run
Clone or download this project.

Open the project in VS Code or Android Studio.

Run the following command in the terminal:


flutter pub get
flutter run
Enter your age and ID card status to check voting eligibility.

🧩 Code Structure
main.dart → Contains the full application logic.

Widgets Used:

TextField → For age and ID card input.

ElevatedButton → To check eligibility.

SnackBar → To show errors if fields are empty or invalid.

Text → To display the eligibility result.

📸 Sample Flow
Enter age: 20

Enter ID card: yes

Press Check result
✅ Output → "You are eligible to vote."