int n;
             cout<<"enter number:"<<endl;
             cin>>n;
             for(int i=1;i<=n;i++)
             {
                 if(i%2!=0)
                    continue;
                 cout<<i<<endl;
             }



int n;
             cout<<"enter number:";
             cin>>n;
             for(int i=1;i<=n;i++)
             {
                 if(i==5)
                    break;
                 cout<<i<<endl;


                 int n;
             char answer='y';
             while(answer=='y')
             {
                 cout<<"enter number:";
                 cin>>n;
                 if(n%2==0)
                    cout<<"even\n";
                 else
                    cout<<"odd\n";
                 cout<<"do you continue (y or n)";
                 cin>>answer;
             }




             int a;
             while(true)
             {
                 cout<<"enter number:";
                 cin>>a;
                 if(a%2==0)
                    cout<<"even\n";
                 else
                    cout<<"odd\n";
                 if(a==-1)
                    break;




  int n1,n2;
            cout<<"enter first number:"<<endl;
            cin>>n1;
            cout<<"enter second number:"<<endl;
            cin>>n2;

            for(int i=1;i<=n1;i++)
            {
                if(n1%i==0 && n2%i==0)
                    cout<<i<<endl;
            }





 for(int a=1;a<=10;a++){
                for(int b=1;b<=10;b++)
                    cout<<a*b<<"   ";
                cout<<endl;

            }


 int n=5;
            for(int x=1;x<=n;++x)
            {
                for(int y=0;y<n-x;++y)
                    cout<<" ";
               for(int j=0;j<x;++j)
                cout<<"*";
               cout<<endl;
            }



for(int a=1;a<=19;a++)
            {
                for(int b=1;b<=a;b++)
            cout<<"*";
           cout<<endl;
            }





            int tedad=0;

           for(int a=1;a<=1000;a+=2)
           {
               tedad++;
               cout<<tedad<<") "<<a<<endl;
           }





        int a,b=0;
           cout<<"enter number:";
           cin>>a;
           for(int x=1;x<=a;x++)
            if(a%x==0)
            b++;

           cout<<"number="<<b;
           if(b==2)
            cout<<"\n number is prime";
           else
            cout<<"\n number is not prime";



int a=10;
           while(a<=98)
           {
               if(a%2==0)
                cout<<a<<endl;
               a++;




int a=0;
           while(a<=100)
           {
               cout<<a<<endl;
               a++;






               int a;
                int b=0;
                cout<<"enter number:";
                cin>>a;

                for(int x=1;x<=a;x++)
                    if(a%x==0){
                    b=b+1;}
                    if(b==2)
                        cout<<"number one";
                    else
                        cout<<"morakab";






 int a=0,b=0;
             cout<<"enter number 1:";
             cin>>a;
             for(int x=1;x<=a;x++)
                if(a%x==0){
                        b=b+1;

                cout<<"maghsom alayh"<<a<<"="<<x<<endl;
                cout<<"tedad="<<b;





                
              int n,tedad=0,sum=0;

             cin>>n;

             for(int a=1;a<=n;a++)
                             if(n%a==0)
             {
                 tedad++;
                 sum+=a;
                 cout<<tedad<<")"<<a<<endl;

             }
             cout<<"tedad adad="<<tedad<<endl;
             cout<<"magmooe="<<sum;

                        
               
int num;
             int sum=0;
             int s=0;

             cout<<"enter number:";
             cin>>num;

             cout<<"magsom elayh"<<num<<"="<<endl;
             for(int x=1;x<=num;x++)
                if(num % x==0){
                sum=sum+1;
                s=s+x;
             cout<<x<<endl;}
             cout<<"tedad="<<sum<<endl;
             cout<<"sum magsom elayh="<<s;



 int a;
             cout<<"enter number:";
             cin>>a;

             for(int b=1;b<=a;b++)
             if(a % b==0) cout<<"maghsom elayh"<<a<<"="<<b<<endl;





float a,b;
            cout<<"welcome to BMI  "<<endl;
            cout<<"enter your height(meter): ";
            cin>>a;
            cout<<"enter your weight(kg): ";
            cin>>b;
            cout<<b/(a*a)<<endl;
            float bmi=b/(a*a);
            if(bmi>=40){
                cout<<"fat degree 3";}
            else if(bmi<=39.9 && bmi>=35) {
                cout<<"fat degree 2";}
            else if(bmi<=34.9 && bmi>=30){
                cout<<"fat degree 1";}
            else if(bmi<=29.9 && bmi>=25){
                cout<<"overweight";}
            else if(bmi<=24.9 && bmi>=18.5){
                cout<<"normal";}
            else if(bmi<18.5){
                cout<<"underweight";}



 int a,b;
        cout<<"mazrab:";
        cin>>a;
        cout<<"ta:";
        cin>>b;
        for(int p=0;p<=b;p+=a)
            cout<<p<<endl;




            if(a==1)
            cout<<"sautaray";
        else if(a==2)
            cout<<"sunday";
        else if(a==3)
            cout<<"monday";
        else if(a==4)
            cout<<"tuseday";
        else if(a==5)
            cout<<"wendsday";
        else if(a==6)
            cout<<"therthday";
        else if(a==7)
            cout<<"friday";
        else if(a<8 , a<0)
            cout<<"out of the week";



float a , b;

        cout<<"enter your number 1:";
        cin>>a;
        cout<<"number 2:";
        cin>>b;


        cout<<a<<"*"<<b<< "=" <<a*b <<endl;

        cout<<a<<"-"<<b<< "=" << a-b <<endl;

        cout<<a<<"/"<<b<< "=" << a/b <<endl;

        cout<<a<<"+"<<b<< "=" << a+b <<endl;





nt number;
     cout<<"enter your number";
     cin>>number;
      if(number>0)
        cout<<"posetive";
      else if(number< 0)
        cout<<"negetive";
      else if(number==0)
        cout<<"zero";




        
        

            


                
             



             

            
            


            
            
                    

             
