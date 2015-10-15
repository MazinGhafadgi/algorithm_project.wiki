Welcome to the algorithm_project wiki!
* create project using GitHub
* git clone project good instruction on this link (http://rogerdudler.github.io/git-guide/)
* mkdir -p src/main/scala
* mkdir -p src/test/scala
* build.sbt (cp  source dist) example cp ../shopping_cart/build.sbt ../algorithm_project/
* type SBT, then type compile and then run (main method required) or test-only (test required).


facts 
* An imperfect hash table can have key collisions. A key collision is the hash function mapping of different keys to the same position in a hash table. The worst-case lookup speed in an imperfect hash table is O(N) time, but far more typically is O(1), with O(m) time spent evaluating the hash.
