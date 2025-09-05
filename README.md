# Basic-Follow-Up-Email-System
import smtplib
import time
import csv

# Function to send email
def send_email(subject, body, to_email):
    from_email = "your_email@example.com"
    password = "your_password"
    msg = f"Subject: {subject}\n\n{body}"
    
    server = smtplib.SMTP('smtp.gmail.com', 587)
    server.starttls()
    server.login(from_email, password)
    server.sendmail(from_email, to_email, msg)
    server.quit()

# Function to send follow-up email if no response
def follow_up_emails():
    with open('email_log.csv', 'r') as file:
        reader = csv.reader(file)
        for row in reader:
            email_sent_date = row[1]
            recipient = row[0]
            # Check if follow-up is needed (3 days after email sent)
            if time.time() - float(email_sent_date) > 259200:  # 259200 seconds = 3 days
                send_email("Follow-up", "Just checking in regarding my previous email.", recipient)
                print(f"Follow-up sent to {recipient}")

# Example of sending an initial email
send_email("Initial Email", "Hello, this is an automated email.", "recipient@example.com")

# Log the email sent time
with open('email_log.csv', 'a') as file:
    writer = csv.writer(file)
    writer.writerow(["recipient@example.com", str(time.time())])

# Run follow-up check every day
while True:
    follow_up_emails()
    time.sleep(86400)  # Check every 24 hours
