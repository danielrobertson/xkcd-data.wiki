On the Digital Ocean server, start and restart Tomcat are aliased to `startTomcat` and `restartTomcat`. 

To force Tomcat to stop, `sudo /opt/tomcat/bin/shutdown.sh` but a `restartTomcat` should be all that is necessary in most situations to redeploy a war. 
