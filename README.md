# MOMO-SYSTEM#include<iostream>
using namespace std;
void call(){
cout <<"1 Send Money"<<endl;
cout <<"2 Withdraw"<<endl;
cout <<"3 Airtime and Bundles"<<endl;
cout <<"4 Make Payment"<<endl;
cout <<"5 Financial Services"<<endl;
cout <<"6 My Account"<<endl;
cout <<"7 Self Service"<<endl;
}
void sendmoney(){
    cout <<"Send Money"<<endl;
  cout <<"1 Telecel Cash User" << endl;
  cout <<"2 Other Networks"<<endl;
  cout <<"3 To Bank Account"<<endl;
  cout <<"4 E-Zwich"<<endl;
  cout <<"5 From Linked Bank Account"<<endl;
  cout <<"6 Unregistered Telecel Cash User"<<endl;
  cout <<"7 My Favorites"<<endl;
  cout <<"8 Cross Border Payment"<<endl;
  cout <<"0 Back"<<endl;
}
void withdraw(){
    cout <<"Withdraw"<<endl;
  cout <<"1 From Agent"<<endl;
  cout <<"2 From ATM"<<endl;
  cout <<"0 Back"<<endl;
}
void airtime(){
    cout <<"Airtime and Bundles"<< endl;
   cout <<"1 Buy Airtime"<<endl;
   cout <<"2 Data Bundles"<<endl;
   cout <<"3 Special Offers"<<endl;
   cout <<"4 Voice Offers"<<endl;
   cout <<"5 Data for other Network"<<endl;
   cout <<"6 Telecel IDD and Roaming Service"<<endl;
   cout <<"0 Back"<<endl;
}
void makepayment(){
    cout <<"Make Payment"<< endl;
cout <<"1 Pay Bill"<<endl;
cout <<"2 Pay Merchant"<<endl;
cout <<"3 Fun and Games"<<endl;
cout <<"4 Pay Small Small"<<endl;
cout <<"5 School Payment"<<endl;
cout <<"6 Generate Voucher"<<endl;
cout <<"7 To my Favorites"<<endl;
cout <<"8 My Approval"<<endl;
cout <<"0 Back"<<endl;
}
void financial(){
    cout <<"Financial Services"<<endl;
cout <<"1 Back Services"<<endl;
cout <<"2 Loans"<<endl;
cout <<"3 Insurance"<<endl;
cout <<"4 Pensions"<<endl;
cout <<"5 Saving"<<endl;
cout <<"0 Back"<<endl;
}
void myaccount(){
    cout <<"My Account"<<endl;
cout <<"1 Check Balance"<<endl;
cout <<"2 My Statement"<<endl;
cout <<"3 Account Information"<<endl;
cout <<"4 My Favorites"<<endl;
cout <<"5 Approvals"<<endl;
cout <<"6 Pending Transaction"<<endl;
cout <<"7 Direct Debit"<<endl;
cout <<"0 Back"<<endl;
}
void selfservices(){
    cout <<"Self Services" << endl;
cout <<"1 Change/Reset/unlock Pin"<<endl;
cout <<"2 Self-Reversal(Telecel Cash/Voucher)"<<endl;
cout <<"3 Request Reversal(Other Network)"<<endl;
cout <<"4 Help and Support"<<endl;
cout <<"5 Agent Locator"<<endl;
cout <<"0 Back"<<endl;
}
void Gmoney(){
cout <<"Choose the receiver"<<endl;
cout <<"1 To enter recipient number"<<endl;
cout <<"2 My list"<<endl;
}



int main()
{
    string dial="110";
    int pin = 1234;
    int choice;
    double amount;
    string refer;
    string number1;
    string number2;
    string account1;
    string account2;
    int code=2016;
    string contact="0502727527";
    cin >> dial;
    if(dial=="110"){
        call();
        cin >> choice;
    }
    else {
        cout <<"Connection problem or invalid MMI code"<<endl;
    }
    if (choice==1){
        sendmoney();
        cin >> choice;
        if (choice==1){
            cout <<"Enter Recipient Phone Number"<<endl;
            cin >> number1;
            cout <<"Re-enter Recipient Phone Number"<<endl;
            cin >> number2;
            if (number1==number2){
                cout <<"Enter Amount"<<endl;
                cin >> amount;
            cout <<"Enter Reference"<< endl;
           cin >> refer;
           cout <<"Dear customer you want to send "<< amount <<" to "<< number2 <<" with a reference "<< refer <<endl;
           cout <<"1.Confirm"<<endl;
           cout <<"2.Cancel"<<endl;
           cin >> choice;
           if(choice==1){
            cout <<"Enter Secret Pin"<<endl;
            cin >> pin;
            if (pin==4199){
               cout <<"Transaction Successful you have sent "<< amount <<" to the number"<< number2 <<" with the reference "<< refer <<endl;
            }
            else if (pin!=4199){
                    for(int tries=1;tries<2;tries++){
                        cout <<"Invalid Pin"<<endl;
                        cout <<"Re-enter the secret Pin"<<endl;
                        cin >> pin;
                        if(pin==4199){
                            cout <<"Transaction Successful you have sent "<< amount <<" to the number"<< number2 <<" with the reference"<< refer <<endl;
                        }
                              if (tries==1){
                cout <<"Sorry Incorrect Pin try again later"<<endl;
            }
            }
            }
            }
            }
            if(number2=="0502727527"){
                cout <<"Both parties of the transaction are the same identity" <<endl;
                cout <<"1 Retry"<<endl;
                cout <<"2 Cancel"<<endl;
                cin >> choice;}

            else {
            cout <<"Invalid Number"<<endl;
           }
            }
        }
        }
            if (choice==2){
                cout <<"Other Network"<<endl;
                cout <<"Please choose Network"<<endl;
                cout <<"1 MTN"<<endl;
                cout <<"2 AT-Money"<<endl;
                cout <<"3 G-Money"<<endl;
                cout <<"4 Ghana Pay"<<endl;
                cout <<"0 Back"<<endl;
                cin >> choice;
        if (choice==1){
                cout <<"Recipient's number"<<endl;
                cin >> number1;
                cout <<"Re-enter recipient's number"<<endl;
                cin >> number2;
                if (number1==number2){
                        cout <<"You have requested to send money to "<< number2 << endl;
                        cout <<"1 Confirm"<<endl;
                        cin >> choice;
                        if (choice==1){
                            cout <<"Enter amount"<<endl;
                            cin >> amount;
                            cout <<"Enter Reference"<<endl;
                            cin >> refer;
                        cout <<"Dear customer you want to send money to " << number2 <<" with the reference " << refer <<endl;
                        cout <<"1 Yes"<<endl;
                        cout <<"2 No" << endl;
                        cin  >> choice;
                        }
                        else {
                            cout <<"Incorrect Option"<<endl;
                        }


                        if (choice==1){
                            cout <<"Enter secret Pin"<<endl;
                            cin >> pin;
                            if (pin==4199){
                                cout <<"Transaction is Successful you have sent an amount of " << amount <<endl;
                                cout <<"To " << number2 <<" with the reference"<<endl;
                            }
                            else if (pin!=4199){
                                for (int tries=1;tries<2;tries++){
                                    cout <<"Re-enter secret Pin"<<endl;
                                    cin >> pin;
                                    if (pin==4199){
                                        cout <<"Transaction is Successful you have sent an amount of " << amount <<endl;
                                        cout <<" to " << number2 <<" with the reference"<<endl;
                                    }
                                    if (tries==1){
                                        cout <<"Incorrect Pin Try  Again Later"<<endl;
                                    }
                                }
                            }
                        }
                         else if(choice==2){
                    cout <<"Transaction has been cancel"<<endl;
                }
                else {
                    cout <<"Incorrect Selection"<<endl;
                }

                }
                else {
                    cout <<"Invalid Number"<<endl;
                }



        }
        if  (choice==2){
             cout <<"Recipient's number"<<endl;
                cin >> number1;
                cout <<"Re-enter recipient's number"<<endl;
                cin >> number2;
                if (number1==number2){
                        cout <<"You have requested to send money to "<< number2 << endl;
                        cout <<"1 Confirm"<<endl;
                        cin >> choice;
                        if (choice==1){
                            cout <<"Enter amount"<<endl;
                            cin >> amount;
                            cout <<"Enter Reference"<<endl;
                            cin >> refer;
                        }

                        cout <<"Dear customer you want to send money to " << number2 <<" with the reference " << refer <<endl;
                        cout <<"1 Yes"<<endl;
                        cout <<"2 No" << endl;
                        cin  >> choice;
                        if (choice==1){
                            cout <<"Enter secret Pin"<<endl;
                            cin >> pin;
                            if (pin==4199){
                                cout <<"Transaction is Successful you have sent an amount of " << amount <<endl;
                                cout <<" to " << number2 <<" with the reference"<<endl;
                            }
                            else if (pin!=4199){
                                for (int tries=1;tries<2;tries++){
                                    cout <<"Re-enter secret Pin"<<endl;
                                    cin >> pin;
                                    if (pin==4199){
                                        cout <<"Transaction is Successful you have sent an amount of " << amount <<endl;
                                        cout <<" to " << number2 <<" with the reference"<<endl;
                                    }
                                    if (tries==1){
                                        cout <<"Incorrect Pin Try  Again Later"<<endl;
                                    }
                            }
                            }
                            }
                            }
                else {
                    cout <<"Invalid Number"<<endl;
                }
                }
             if (choice==3) {
                Gmoney();
                cin >> choice;

             if(choice==1){
                cout <<"Recipient's number"<<endl;
                cin >> number1;
                cout <<"Re-enter recipient's number"<<endl;
                cin >> number2;
                if (number1==number2){
                        cout <<"You have requested to send money to "<< number2 << endl;
                        cout <<"1 Confirm"<<endl;
                        cin >> choice;
                        if (choice==1){
                            cout <<"Enter amount"<<endl;
                            cin >> amount;
                            cout <<"Enter Reference"<<endl;
                            cin >> refer;
                        cout <<"Dear customer you want to send money to " << number2 <<" with the reference " << refer <<endl;
                        cout <<"1 Yes"<<endl;
                        cout <<"2 No" << endl;
                        cin  >> choice;
                        }
                        else {
                            cout <<"Incorrect Option"<<endl;
                        }


                        if (choice==1){
                            cout <<"Enter secret Pin"<<endl;
                            cin >> pin;
                            if (pin==4199){
                                cout <<"Transaction is Successful you have sent an amount of " << amount <<endl;
                                cout <<"To " << number2 <<" with the reference"<<endl;
                            }
                            else if (pin!=4199){
                                for (int tries=1;tries<2;tries++){
                                    cout <<"Re-enter secret Pin"<<endl;
                                    cin >> pin;
                                    if (pin==4199){
                                        cout <<"Transaction is Successful you have sent an amount of " << amount <<endl;
                                        cout <<" to " << number2 <<" with the reference"<<endl;
                                    }
                                    if (tries==1){
                                        cout <<"Incorrect Pin Try  Again Later"<<endl;
                                    }
                                }
                            }
                        }
                         else if(choice==2){
                    cout <<"Transaction has been cancel"<<endl;
                }
                else {
                    cout <<"Incorrect Selection"<<endl;
                }

                }
                else {
                    cout <<"Invalid Number"<<endl;
                }
             }
            if(choice==2){
                cout <<"Display list Of Numbers"<<endl;
            }

             }
             if(choice==4){
                cout <<"Enter Account Number"<<endl;
                cin >> account1;
                cout <<"Re-enter Account Number"<<endl;
                cin >> account2;
                if (account1==account2){
                        cout <<"You have requested to send money to the account with number "<< account2 << endl;
                        cout <<"1 Confirm"<<endl;
                        cin >> choice;
                        if (choice==1){
                            cout <<"Enter amount"<<endl;
                            cin >> amount;
                            cout <<"Enter Reference"<<endl;
                            cin >> refer;
                        cout <<"Dear customer you want to send money to " << number2 <<" with the reference " << refer <<endl;
                        cout <<"With an estimated amount of "<< amount << endl;
                        cout <<"1 Yes"<<endl;
                        cout <<"2 No" << endl;
                        cin  >> choice;
                        }
                        else {
                            cout <<"Incorrect Option"<<endl;
                        }


                        if (choice==1){
                            cout <<"Enter  Account Code"<<endl;
                            cin >> code;
                            if (pin==2016){
                                cout <<"Transaction is Successful you have sent an amount of " << amount <<endl;
                                cout <<"To the account " << account2 <<" with the reference "<< refer <<endl;
                            }
                            else if (code!=2016){
                                for (int tries=1;tries<2;tries++){
                                    cout <<"Re-enter Account code"<<endl;
                                    cin >> code;
                                    if (code==2016){
                                        cout <<"Transaction is Successful you have sent an amount of " << amount <<endl;
                                        cout <<"To the account number" << account2 <<" with the reference"<<endl;
                                        break;
                                    }
                                    if (tries==1){
                                        cout <<"Incorrect Pin Try  Again Later"<<endl;
                                    }
                                }
                            }
                        }
                         else if(choice==2){
                    cout <<"Transaction has been cancel"<<endl;
                }
                else {
                    cout <<"Incorrect Selection"<<endl;
                }

                }
                else {
                    cout <<"Invalid Number"<<endl;
                }


             }
             if(choice==0){
                sendmoney();
                cin >> choice;
             }

            }



         if(choice==3){
            cout <<"Select your Bank starting with: " << endl;
            cout <<"1 A-D"<<endl;
            cout <<"2 E-F"<<endl;
            cout <<"3 G-R"<<endl;
            cout <<"4 S-Z"<<endl;
            cout <<"0 Back"<<endl;
            cin >> choice;
            if (choice==1){
                    cout <<"Select Bank"<<endl;
                cout<<"1 Access Bank"<<endl;
                cout<<"2 ADB"<<endl;
                cout<<"3 ADVANS GHANA S&L"<<endl;
                cout<<"4 Absa"<<endl;
                cout<<"5 Bank Of Africa"<<endl;
                cout<<"6 CAL Bank"<<endl;
                cout<<"7 CBG"<<endl;
                cout<<"8 ARB Apex Bank"<<endl;
                cout<<"9 Affinity"<<endl;
                cout<<"10 Adehyeman S&L"<<endl;
                cout<<"11 Best Point"<<endl;
                cout<<"0 Back"<<endl;
                cin >> choice;}
         }



return 0;
}
