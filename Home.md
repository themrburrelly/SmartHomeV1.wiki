<h1>Raspberry Pi Server Home Project</h1>

<h3>How To</h3>
<table>
  <tr>
    <td>Start MongoDB Server</td>
    <td><code>$ ~/Documents/server/mongodb/bin/mongod --journal --dbpath ~/Documents/server/data/db</code></td> 
  </tr>
  <tr>
    <td>Start Django Server</td>
    <td><code>$ sudo python manage.py runserver 192.168.1.#n:80</code></td> 
  </tr>
  <tr>
    <td>Start Virtual Env</td>
    <td><code>$ source ~/Documents/server/bin/activate</code></td> 
  </tr>
  <tr>
    <td>Shutdown Raspberry PI</td>
    <td><code>$ sudo shutdown -h now</code></td> 
  </tr>
</table>

<h3>Recovery</h3>
1. `$ sudo /etc/init.d/apache2 stop`
1. `$ source server_env/bin/activate`
1. `$ cd server`
1. `$ mongodb/bin_2.6.3_ARM/mongod --repair --dbpath ~/server/data/db/`
1. `$ mongodb/bin_2.6.3_ARM/mongod --journal --dbpath ~/server/data/db/ &`
1. `$ sudo python manage.py runserver 192.168.1.20:80 &`
1. `$ sudo python main.py`