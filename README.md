# OIBSIP_TASK3_SQL_Injection

Project Report: SQL Injection Testing on DVWAProject Details
Internship: OIBSIP Cybersecurity Internship
Intern Name: Ayush Kumar Pandey
Testing Tool: DVWA (Damn Vulnerable Web Application)
Security Level: Low
Environment: Kali Linux Virtual Machine  Project GoalThe goal of this project was to test for SQL Injection vulnerabilities.  I used a local DVWA application to show how attackers can steal sensitive database information if user inputs are not properly secured.  System SetupThe testing environment was built using Kali Linux on VirtualBox.  The web server used was Apache2, running PHP version 8.4.22.  The database system was MariaDB version 11.8.6.  SQL Injection Attacks PerformedAttack 1: Bypassing Login
I used the payload 1' OR '1'='1 to bypass authentication.  This attack successfully revealed all five user accounts in the system: admin, gordonb, 1337, pablo, and smithy.  Attack 2: Finding the Database Version
I used the payload 1' UNION SELECT null, version()-- -.  This revealed the exact database version, which was 11.8.6-MariaDB-6 from Debian.  Attack 3: Stealing Passwords
I used the payload 1' UNION SELECT user, password FROM users-- -.  This attack successfully extracted all usernames along with their hidden (MD5 hashed) passwords.  Understanding the VulnerabilitySQL Injection happens when a website takes user input and puts it directly into a database command without checking or cleaning it first.  Here is an example of the vulnerable code:
# $id = $_GET['id'];
$query = "SELECT * FROM users WHERE user_id = '$id';";
# $stmt = $pdo->prepare("SELECT * FROM users WHERE user_id = ?");
$stmt->execute([$id]);
Disclaimer:
This project was completed in a safe, localized lab using DVWA strictly for learning purposes.  It was performed as a formal requirement for the OIBSIP Cybersecurity Internship. You should never perform these attacks on systems you do not own or have explicit permission to test
