import time
import datetime
import random
import json
import hashlib
import secrets

# FILE HANDLING.1

FILE_NAME = "users.json"


def load_users():
    try:
        with open(FILE_NAME, "r") as file:
            return json.load(file)
    except (FileNotFoundError, json.JSONDecodeError):
        return {}


def save_users(users):
    with open(FILE_NAME, "w") as file:
        json.dump(users, file, indent=4)


# PASSWORD SECURITY.2

def hash_password(password, salt):
    password_hash = hashlib.pbkdf2_hmac(
        "sha256",
        password.encode(),
        bytes.fromhex(salt),
        100000
    )
    return password_hash.hex()


# USER REGISTRATION.3

def registration(users):

    print("\n===== USER REGISTRATION =====")

    name = input("Enter your full name: ")
    email = input("Enter your email: ")
    username = input("Create username: ")

    if username in users:
        print("Username already exists!")
        return None

    password = input("Create password: ")
    confirm_password = input("Confirm password: ")

    if password != confirm_password:
        print("Password does not match!")
        return None

    salt = secrets.token_hex(16)

    users[username] = {
        "name": name,
        "email": email,
        "salt": salt,
        "password": hash_password(password, salt),
        "subjects": [],
        "tasks": [],
        "study_minutes": {},
        "daily_goal": 60,
        "priorities": {},
        "marks": {},
        "challenges": {}
    }

    save_users(users)

    print("\nRegistration Successful!")
    print("Welcome", name)

    return username

# USER LOGIN.4


def login(users):

    print("\n===== USER LOGIN =====")

    username = input("Enter username: ")
    password = input("Enter password: ")

    if username not in users:
        print("Invalid Username or Password!")
        return None

    user = users[username]

    entered_password = hash_password(
        password,
        user["salt"]
    )

    if entered_password == user["password"]:
        print("\nLogin Successful!")
        print("Welcome", user["name"])
        return username

    print("Invalid Username or Password!")
    return None

# HELPER FUNCTIONS.5


def get_today():
    return datetime.date.today().isoformat()


def add_study_minutes(user, minutes):

    today = get_today()

    if today not in user["study_minutes"]:
        user["study_minutes"][today] = 0

    user["study_minutes"][today] += minutes


def get_valid_number(message, minimum=0):

    while True:
        try:
            number = int(input(message))

            if number >= minimum:
                return number

            print("Please enter a valid number!")

        except ValueError:
            print("Please enter numbers only!")


# OPTION 1 - ADD SUBJECT.6


def add_subject(user):

    subject = input("Enter subject name: ").strip()

    if subject == "":
        print("Subject name cannot be empty!")
    elif subject.lower() in [s.lower() for s in user["subjects"]]:
        print("Subject already exists!")
    else:
        user["subjects"].append(subject)
        print("Subject added successfully!")


# OPTION 2 - VIEW SUBJECTS.7


def view_subjects(user):

    if len(user["subjects"]) == 0:
        print("No subjects added yet!")

    else:
        print("\nYour Subjects:")

        for subject in user["subjects"]:
            print("-", subject)


# OPTION 3 - ADD STUDY TASK.8

def add_task(user):

    task = input("Enter your study task: ").strip()

    if task == "":
        print("Task cannot be empty!")
    else:
        new_task = {
            "name": task,
            "completed": False,
            "completed_at": None
        }

        user["tasks"].append(new_task)

        print("Study task added successfully!")


# OPTION 4 - VIEW STUDY TASKS.9


def view_tasks(user):

    if len(user["tasks"]) == 0:
        print("No study tasks added yet!")

    else:
        print("\nYour Study Tasks:")

        for i, task in enumerate(user["tasks"], start=1):

            if task["completed"]:
                status = "Completed"
            else:
                status = "Pending"

            print(i, task["name"], "-", status)


# OPTION 5 - MARK TASK COMPLETED.10


def complete_task(user):

    pending_tasks = [
        task for task in user["tasks"]
        if not task["completed"]
    ]

    if len(pending_tasks) == 0:
        print("No pending tasks available!")
        return

    print("\nPending Tasks:")

    for i, task in enumerate(pending_tasks, start=1):
        print(i, task["name"])

    task_no = get_valid_number(
        "Enter task number to complete: ", 1
    )

    if task_no <= len(pending_tasks):

        selected_task = pending_tasks[task_no - 1]

        selected_task["completed"] = True
        selected_task["completed_at"] = get_today()

        print("Task Completed Successfully!")

    else:
        print("Invalid Task Number!")


# OPTION 6 - VIEW PENDING TASKS.11


def view_pending_tasks(user):

    pending_tasks = [
        task for task in user["tasks"]
        if not task["completed"]
    ]

    if len(pending_tasks) == 0:
        print("No pending tasks!")

    else:
        print("\nPending Tasks:")

        for task in pending_tasks:
            print("-", task["name"])


# OPTION 7 - STUDY TIMER.12

def study_timer(user):

    minutes = get_valid_number(
        "Enter study time in minutes: ", 1
    )

    print("Study Timer Started!")

    time.sleep(minutes * 60)

    add_study_minutes(user, minutes)

    print("Time is over! Take a break.")
    print("Study time saved successfully!")


# OPTION 8 - DAILY STUDY PROGRESS.15

def daily_progress(user):

    today = get_today()

    studied = user["study_minutes"].get(today, 0)
    goal = user["daily_goal"]

    completed = sum(
        1 for task in user["tasks"]
        if task["completed"]
    )

    pending = sum(
        1 for task in user["tasks"]
        if not task["completed"]
    )

    print("\n===== DAILY STUDY PROGRESS =====")

    print("Study Time:", studied, "minutes")
    print("Daily Goal:", goal, "minutes")
    print("Completed Tasks:", completed)
    print("Pending Tasks:", pending)

    if goal > 0:
        progress = (studied / goal) * 100
        print("Goal Progress:", round(progress, 2), "%")

    if studied >= goal:
        print("Congratulations! Daily Goal Achieved!")



# OPTION 9 - STUDY STREAK.16

def study_streak(user):

    study_dates = user["study_minutes"]

    today = datetime.date.today()

    if study_dates.get(today.isoformat(), 0) > 0:
        current_date = today

    else:
        current_date = today - datetime.timedelta(days=1)

    streak = 0

    while True:

        date_string = current_date.isoformat()

        if study_dates.get(date_string, 0) > 0:
            streak += 1
            current_date -= datetime.timedelta(days=1)

        else:
            break

    print("\n===== STUDY STREAK =====")
    print("Your Current Study Streak:", streak, "days")

    if streak > 0:
        print("Great! Keep maintaining your streak!")
    else:
        print("Start studying today to build your streak!")


# OPTION 10 - EXAM COUNTDOWN.17


def exam_countdown():

    print("\n===== EXAM COUNTDOWN =====")

    try:
        exam_date = input(
            "Enter exam date (YYYY-MM-DD): "
        )

        exam = datetime.date.fromisoformat(exam_date)
        today = datetime.date.today()

        remaining_days = (exam - today).days

        if remaining_days > 0:
            print("Your exam is in", remaining_days, "days!")

        elif remaining_days == 0:
            print("Your exam is today! All the best!")

        else:
            print("Your exam date has already passed!")

    except ValueError:
        print("Invalid date! Use YYYY-MM-DD format.")


# OPTION 11 - SUBJECT PRIORITY.18


def subject_priority(user):

    print("\n===== SUBJECT PRIORITY =====")

    if len(user["subjects"]) == 0:
        print("Please add a subject first!")
        return

    view_subjects(user)

    subject = input("Enter subject name: ").strip()

    if subject not in user["subjects"]:
        print("Subject not found!")
        return

    priority = input(
        "Enter priority (High/Medium/Low): "
    ).lower()

    if priority in ["high", "medium", "low"]:

        user["priorities"][subject] = priority.title()

        print(subject, "-", priority.title(), "Priority saved!")

    else:
        print("Invalid Priority!")


# OPTION 12 - BREAK REMINDER.19


def break_reminder():

    print("\n===== BREAK REMINDER =====")

    study_minutes = get_valid_number(
        "How many minutes did you study? ", 0
    )

    if study_minutes >= 60:
        print("You studied for a long time!")
        print("Take a 15-minute break.")

    elif study_minutes >= 30:
        print("Good job!")
        print("Take a 5-minute break.")

    else:
        print("Keep studying!")
        print("Take a short break after 30 minutes.")


# OPTION 13 - DAILY GOAL.20


def daily_goal(user):

    print("\n===== DAILY GOAL =====")

    goal = get_valid_number(
        "Set your daily study goal in minutes: ", 1
    )

    user["daily_goal"] = goal

    studied = get_valid_number(
        "How many minutes did you study today? ", 0
    )

    add_study_minutes(user, studied)

    print("Daily Goal Saved Successfully!")

    total_studied = user["study_minutes"][get_today()]

    if total_studied >= goal:
        print("Congratulations! Daily Goal Achieved!")

    else:
        remaining = goal - total_studied

        print("You need", remaining, "more minutes to reach your goal.")



# OPTION 14 - WEEKLY REPORT.21


def weekly_report(user):

    print("\n===== WEEKLY REPORT =====")

    today = datetime.date.today()

    total_minutes = 0

    for i in range(7):

        date = today - datetime.timedelta(days=i)
        date_string = date.isoformat()

        total_minutes += user["study_minutes"].get(
            date_string, 0
        )

    completed_tasks = 0

    for task in user["tasks"]:

        if task["completed_at"]:

            completed_date = datetime.date.fromisoformat(
                task["completed_at"]
            )

            if 0 <= (today - completed_date).days < 7:
                completed_tasks += 1

    pending = sum(
        1 for task in user["tasks"]
        if not task["completed"]
    )

    print("Study Time This Week:", total_minutes, "minutes")
    print("Tasks Completed This Week:", completed_tasks)
    print("Current Pending Tasks:", pending)


# OPTION 15 - RANDOM QUIZ.22


def random_quiz():

    print("\n===== RANDOM QUIZ =====")

    questions = [
        ("Which keyword is used to define a function?", "def"),
        ("Which symbol is used for comments?", "#"),
        ("Which data type stores multiple values?", "list"),
        ("Which function displays output?", "print"),
        ("Which keyword is used for a loop?", "for")
    ]

    question = random.choice(questions)

    print("Question:", question[0])

    answer = input("Enter your answer: ")

    if answer.lower().strip() == question[1]:
        print("Correct Answer! Well done!")

    else:
        print("Wrong Answer!")
        print("Correct Answer:", question[1])


# OPTION 16 - WEAK SUBJECT FINDER.23


def weak_subject_finder(user):

    print("\n===== WEAK SUBJECT FINDER =====")

    subject = input("Enter subject name: ").strip()

    if subject not in user["subjects"]:
        print("Subject not found! Add the subject first.")
        return

    mark = get_valid_number(
        "Enter your mark (0-100): ", 0
    )

    if mark > 100:
        print("Mark cannot be greater than 100!")
        return

    user["marks"][subject] = mark

    if mark < 50:
        print(subject, "is your weak subject.")
        print("Focus more on this subject!")

    else:
        print(subject, "is not a weak subject.")
        print("Keep up the good work!")


# OPTION 17 - SMART STUDY SUGGESTION.24

def smart_study_suggestion(user):

    print("\n===== SMART STUDY SUGGESTION =====")

    pending = [
        task for task in user["tasks"]
        if not task["completed"]
    ]

    weak_subjects = [
        subject for subject, mark in user["marks"].items()
        if mark < 50
    ]

    if weak_subjects:
        print("Focus on these weak subjects:")
        for subject in weak_subjects:
            print("-", subject)

    if len(pending) >= 5:
        print("You have many pending tasks.")
        print("Create a proper study timetable.")

    elif len(pending) > 0:
        print("Complete your pending tasks one by one.")

    else:
        print("All tasks completed! Great job!")

    if not weak_subjects:
        print("Keep revising all your subjects regularly.")



# OPTION 18 - MOTIVATION QUOTE.25

def motivation_quote():

    print("\n===== MOTIVATION QUOTE =====")

    quotes = [
        "Believe in yourself!",
        "Never give up!",
        "Dream big and work hard!",
        "Success comes from hard work!",
        "Every day is a new opportunity!"
    ]

    print(random.choice(quotes))



# OPTION 19 - DAILY CHALLENGE.26

def daily_challenge(user):

    print("\n===== DAILY CHALLENGE =====")

    today = get_today()

    challenges = [
        "Study Python for 30 minutes.",
        "Complete 3 study tasks today.",
        "Revise one difficult topic.",
        "Solve 5 programming problems.",
        "Learn 5 new Python concepts."
    ]

    if today not in user["challenges"]:
        user["challenges"][today] = random.choice(challenges)

    print("Your Today's Challenge:")
    print(user["challenges"][today])


# MAIN PROGRAM.27

users = load_users()

print("\n================================")
print("     SMART STUDY PLANNER")
print("================================")

print("1. Register")
print("2. Login")

account_choice = input("Enter your choice: ")

if account_choice == "1":

    username = registration(users)

elif account_choice == "2":

    username = login(users)

else:

    print("Invalid Choice!")
    username = None


# MAIN MENU.28

if username is not None:

    user = users[username]

    while True:

        print("\n========== SMART STUDY PLANNER ==========")

        print("1. Add Subject")
        print("2. View Subjects")
        print("3. Add Study Task")
        print("4. View Study Tasks")
        print("5. Mark Task as Completed")
        print("6. View Pending Tasks")
        print("7. Set Study Timer")
        print("8. Daily Study Progress")
        print("9. Study Streak")
        print("10. Exam Countdown")
        print("11. Subject Priority")
        print("12. Break Reminder")
        print("13. Daily Goal")
        print("14. Weekly Report")
        print("15. Random Quiz")
        print("16. Weak Subject Finder")
        print("17. Smart Study Suggestion")
        print("18. Motivation Quote")
        print("19. Daily Challenge")
        print("20. Exit")

        choice = get_valid_number(
            "\nEnter your choice: ", 1
        )

        if choice == 1:
            add_subject(user)

        elif choice == 2:
            view_subjects(user)

        elif choice == 3:
            add_task(user)

        elif choice == 4:
            view_tasks(user)

        elif choice == 5:
            complete_task(user)

        elif choice == 6:
            view_pending_tasks(user)

        elif choice == 7:
            study_timer(user)

        elif choice == 8:
            daily_progress(user)

        elif choice == 9:
            study_streak(user)

        elif choice == 10:
            exam_countdown()

        elif choice == 11:
            subject_priority(user)

        elif choice == 12:
            break_reminder()

        elif choice == 13:
            daily_goal(user)

        elif choice == 14:
            weekly_report(user)

        elif choice == 15:
            random_quiz()

        elif choice == 16:
            weak_subject_finder(user)

        elif choice == 17:
            smart_study_suggestion(user)

        elif choice == 18:
            motivation_quote()

        elif choice == 19:
            daily_challenge(user)

        elif choice == 20:

            save_users(users)

            print("\nThank you for using Smart Study Planner!")
            print("Keep Learning, Keep Growing!")

            break

        else:
            print("Invalid Choice! Select 1 to 20.")

        save_users(users)








