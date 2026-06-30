# Gym-User-Management-System
 A Python program to manage gym members efficiently. Add, display, and search members by name, ID, or status. Built with OOP, it handles data cleanly, provides interactive user input, and demonstrates practical Python skills, making it perfect for GitHub or portfolio showcases.
import os
import time
import random
# 📌 الصنف (القالب)
class User:
    def __init__(self, first_name, last_name,ID,status):
        self.first_name = first_name
        self.last_name = last_name
        self.membership_ID= ID
        self.membership_status= status

# 📦 قائمة تخزن الـ objects
#طباعة معلومات المشتركة في GYM💪🏋️‍♂️
    def desply_Joint(self):
        print(f'first name :{self.first_name}')
        print(f'last name : {self.last_name}')
        print(f'ID :{self.membership_ID}')
        print(f'membership status : {self.membership_status}')
# ➕ إضافة مستخدم
def add_user():
    first_name_cheak= input('Enter first name: ').lower().strip()
    if first_name_cheak.isalpha():
        first_name=first_name_cheak
    else:
        print('ENTER LETER🔠')
        wait()
        clean()
        return
    last_name_cheak= input('Enter last name: ').lower().strip()
    if last_name_cheak.isalpha():
        last_name=last_name_cheak
    else:
        print('ENTER LETER🔠')
        wait()
        clean()
        return
    ID = random.randint(1,999)
    print(f'YOUR ID IS>>>👉:{ID}')
    status_chek= input('Enter status or click enter: ')
    if status_chek=='':
        status='inactive'
    else:
        status='active'
    print('✅ member added successfully')
    time.sleep(1)
    os.system('clear')
    return User(first_name,last_name,ID,status)
#دالة لحذف الواجهة🧽
def clean():
    os.system('clear')
#دالة لإنتظار⏳
def wait():
    time.sleep(3)
#القائمة التي تحتوي على لأوبجيكت (المشتركون في gym)
joint=[]
# 🔁 البرنامج الرئيسي
while True:
    try:
        choice = int(input('''
     💪USER MANAGEMENT🥊
Welcome to Gym Membership Management
Choose an Action:
1. Add new member
2. Display all members
3. Search for a member
4. Exit
Enter your choice:
>> '''))
    #معالجة لإدخال
        if choice == 1:
            clean()
            print('ok wait please')
            wait()
            joint.append(add_user())
        elif choice == 2:
            if joint:
                clean()
                for i in joint:

                    print(i.desply_Joint())
                    wait()
                    wait()
                    wait()
                    clean()
            else:
                print('❌the liste is empty❌')
                wait()
                clean()
        elif choice == 3:
            search=int(input('''
        👀Search by🔍:
1. Membership ID?
2. First Name?
3. Membership?
ENTER YOUR CHOICE :>>>
'''))
            if search==1:

                search_ID=int(input('Enter the membership ID to search:'))
                if 1<=search_ID<=999:
                    for i in joint:
                        if i.membership_ID==search_ID:


                            print("cheak.....🔍")
                            wait()
                            print(f'{i.desply_Joint()}')
                            wait()
                            wait()
                            break
                    else:
                        print('''member not found''')
                        wait()
                        clean()
                else:
                    print('The number is out of range ❌')
                    wait()

                    clean()
            elif search==2:
                search_first_name=input('Enter the first name to search:').lower().strip()
                if search_first_name.isalpha():
                    for i in joint:
                        if i.first_name==search_first_name:

                            print('cheak....🔍')
                            wait()
                            print(f'{i.desply_Joint()}')
                            wait()
                            wait()
                            wait()
                            clean()
                            break
                    else:
                        print('membear not found')
                        wait()
                        clean()
                else:
                    print('ENTER LETER🔠')
                    wait()
                    clean()
            elif search==3:
# ادخال حالة العضو(.strip تعمل على مسح الفرغات)
                search_membership=input('ENTER THE membership').lower().strip()
#.isalpha تعمل على تحقق من ان لإدخال نص
                if search_membership.isalpha():
                    found=False
                    for i in joint:
                        if i.membership_status==search_membership:
                            print('cheak🔍....')
                            wait()
                            print(f'{i.desply_Joint()}')
                            found=True
                    if not found:
                        print('membear not found')
                        wait()
                        clean()
                else:
                    print('ENTER LETER🔠')
                    wait()
                    clean()
            else:
                print('The number is out of range ❌')
            wait()
            clean()
        elif choice==4:
            print('The system is being stopped🚨')
            break
#(except،try)يعملان على تحقق ان قيمة مدخلة رقم 
        else:
            print('The number is out of range ❌')
            wait()
            clean()
    except ValueError:
        print("""❌ Just a number, come back""")
        wait()
        clean()
