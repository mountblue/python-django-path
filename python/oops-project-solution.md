# Potential Solution for Bank Account project


```python
"""
BANK ACCOUNT SCENARIO
"""
class BankAccount:
    
    def __init__(self, name, balance):
        """
        constructor to create account with name and balance
        """
        self.name = name
        self.balance = balance

    def deposit(self, amount):
        """
        credits amount to a account
        """
        self.balance += amount
        print(amount, " deposited successfully.")

    def withdraw(self, amount):
        """
        debits amount from a account if there is sufficient amount
        """
        if amount <= self.balance:
            self.balance -= amount
            print(amount, " withdrawn successfully.")
        else:
            print("Insufficient balance!")
    
    def check_balance(self):
        """
        prints balance 
        """
        print("Current balance: Rs.", self.balance)

# creating an acount
account1 = BankAccount("PERSON", 1000)
account1.deposit(500)
account1.withdraw(300)
account1.check_balance()
```
- After tasks :

```python
class BankAccount:
    # Minimum balance rule
    MINIMUM_BALANCE = 100

    def __init__(self, name, balance=100):
        """
        creates account with minium balance
        """
        self.name = name
        self._balance = balance  # Private variable

    def deposit(self, amount):
        """
        amount is credited to an account
        """
        self._balance += amount
        print(f"₹{amount} deposited successfully.")

    def withdraw(self, amount):
        """
        checks minimum balance limit and account balance
        to withdraw the money from the acount"""
        if amount <= 0:
            print("Invalid withdrawal amount.")

        elif self._balance - amount < BankAccount.MINIMUM_BALANCE:
            print("Withdrawal denied! Minimum balance of ₹100 must be maintained.")

        else:
            self._balance -= amount
            print(f"₹{amount} withdrawn successfully.")

    def check_balance(self):
        """
        prints balance
        """
        print(f"{self.name}'s Current Balance: Rs.{self._balance}")

    def transfer_money(self, other_account, amount):
        """
        transfer money from one account to account
        """

        if amount <= 0:
            print("Invalid transfer amount.")
            return

        if self._balance - amount < BankAccount.MINIMUM_BALANCE:
            print("Transfer failed! Minimum balance rule violated.")
            return

        self._balance -= amount
        other_account._balance += amount

        print(f"₹{amount} transferred from {self.name} to {other_account.name}.")


# PERFORMING TASKS        

# Create two accounts
account1 = BankAccount("PERSON1", 1000)
account2 = BankAccount("PERSON2", 500)

# Check balances of both accounts
account1.check_balance()
account2.check_balance()

# Deposit
account1.deposit(500)

# Withdraw
account1.withdraw(300)

# Transfer money
account1.transfer_money(account2, 400)

# Final balances
account1.check_balance()
account2.check_balance()
```
