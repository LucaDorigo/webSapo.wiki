## Dependencies

In addition to [git](https://git-scm.com), [NodeJs and npm](https://nodejs.org), 
[Sapo](https://github.com/dreossi/sapo) dependencies must also be satisfied.

When these dependencies are met, you can download and compile webSapo by issuing the following shell commands:
```
#download the source code
git clone --recurse-submodules https://github.com/LucaDorigo/webSapo

#enter the source directory
cd webSapo

#install dependencies
(npm install && cd client && npm install && npm run git-info)

#build Sapo
(cd sapoCore && cmake . && make)
```