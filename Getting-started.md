Most MetriDoc projects consist of a job and optionally some kind of view.  The jobs are written in groovy and ran by the MetriDoc command line interface or with straight groovy, while the views are grails plugins.  Metridoc makes no assumptions about how the data is viewed, so the views provided in our repository could be considered more as examples / optional as opposed to the authoritative view of MetriDoc data.  Additionally, some of the views are fairly Penn specific and may require some programmatic intervention to install in other institutions.  Since metridoc generally targets a relational database as its ultimate destination, any technology can be used to display and output its data.

### Requirements ###
* Java 7

### Recommended ###
* nix system
* MySql as target database

Some effort has been put into testing MetriDoc on Windows.  It does build and pass all unit tests on Windows, but has not been used in production.  

#### MetriDoc Command Line

The quickest way to get started is with the command line interface.  If you have access to a bash enabled terminal, you can call `curl -s https://raw.github.com/metridoc/metridoc-job/master/install-mdoc.sh | sh`.  This will download and install the command line utility under `HOME/.metridoc/cli`.  Going forward, you can use this script to upgrade metridoc as well.  So instead of coming here to copy and paste the curl command, you could put the following into you `.bash_profile`

```bash
function upgradeMetridoc {
	curl -s https://raw.github.com/metridoc/metridoc-job-cli/master/src/etc/install-mdoc.sh | sh
}
```

If you would prefer to use the binary, you can download the binary distribution from bintray [here](https://bintray.com/upennlib/metridoc-distributions) or build the project directly.  To build the command line utility, issue the following commands:

```bash
git clone https://github.com/metridoc/metridoc-job-cli.git
cd metridoc-job-cli
./gradlew installApp
```  

After running these steps, the command line utility will be available in `build/install/mdoc`.  Set your PATH variable to `build/install/mdoc/bin` and you will be ready to go.

To make sure mdoc is working simply type `mdoc` on the command line.  You should get some usage information.  

#### Running a Script

`mdoc` is nothing more than a groovy wrapper with some extra libraries.  So anything you can do in groovy you can do in with `mdoc`.  Therefore the simplest hello world script would be `println "Hello World"`.  Assuming you put this into the file `hello.groovy`, you could run `mdoc hello.groovy`.





        