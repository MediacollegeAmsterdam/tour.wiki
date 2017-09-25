## Easy projects for you to start with

Image | title/link | Description | Contributor(s)
--- | --- | --- | ---
![icon100x100](http://snoh.hosts.ma-cloud.nl/projects/tour/protoytpe360_viewer/icon.png) |[code_example]  | ShowCase New Features |  Hjalmar Snoep


---------------------
[//]: # (These are reference links used in the body)

   [code_example]: <http://snoh.hosts.ma-cloud.nl/projects/tour/protoytpe360_viewer/index.html>

## Enable SphereMode

      function panoramaEnable() {
            // Als op de button wordt geklikt:
            if(panoSphere.getSphereMode()==true)
            {
                panoSphere.setSphereMode(false);
                document.getElementById("sphereButton").innerHTML ='Zet SphereModus aan' ;

            }  else
            {
                panoSphere.setSphereMode(true);
                document.getElementById("sphereButton").innerHTML ='Zet SphereModus uit' ;
            }

### Code by: Jesse De jong
### Edit by: Dalí Klaassen