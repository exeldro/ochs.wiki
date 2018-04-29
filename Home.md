Welcome to the OCHS wiki!

# Building
* Clone or download the git repository
* Open the solution file with visual studio
* Restore nuget packages
* Build the solution

# Configuring
* set the database connection in hibernate.cfg.xml (default a SQLite database)
* set the listening url in ochs.exe.config (default http://*/ochs/)

# Running
* start ochs.exe
* first time starting it will generate a database en show you the admin password
* Open a browser and connect to the configured url (default http://localhost/ochs/)

# Installing as a widows service
* start "ochs.exe install"
* start "ochs.exe start"
