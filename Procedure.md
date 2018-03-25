Step:

1) open mysql client.
2) execute the queries in QueryList.txt in order.
3) verify all tables are create properly or not by executing select query in mysql client(optional step).
4) open the tomcat webapp folder. 
5) delete all files inside the webapp folder.
6) copy the attached AluminiMgnt.war into webapp folder.
7) then execute the startup.bat in bin folder file.(it will start the tomcat and our application)
8) in browser type url http://localhost:5050/AluminiMgnt/alumni.do?action=home