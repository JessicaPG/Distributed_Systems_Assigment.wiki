The focus on this phase is on implementing all the necessary methods on `TSAESession...` classes and addRecipe method of `ServerData Class`.

Here are some commands to test the code locally:

`$ ./start.sh 20004 3 --menu --nopurge`

Run 3 servers and test `TestServer`

`$ ./start.sh 20004 15 --logResults --nopurge --noremove`

Run 15 servers and test `TestServer`

`$ ./start.sh 20004 15 --logResults -path ../results --nopurge --noremove`