### Dependencies

In addition to [git](https://git-scm.com) and [NodeJs](https://nodejs.org), [Sapo](https://github.com/dreossi/sapo) dependencies must also be satisfied.

### Downloading the source code

The source code of webSapo's last version can be downloaded from its git repository by issuing the following shell command:

```shell
# download the source code
git clone --recurse-submodules https://github.com/LucaDorigo/webSapo
```

The above command also downloads Sapo source code and creates a new directory in the execution path named `webSapo`.

<img src="/images/cloning.gif" width="50%"/>



### Building webSapo

Once the source code has been downloaded, the webSapo and the Sapo standalone application be built by using the following shell commands:

```shell
# enter the source directory
cd webSapo

# download dependencies and build webSapo and Sapo
npm run build
```

This process may take several minutes.


<img src="/images/building.gif" width="50%"/>
