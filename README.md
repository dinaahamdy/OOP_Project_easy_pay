import mysql.connector
import datetime

# Connect to MySQL Server
db = mysql.connector.connect(
    host="localhost",
    user="root",
    passwd="root"
)
cursor = db.cursor()

# Create the database if it doesn't exist
cursor.execute("CREATE DATABASE IF NOT EXISTS accounts")
cursor.execute("USE accounts")

# Create the clients table
cursor.execute("""
CREATE TABLE IF NOT EXISTS user_information (
    name VARCHAR(50),
    age INT,
    balance FLOAT,
    phone_number VARCHAR(11),
    national_id BIGINT,
    account_number INT AUTO_INCREMENT PRIMARY KEY
)
""")

# Insert data into user information
sql = """
INSERT INTO user_information (name, age, balance, phone_number, national_id)
VALUES (%s, %s, %s, %s, %s)
"""
data = [
    ("Dina", 20, 20000.56, "01052369875", 1239666112013),
    ("jana", 15, 150000, "01001975761", 5274531222232),
    ("basmala", 19, 10000.36, "01000200145", 2582012102236),
    ("asmaa", 19, 23000,"01000366602",1120036985559)
]
#cursor.executemany(sql, data)

# Create the transfer table
cursor.execute("""
CREATE TABLE IF NOT EXISTS transfer (
    amount FLOAT,
    date VARCHAR(10),
    account_number INT,
    account_number_reciever INT
)
""")

# Create withdraw and deposit table
cursor.execute("""
CREATE TABLE IF NOT EXISTS withdraw_deposit (
    transaction_id INT AUTO_INCREMENT PRIMARY KEY,
    amount FLOAT,
    date VARCHAR(10),
    account_number INT,
    d_or_w VARCHAR(1)
)
""")

class Bank_Account:
    def __init__(self, account_number):
        self.account_number = account_number
        self.date = datetime.datetime.now()

    def deposit(self, amount):
        sql = """
        INSERT INTO withdraw_deposit (amount, date, account_number, d_or_w)
        VALUES (%s, %s, %s, 'd')
        """
        data = (amount, self.date, self.account_number)
        cursor.execute(sql, data)
        cursor.execute("UPDATE user_information SET balance = balance + %s WHERE account_number = %s", (amount, self.account_number))
        self._print_balance()

    def withdraw(self, amount):
        cursor.execute(f"SELECT balance FROM user_information WHERE account_number=  {self.account_number}")
        result=cursor.fetchone()
        
        
        if amount < result[0]:
            sql = """
        INSERT INTO withdraw_deposit (amount, date, account_number, d_or_w)
        VALUES (%s, %s, %s, 'w')
        """

            data = (amount, self.date, self.account_number)
            cursor.execute(sql, data)
            cursor.execute("UPDATE user_information SET balance = balance - %s WHERE account_number = %s AND balance >= %s", (amount, self.account_number, amount))
            self._print_balance()
        else:
            print(f"can not withdraw this {amount}")

    def transfer(self, receiver_account_number, amount):
        cursor.execute(f"SELECT balance FROM user_information WHERE account_number= {self.account_number}")
        result=cursor.fetchone()
        
        
        if amount< result[0]:
             sql = """
             INSERT INTO transfer (amount, date, account_number, account_number_reciever)
             VALUES (%s, %s, %s, %s)
        """
             data = (amount, self.date, self.account_number, receiver_account_number)
             cursor.execute(sql, data)
             cursor.execute("UPDATE user_information SET balance = balance - %s WHERE account_number = %s", (amount, self.account_number))
             cursor.execute("UPDATE user_information SET balance = balance + %s WHERE account_number = %s", (amount, receiver_account_number))
             self._print_balance()
        else:
            print(f"can not transfer this {amount}")

    def show_details(self):
        cursor.execute("SELECT * FROM user_information WHERE account_number = %s", (self.account_number,))
        result = cursor.fetchone()
        print(result)

    def _print_balance(self):
        cursor.execute("SELECT balance FROM user_information WHERE account_number = %s", (self.account_number,))
        result = cursor.fetchone()
        print(f"Your balance = {result[0]}")

# Main code
try:
    account_num=int(input("enter the account number"))
    user_selection = int(input("***** Welcome to our system *****\nSelect the number of the operation you want to perform:\n1. Transfer\n2. Deposit\n3. Withdraw\n4. Display your details\n"))
    
    account_1 = Bank_Account(account_num)

    if user_selection == 1:
        amount = float(input("Enter the amount you want to transfer: "))
        to_account_number = int(input("Enter the account number to transfer to: "))
        account_1.transfer(to_account_number, amount)
    elif user_selection == 2:
        amount = float(input("Enter the amount you want to deposit: "))
        account_1.deposit(amount)
    elif user_selection == 3:
        amount = float(input("Enter the amount you want to withdraw: "))
        account_1.withdraw(amount)
    elif user_selection == 4:
        account_1.show_details()

    db.commit()
finally:
    db.close()
