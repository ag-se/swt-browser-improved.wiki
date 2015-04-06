# Compiling the source code and Building a release

Although this is a maven project, the only supported way to build a release is by using IntelliJ IDEA as the pom.xml does not provide a packaging goal yet. All relevant IntelliJ configuration files are shared in the git repository including two artifact defintions, one for the binary and one for the sources.

But even without pre-defined configurations building the code is pretty straightforward as all required libraries are shared in git. One just has to declare source, resource, and lib folder (standard maven paths).
Currently the SWT is not included in the JAR file by choice to let the user choose the used version.

# Developing on the code

## Public API

![](http://s23.postimg.org/umirg2v87/browser_interfaces.jpg)



