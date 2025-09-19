# comp163-personal-portfolio




first comp163 assignment 
# ==========================================================
# Personal Academic & Life Portfolio
# Author: Kimora James 
# Description: This program stores and organizes academic,
# personal, and financial data using strings, lists, tuples,
# sets, and dictionaries. It also performs calculations 
# for GPA, budgets, and more using the specified values.
# ==========================================================

# ===== 1. PERSONAL INFORMATION =====
full_name = "Kimora James"
student_email = "kejames2@ncat.edu"
hometown = "Washington, DC"
graduation_semester = "Spring 2029"
major = "Computer Science"

# ===== 2. ACADEMIC DATA =====
current_courses = ["COMP 163", "MATH 131", "ENG 0IJ", "HIS 106", GEEN111, FRST101]
completed_courses = []
credit_hours = []
gpa_history = []

# ===== 3. CONTACT INFORMATION =====
emergency_contact = ("Mom", "Kevonya Dickens", "2026443716")
home_address = ("3603 Hansberry ct ne ", "Washington, Dc", "20018")
instagram_info = ("Instagram", "@kimoraevelynn", 312)
twitter_info = ("Twitter", "@kimoraevelynn", 127)
birthday = ("Birthday", 4, 11, 2007)

# ===== 4. INTEREST TRACKING =====
current_skills = {"Hairstyling", "", "Problem solving", "Time management", "Photography"}
skills_to_learn = {"JavaScript", "Data structures", "Git", "Web design", "Public speaking"}
career_interests = {"Software development", "Web development", "AI engineering", "Computer engineering"}
hobbies = {"Shopping", "Photography", "Reading", "Painting", "Music"}
entertainment_backlog = {"Beyonce", "Marvel movies", "Tangled", "Lil Durk", "Memento"}

# ===== 5. ORGANIZATIONAL MAPPING =====
course_credits = {
    "COMP 163": 
    "MATH 150": 
    "ENG 101": 
    "HIS 105": 
}

course_professors = {
    "COMP 163": "Prof. Rhodes",
    "MATH 131": "Dr. R",
    "ENG 0IJ": "Prof. Jefferson",
    "HIS 106": "Prof. Devoe"
    GEEN 111": "Dr. Parrish"
    FRST 101": "Prof. Anderson"
}

course_rooms = {
    "COMP 163": "M-Eric 300",
    "MATH 131": "Marteena 222",
    "ENG OIJ": "online",
    "HIS 106": "online"
    GEEN 111": "Mcnair 240"
    FRST 101": "online"
}

monthly_budget = {
    "Food": 150,
    "Entertainment": 75,
    "Books": 0,
    "Transportation": 85
}

study_hours_per_subject = {
    "Programming": 10,
    "Math": 5,
    "English": 4,
    "History": 3,
    "Engineering": 4,
    "College Success": 1,
}

contact_directory = {
    "Mom": "202-644-3716",
    "Roommate": "336-555-7821",
    "Academic Advisor": "336-2854-213"
}

# ===== 6. REQUIRED CALCULATIONS =====

# a. Total current credits
total_credits = sum(credit_hours)

# b. Cumulative GPA
cumulative_gpa = round(sum(gpa_history) / len(gpa_history), 2)

# c. Count of completed courses
completed_courses_count = len(completed_courses)

# d. Total weekly study hours
total_study_hours = sum(study_hours_per_subject.values())

# e. Academic load = credits + study hours
academic_load = total_credits + total_study_hours

# f. Monthly budget total
monthly_budget_total = sum(monthly_budget.values())

# g. Daily food budget
daily_food_budget = round(monthly_budget["Food"] / 30, 2)

# h. Annual projection
annual_budget = monthly_budget_total * 12

# i. Study cost per hour
study_cost_per_hour = round(monthly_budget["Books"] / total_study_hours, 2)

# ===== 7. ANALYTICS CALCULATIONS =====

# a. Total social media followers
total_followers = instagram_info[2] + twitter_info[2]

# b. Skills comparison
skills_have = len(current_skills)
skills_want = len(skills_to_learn)

# c. Contact directory size
contact_count = len(contact_directory)

# d. Entertainment backlog count
backlog_count = len(entertainment_backlog)

# e. Academic workload = total weekly time commitments
academic_workload = academic_load  # credits + study hours

# ===== FORMATTED OUTPUT =====
print("======")
print("=" * 58)
print("              PERSONAL ACADEMIC & LIFE PORTFOLIO")
print("=" * 58)
print("======")
print(f"Student: {full_name} | Email: {student_email}")
print(f"From: {hometown} | Graduating: {graduation_semester}")
print(f"Major: {major}")
print("=== ACADEMIC PROFILE ===")
print(f"Current Semester: {total_credits} credits across {len(current_courses)} courses")
print(f"Cumulative GPA: {cumulative_gpa}")
print(f"Weekly Study Time: {total_study_hours} hours")
print(f"Academic Investment: ${study_cost_per_hour} per study hour")
print("⏎")
print("Current Courses:")
print(f"{current_courses[0]} - {course_credits[current_courses[0]]} credits - {course_professors[current_courses[0]]} - {course_rooms[current_courses[0]]}")
print(f"{current_courses[1]} - {course_credits[current_courses[1]]} credits - {course_professors[current_courses[1]]} - {course_rooms[current_courses[1]]}")
print(f"{current_courses[2]} - {course_credits[current_courses[2]]} credits - {course_professors[current_courses[2]]} - {course_rooms[current_courses[2]]}")
print(f"{current_courses[3]} - {course_credits[current_courses[3]]} credits - {course_professors[current_courses[3]]} - {course_rooms[current_courses[3]]}")
print("⏎")
print("=== PERSONAL DEVELOPMENT ===")
print(f"Current Skills: {current_skills}")
print(f"Learning Goals: {skills_to_learn}")
print(f"Career Interests: {career_interests}")
print(f"Skills Currently Have: {skills_have}")
print(f"Skills Want to Learn: {skills_want}")
print("⏎")
print("=== FINANCIAL OVERVIEW ===")
print(f"Monthly Budget: ${monthly_budget_total}")
print(f"Food: ${monthly_budget['Food']} (${daily_food_budget}/day)")
print(f"Entertainment: ${monthly_budget['Entertainment']}")
print(f"Books: ${monthly_budget['Books']}")
print(f"Transportation: ${monthly_budget['Transportation']}")
print(f"Annual Projection: ${annual_budget}")
print("⏎")
print("=== CONNECTIONS & CONTACTS ===")
print(f"Emergency Contact: {emergency_contact[1]} ({emergency_contact[0]}) - {emergency_contact[2]}")
print(f"Home Address: {home_address[0]}, {home_address[1]}, {home_address[2]}")
print(f"Social Media Presence: {total_followers} followers across 2 platforms")
print(f"Key Contacts: {contact_count} people in directory")
print("⏎")
print("=== LIFE STATISTICS ===")
print(f"Total Courses Completed: {completed_courses_count}")
print(f"Current Academic Load: {academic_workload} weekly commitments")
print(f"Entertainment Backlog: {backlog_count} items")
print(f"Current Hobbies: {len(hobbies)} activities")
print("=" * 58)
print("======")

