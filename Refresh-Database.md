# Lets try refreshing database or you can say restore database from server1/vm1 to server2/vm2.

**VM1 - Azad**

**VM2 - oracle96**

## In VM1

<img width="941" height="640" alt="image" src="https://github.com/user-attachments/assets/733bb13c-550e-4a16-992c-b8bf5f58a8ec" />


## In VM2

<img width="872" height="653" alt="image" src="https://github.com/user-attachments/assets/db34feaa-319e-4ba2-a681-c383343e3932" />


**On checking, we have ORCL and PROD in VM1 and**
**only ORCL in VM2.**

**So, lets restore PROD from VM1 to VM2.**

# In VM1 

## We need to take backup of PROD database with archivelogs

