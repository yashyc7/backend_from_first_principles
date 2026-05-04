DNS  server 

a records = to point particular ip (public ip address we need here)
c records = to point particular domain name 


to configure here 
in ec2 we can get that ipv4

and in the security groups we can allow the ports which are accessible over the internet . 

reverse proxy : 
a server which sits in the front of the other server which manages redirect , configs from a centrailsed place 

we can use nginx for that the code can look like this 

![alt text](image.png)


we can use certbot to assign ssl certificates automatically  

it listening on port to 80(http) and redirecting the request to 443(https) so that connection should be secure > 


to see the manged process use command  pm2 list 

![alt text](image-1.png)

we can see two processes running one is backened and one is frontend 


if we wanted to get useres information online use curl command for users api 

![alt text](image-2.png)




how request travels 

1. goes to dns server 
2. goes to aws server since its pointed to that public ip we got from the ec2 public ipv4 
3. firewall allows it 
4. reaches aws instance 
5. where we see the reverse proxy(nginx)
6. finally reaches localhost of that instance where the server is running at . 


CORS : 
a security policy of browsers which restricts javascript code to call external apis which is not same as current domain 


1. why can't we write backend logic into frontend?
Ans :  because of the security reasons  and performance reasons because a backend has to read files and write files from the host computer and logs file (CRUD operations) some vuleranable backend code can leak sensitive data to external non trustful sources


2. you cant call external api's unless you have appropriate CORS headers 


3. DATBASES DRIVERS are needed in backend to connect with databases 

4. it creates pool so that the databases don't need to create the database connection again and again 
and can use the existing one. 

5. frontend would lag if more computational task is done on frontend . 