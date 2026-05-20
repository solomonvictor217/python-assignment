option = input("1. Recharge")
correct_pin = 1234
balance = 4000

if option == "1":
    pin = int(input("Enter your pin"))
    if pin == correct_pin:
        receiver_option = int(input("""
              1. Transfer to self
              2. transfer to another person
              """))
        if receiver_option == 1:
            amount = int(input("enter amount:"))
            
            if amount <= balance:
                print("amount recharge successfully")
            else:
                print("insufficient fund")
        
        else:
            print("invalid receiver option")
    else:
        
        print("incorrect pin")
else:
    
    print("invalid option")
