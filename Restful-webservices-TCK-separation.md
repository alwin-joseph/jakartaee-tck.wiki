In this page I have tried to propose a feasible way of separating jaxrs tck from the jakartaee-tck repo.

I have moved the required sources to [https://github.com/alwin-joseph/jaxrs-api/tree/jaxrs-tck](https://github.com/alwin-joseph/jaxrs-api/tree/jaxrs-tck), and tried building the jaxrs standalone TCK from the new repo (done step1 & step 2). It works.

Step 1 : Move all below jaxrs related files to jaxrs-api repo (at jaxrs-api) from jakartaee-tck repo.

* -src/com/sun/ts/tests/jaxrs/
* -src/com/sun/ts/tests/common/ (common folder)
* -src/com/sun/ts/lib/ (common folder)
* -src/com/sun/ts/tests/servlet/common/util/Data.java (can create one exclusively for jaxrs to remove this dependency)
* -install/jaxrs 
* -bin/xml (common folder)
* -user_guides/jaxrs
* -release/tools/jaxrs.xml
* -release/tools/build.xml (common file)
* -release/tools/build-utils.xml  (common file)
* -release/tools/common.xml (common file)
* -lib/  (common folder)
* -LICENSE.md
* -docker/build_standalonetck.sh 

Step 2 : build the standalone TCK from the new jaxrs-api repo using jaxrs-api/jaxrs-tck/docker/build_standalonetck.sh


Step 3(conditional: if the platform bundle needs to have the jaxrs tests) : While building the platform TCK from jakartaee-tck repo, copy the jaxrs source from jaxrs-api repo to match the current folder structure. 


Points to be noted:

1.  There are several common files and folders that were copied which is also used for other tcks. Some of those can be modified to exclusively be used for jaxrs so as to remove duplicate code. 

2.  If this approach is followed the jaxrs-tck source code in jaxrs-api project as jaxrs-api/jaxrs-tck cannot undergo serious changes(for eg move to maven) as it is still required to be copied for platform tck build/run which will continue to use old way of building and running tests unless the same changes happen in platform tck too.

3.  This approach will not alter the current jaxrs tests that are run in standalone and platform TCK.  We will adhere to : "Any test in platform folder (and 2.1 platform folder) is not possible to be a part of the standalone TCK bundle and would be needed to be a part of the platform TCK" which is the current way.


Allow platform jaxrs tests to be run outside platform TCK bundle ?

- We can look for a way to run the platform jaxrs tests also using the new jaxrs tck by passing some appropriate parameter. This would mean jaxrs will not be included in the platform TCK. The jaxrs tck should be used to run the platform jaxrs tests. Is this approach acceptable?
The advantage of this way is that we can completely isolate jaxrs tests from the jakartaee-tck repo. The downside is that we should modify the current process of platform runs stating that jaxrs tck also run for platform spec along with platform TCK.




Need more comments & suggestions 