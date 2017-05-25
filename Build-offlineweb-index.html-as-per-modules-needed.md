## To build / rebuild the index page:
There is a folder ```/home/mss/offlineweb/mss/indexer/```

Any change to *index.html* should go in *indexer/htmls/\*.html* and running the following command will create index.html

```./indexer.sh```

### e.g. to remove kalite

```mkdir notneeded```

```mv htmls/5-kalite.html notneeded/```

```./indexer.sh```

## Content folders can also be removed:

One may remove unneeded content to reclaim some valuable disk space.

### e.g. For kalite

```rm -rf /home/mssadmin/.kalite```
and remove ```kalite autostart``` from ```/etc/rc.local```

For other content, remove from /srv/www/htdocs/mss/ such as 
* spoken-tutorial
* computer-masti
* textbooks
* rachel
* xowa (also needs removing/commenting in /etc/rc.local)