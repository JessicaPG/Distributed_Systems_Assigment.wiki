First of all, the `purge` method on `Log` class should be implemented. Then, it would be necessary a serie of methods on the class `TimestampMatrix` that would help to achieved the desynchronisation of the clocks. 

Here are some commands to check the code locally: 

`$ ./start.sh 20004 15 --logResults -path ../results --noremove`

`$ ./start.sh 20004 3 --logResults -path ../results --menu`