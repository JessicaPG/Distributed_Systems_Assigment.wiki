In this phase we must focus on add operations and do not mind with purge log yet. 
It is very important to be aware of the synchronised mechanisms that would be implemented in the classes. 

Here are some commands to test locally the code with the scrips included on the *scripts* folder: 

`$ java -cp ../bin:../lib/* recipes_service.Server --phase1`

Check if `Log` and `TimestampVector` are correct adding a recipe. 

`$ ./start.sh 20004 --phase1`

Check the `Log` and `TimestampVector` of different users and it compares with `Log` and `TimestampVector` previously calculated. 
