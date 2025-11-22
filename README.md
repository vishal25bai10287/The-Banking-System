# The-Banking-System
#DISCLAIMER : This is a human generated Banking system demo using Python , Do not use this for Real Life Financial Transactions! 
#<br>
#Thank You.
#<br>
print( ' BANK of VELLORE INSTITUTE OF TECHNOLOGY BHOPAL UNIVERSITY ')
balance = 0
while True :
    print(" \n ----BanKing System Menu----")
    print(' 1>  Deposit INR')
    print(' 2>  Withdraw INR')
    print(' 3>  Check your account Balance')
    print(' 4>  Exit menu')
    choice= input (" Enter Choice [1-4] \n  ")
    if (choice == '1') :
        try:
            deposit_amount = float(input('Enter the amount you  want to deposit  ='))
            if deposit_amount > 0 :
                balance = balance + deposit_amount 
                print(' your money Deposited Successfully!! ',' New Balance =', balance)
            else:
                print('Invalid Amount ; Money must be Positive ')
        except ValueError :
            print('Invalid input , PLEASE! Enter a number =')
    if choice =='2' :
        try:
            withdraw_amount = float (input('Enter amount you want to  WITHDRAW = '))
            if withdraw_amount > 0:
                if balance>= withdraw_amount :
                    balance -= withdraw_amount # balance = balance - withdraw_amount
                    print('WIthdrew Successfullly!! \n', 'Current Balance= ',balance)
                else:
                    print('Insufficient Bank  Balance ')
            else:
                 print('Money cannot be NEGATIVE!!')
        except ValueError:
            print('Invalid input!  Please Enter a valid Input')
    elif choice =='3':
        print("Current Balance =", balance )
    elif choice =='4':
        print('Thank YOU!!')
        break
    else:
        print('Invalid choice')
